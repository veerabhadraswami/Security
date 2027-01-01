# 🛡️ Home SOC Lab — Red vs Blue on a Single Laptop + Proxmox

A full offensive-to-defensive security lab that runs an AI pentesting framework (**ARTEX**) against
deliberately vulnerable targets, segments and inspects the traffic with **OPNsense + Suricata**, and
surfaces every attack as a decoded alert in a **Wazuh** SIEM (the **CyberBlue** stack).

> Built across a Proxmox server and a Wi-Fi-connected laptop running VMware Workstation, stitched
> together with a **WireGuard** overlay to get past the limits of bridged Wi-Fi networking.

**Attack chain, end to end:**

```
ARTEX → WireGuard → OPNsense (Suricata detects) → host rsyslog → Wazuh manager
      → Filebeat → OpenSearch → Wazuh dashboard
```

---

## 📑 Table of contents
- [Why this lab](#-why-this-lab)
- [Architecture](#-architecture)
- [Detection data flow](#-detection-data-flow)
- [Components](#-components)
- [IP addressing](#-ip-addressing)
- [Build guide](#-build-guide)
- [OPNsense firewall rules](#-opnsense-firewall-rules)
- [Getting Suricata alerts into Wazuh](#-getting-suricata-alerts-into-wazuh)
- [Validation](#-validation)
- [Troubleshooting & hard-won lessons](#-troubleshooting--hard-won-lessons)
- [Start-up & shutdown order](#-start-up--shutdown-order)

---

## 🎯 Why this lab

Most home SOC labs assume everything sits on one hypervisor with a wired NIC. This one is deliberately
**split across two machines** — a Proxmox server for the persistent blue/red tooling, and a laptop
(on Wi-Fi) running the firewall and the disposable targets. That split is realistic, and it forces you
to solve the networking problems a real environment throws at you (segmentation, routing, VPN overlays,
log shipping across hosts).

The result is a lab where you can launch an attack on one machine and watch it light up a SIEM
dashboard on another, with a firewall enforcing isolation in between.

---

## 🗺️ Architecture

```mermaid
flowchart TB
    NET["🌐 Home Router / Internet<br/>192.168.1.254"]

    subgraph PVE["🖥️ Proxmox VE host 'veera' — 192.168.1.1"]
        CB["🔵 CyberBlue — VM 102<br/>Wazuh SIEM (Docker)<br/>ens19 192.168.1.51 · wg0 10.30.30.51"]
        AX["🔴 ARTEX-Ultra — VM 106<br/>AI pentest framework (Docker)<br/>ens18 192.168.1.70 · wg0 10.30.30.70"]
    end

    subgraph LAP["💻 Laptop 'Veera-PC' — VMware Workstation (Wi-Fi 192.168.1.67)"]
        OPN["🟡 OPNsense 26.7 + Suricata<br/>WAN 192.168.1.50 · LAN 10.20.20.1 · wg0 10.30.30.1"]
        TGT["🟢 Targets — VMnet2 10.20.20.0/24<br/>Metasploitable2 10.20.20.136<br/>DVWA · Win Server 2025 · Win 10/7"]
    end

    NET --- PVE
    NET --- LAP
    OPN --- TGT

    CB -. "WireGuard 10.30.30.0/24" .- OPN
    AX -. "WireGuard 10.30.30.0/24" .- OPN

    AX == "attack" ==> OPN == "inspect + forward" ==> TGT
    OPN == "Suricata alerts (syslog)" ==> CB
```

> On GitHub this Mermaid block renders automatically. For Medium, use the exported PNG of
> `lab-architecture.html` (the styled diagram).

**Three network segments + one overlay:**

| Segment | Range | Purpose |
|---|---|---|
| Home LAN (`vmbr0` / Wi-Fi bridge) | `192.168.1.0/24` | Connects Proxmox, laptop, OPNsense WAN, management |
| Proxmox isolated (`vmbr1`) | `10.10.10.0/24` | Air-gapped lab bridge (no uplink) |
| VMware LAN (`VMnet2`, host-only) | `10.20.20.0/24` | Vulnerable targets, behind OPNsense |
| **WireGuard overlay** | `10.30.30.0/24` | Carries attack traffic **and** log shipping across Wi-Fi |

---

## 🔄 Detection data flow

```mermaid
sequenceDiagram
    participant A as ARTEX (red)
    participant W as WireGuard
    participant O as OPNsense + Suricata
    participant T as Target (Metasploitable2)
    participant R as rsyslog (CyberBlue host)
    participant M as Wazuh manager
    participant I as OpenSearch indexer
    participant D as Wazuh dashboard

    A->>W: nmap / exploit to 10.20.20.136
    W->>O: decapsulate, route to LAN
    O->>T: forward (Suricata inspects on em0)
    O-->>O: eve.json alert (rule match)
    O->>R: eve syslog (UDP 5514, over tunnel)
    R->>R: write /var/log/opnsense-suricata.json
    R->>M: mounted file read by localfile
    M-->>M: JSON decoder → Suricata rules (86601)
    M->>I: Filebeat ships to index
    I->>D: wazuh-alerts-* queried
    D-->>D: Threat Hunting shows ET SCAN alerts
```

---

## 🧩 Components

| Layer | Tool | Role |
|---|---|---|
| **Red team** | ARTEX-Ultra (AI pentest framework, Docker) | Launches scans/attacks |
| **Segmentation & NIDS** | OPNsense 26.7 + Suricata (ET open rules) | Routes, firewalls, detects |
| **Overlay** | WireGuard | Reliable transport across Wi-Fi bridge |
| **Targets** | Metasploitable2, DVWA, Windows Server 2025, Windows 10/7 | Things to attack |
| **Blue team / SIEM** | CyberBlue (Wazuh: manager, indexer, dashboard) | Ingest, decode, visualize |
| **Log transport** | host `rsyslog` → JSON file → Wazuh `localfile` | OPNsense → Wazuh feed |

---

## 🔢 IP addressing

| Host / interface | Address | Notes |
|---|---|---|
| Home router / gateway | `192.168.1.254` | |
| Proxmox host (`vmbr0`) | `192.168.1.1` | |
| OPNsense WAN (`em1`, VMnet0 bridged) | `192.168.1.50` | |
| OPNsense LAN (`em0`, VMnet2) | `10.20.20.1` | DHCP `.100–.200` |
| OPNsense WireGuard (`wg0`) | `10.30.30.1` | hub, UDP 51820 |
| CyberBlue home (`ens19`) | `192.168.1.51` | |
| CyberBlue WireGuard (`wg0`) | `10.30.30.51` | |
| ARTEX home (`ens18`) | `192.168.1.70` | |
| ARTEX WireGuard (`wg0`) | `10.30.30.70` | |
| Laptop VMnet2 adapter | `10.20.20.2` | host-only |
| Metasploitable2 (`eth0`) | `10.20.20.136` | DHCP |

> Reserve `.50`, `.51`, `.70` in the router's DHCP so they don't clash.

---

## 🛠️ Build guide

### 1. Proxmox networking
- `vmbr0` bridged to the physical NIC (`enp3s0`), address `192.168.1.1/24`, gateway `192.168.1.254`.
- `vmbr1` as an isolated bridge (`10.10.10.1/24`, no ports) for air-gapped experiments.
- Give CyberBlue a second NIC on `vmbr0` so it reaches the home LAN:
  ```bash
  qm set 102 --net1 virtio,bridge=vmbr0,firewall=1
  ```

### 2. VMware networking (laptop)
- **VMnet0** = Bridged → your active adapter (Wi-Fi here).
- **VMnet2** = Host-only, DHCP **off**, subnet `10.20.20.0/24`. Set the host's VMnet2 adapter to `10.20.20.2`.
- OPNsense: **NIC1 → VMnet2 (LAN)**, **NIC2 → VMnet0 (WAN)**.
- Every target VM: **single NIC on VMnet2** (remove NAT/extra adapters so nothing bypasses the firewall).

### 3. OPNsense
- Install 26.7 to disk (don't run from ISO). Assign `em0=LAN`, `em1=WAN`.
- LAN `10.20.20.1/24` + DHCP `10.20.20.100–200`; WAN `192.168.1.50/24`, gw `192.168.1.254`.
- **Interfaces ▸ WAN:** untick *Block private networks*.
- **Firewall ▸ Settings ▸ Advanced:** tick *Disable reply-to*.
- **Interfaces ▸ Settings:** disable hardware **CRC / TSO / LRO** offload, then **reboot**
  (critical — Suricata can't capture on a virtual NIC with offload on).

### 4. WireGuard overlay (the key to Wi-Fi)
On OPNsense: **VPN ▸ WireGuard**, instance `lab` = `10.30.30.1/24`, listen `51820`; add peers
`artex` (`10.30.30.70/32`) and `cyberblue` (`10.30.30.51/32`). On each Linux VM:

```bash
sudo apt install -y wireguard
sudo sh -c 'umask 077; wg genkey > /etc/wireguard/lab.key; wg pubkey < /etc/wireguard/lab.key > /etc/wireguard/lab.pub'
# wg0.conf — set MYIP to 10.30.30.70 (ARTEX) or 10.30.30.51 (CyberBlue)
sudo tee /etc/wireguard/wg0.conf >/dev/null <<EOF
[Interface]
Address = MYIP/32
PrivateKey = $(sudo cat /etc/wireguard/lab.key)
[Peer]
PublicKey = <OPNSENSE_PUBLIC_KEY>
Endpoint = 192.168.1.50:51820
AllowedIPs = 10.20.20.0/24, 10.30.30.1/32
PersistentKeepalive = 25
EOF
sudo chmod 600 /etc/wireguard/wg0.conf
sudo systemctl enable --now wg-quick@wg0
```

### 5. Suricata (NIDS on OPNsense)
- **Services ▸ Intrusion Detection:** enable, PCAP IDS mode, interface **LAN**, promiscuous on.
- **Home networks:** set to **`10.20.20.0/24` only** — so the attacker counts as *external* and
  `EXTERNAL_NET → HOME_NET` scan rules fire.
- **Download:** `ET open/emerging-scan` + `emerging-exploit`, update, enable, start.

---

## 🔥 OPNsense firewall rules

| # | Interface | Action | Source | Destination | Purpose |
|---|---|---|---|---|---|
| 1 | WAN | Pass | `LAB_TOOLS` | `LAB_TARGETS` | Tools reach targets |
| 2 | WAN | Pass | `LAB_TOOLS` | WAN addr :51820/UDP | WireGuard in |
| 3 | WireGuard | Pass | `LAB_TOOLS` | `LAB_TARGETS` | Tunnel to targets |
| 4 | LAN | Pass | LAN net | `LAB_TOOLS` | Targets → monitoring |
| 5 | LAN | **Block** | LAN net | `HOME_NET` | **Isolate home LAN** |
| 6 | LAN | Pass | LAN net | any | Default (lowest) |

Aliases: `LAB_TOOLS = {192.168.1.51, 192.168.1.70, 10.30.30.51, 10.30.30.70}`,
`LAB_TARGETS = 10.20.20.10-10.20.20.200`, `HOME_NET = 192.168.1.0/24`.

---

## 📥 Getting Suricata alerts into Wazuh

Because Wazuh runs in Docker behind a Wi-Fi-bridged path, network syslog straight into the container
is unreliable. The robust pattern is **host rsyslog → file → Wazuh `localfile`**:

**1. OPNsense** — enable *eve syslog output* (Intrusion Detection ▸ Settings), then add a remote
target: **System ▸ Settings ▸ Logging ▸ Remote** → `10.30.30.51:5514`, UDP (the CyberBlue tunnel IP).

**2. CyberBlue host** — receive and write clean JSON:
```bash
sudo tee /etc/rsyslog.d/10-opnsense-suricata.conf >/dev/null <<'EOF'
module(load="imudp")
input(type="imudp" port="5514")
template(name="evejson" type="string" string="%msg:2:$%\n")
if ($fromhost-ip == "10.30.30.1" and $msg contains "event_type") then {
    action(type="omfile" file="/var/log/opnsense-suricata.json" template="evejson")
    stop
}
EOF
sudo systemctl restart rsyslog
```

**3. Wazuh** — mount the file and read it. In the manager's `ossec.conf` (host-mounted file):
```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/opnsense-suricata.json</location>
</localfile>
```
In `docker-compose.yml` under the manager service:
```yaml
- /var/log/opnsense-suricata.json:/var/log/opnsense-suricata.json:ro
```
Recreate the manager. Wazuh's built-in Suricata decoders fire automatically (`rule.id 86601`).

> **Why file-based?** It sidesteps every Docker port-publishing quirk. All config lives in
> host-mounted files, so it survives container recreation and reboots.

---

## ✅ Validation

```bash
# From ARTEX — attack
sudo nmap -sS -T4 --top-ports 1000 10.20.20.136

# On OPNsense — Suricata sees it
grep -c '"event_type":"alert"' /var/log/suricata/eve.json

# On CyberBlue host — clean JSON arriving
tail -n 3 /var/log/opnsense-suricata.json

# In Wazuh — decoded + indexed
docker exec wazuh-manager grep -a "ET SCAN" /var/ossec/logs/alerts/alerts.json | tail
docker exec wazuh-indexer curl -k -s -u admin:SecretPassword \
  "https://localhost:9200/wazuh-alerts-*/_count?q=rule.groups:suricata"
```

Dashboard: `https://192.168.1.51:7001` → **Wazuh ▸ Threat Hunting** → filter `rule.groups:suricata`.

**Isolation check** — from a target, this must FAIL:
```bash
ping 192.168.1.254   # home router — blocked by rule 5
```

---

## 🧰 Troubleshooting & hard-won lessons

| Symptom | Root cause | Fix |
|---|---|---|
| VM can reach OPNsense but not targets behind it | VMware **bridged-over-Wi-Fi** won't route to nested VMs | Use the **WireGuard overlay** for all cross-host lab traffic |
| Suricata runs but `decoder.pkts` frozen, no alerts | NIC **hardware offload** (TSO/LRO/CRC) breaks pcap capture | Disable offload in Interfaces ▸ Settings, **reboot** |
| Scan rules never fire | Attacker IP inside default `HOME_NET` (all RFC1918) | Set Home networks to the **target subnet only** |
| Old `nmap` signatures don't match | ET SCAN rules tuned for legacy fingerprints | Test with a reliably-firing rule / real attack |
| Syslog reaches host but Wazuh gets nothing | Docker **UDP proxy drops** / container can't be reached on wg | **host rsyslog → file → `localfile`** |
| `wazuh-alerts` index empty, dashboard 503 | Docker **netfilter state broke** after many container recreations | `sudo systemctl restart docker` rebuilds all networking |
| Config lost after `docker compose up` | Edited files *inside* the container | Edit the **host-mounted** `ossec.conf` / compose files |

---

## 🔁 Start-up & shutdown order

**Start:** Proxmox VMs (CyberBlue 102, ARTEX 106) → VMware OPNsense (wait for login) → target VMs.
WireGuard tunnels reconnect automatically (`PersistentKeepalive`).

**Shut down:** targets → OPNsense last. Snapshot the working state of all three VMs.

---

## ⚠️ Disclaimer

For education and authorized testing **only**, inside an isolated lab you own. The targets are
intentionally vulnerable — never expose them to the internet or an untrusted network.

---

*Built by Veerabhadra Swamy. Tools: Proxmox VE · VMware Workstation · OPNsense · Suricata · WireGuard · Wazuh (CyberBlue).*
