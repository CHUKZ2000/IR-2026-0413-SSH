# Lab Architecture & Build-Out

This lab was built entirely on VMware Workstation, with pfSense providing routing and LAN segmentation between every host.

## Network Diagram

```mermaid
flowchart TD
    INET((Internet)) --> WAN
    subgraph FW["pfSense — 4 LAN segments"]
        WAN["WAN: NAT"]
        L1["LAN1: 10.1.1.0/24"]
        L2["LAN2 (opt1): 10.1.2.0/24"]
        L3["LAN3 (opt2): 10.1.3.0/24"]
        L4["LAN4 (opt3): 10.1.4.0/24"]
    end
    L1 --- WIN10[Windows 10<br/>Splunk Enterprise]
    L2 --- WINSRV[Windows Server 2022]
    L3 --- ROCKY[Rocky Linux 10.1.3.100<br/>rsyslog + SSH target]
    L4 --- PARROT[Parrot OS 10.1.4.100<br/>Nmap + Hydra attacker]
```

## Build Steps

### 1. pfSense (Firewall/Router)
- RAM: 1GB, CPU: 2 cores, Disk: 20GB
- WAN on NAT; 4 LAN segments assigned to Windows 10, Windows Server 2022, Rocky Linux, and Parrot OS respectively
- Admin UI reachable at `https://10.1.1.1` after initial setup wizard

![pfSense config](../screenshots/01-pfsense-vm-config.png)
![pfSense console](../screenshots/02-pfsense-console-interfaces.png)
![pfSense dashboard](../screenshots/03-pfsense-dashboard.png)

### 2. Windows 10 & Windows Server 2022
- 4GB RAM, 60GB storage each
- Windows 10 hosts Splunk Enterprise (SIEM); Windows Server 2022 represents a typical internal domain host

![Windows Server](../screenshots/04-windows-server-vm.png)
![Windows 10](../screenshots/05-windows10-desktop.png)

### 3. Parrot OS (Attacker — 10.1.4.100)
Ships with Nmap, Hydra, and the standard pentest toolkit pre-installed.

![Parrot OS](../screenshots/06-parrotos-desktop.png)

### 4. Rocky Linux (Target — 10.1.3.100)
SSH-enabled target, running rsyslog to forward authentication logs off-host.

![Rocky Linux](../screenshots/07-rockylinux-terminal.png)

### 5. rsyslog Configuration (Rocky Linux)

```bash
sudo dnf update -y
sudo dnf install rsyslog -y
rsyslogd -v
sudo systemctl enable --now rsyslog
```

Edited `/etc/rsyslog.conf` to enable TCP/UDP reception, scoped to the lab subnet:

```
$AllowedSender UDP, 10.1.3.0/24
```

Opened the firewall and verified:

```bash
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --reload
sudo ss -tulnp | grep 514
```

### 6. Splunk Enterprise (Windows 10) + Universal Forwarder (Rocky Linux)
- Splunk Enterprise installed on Windows 10, reachable at `http://localhost:8000`
- Splunk Universal Forwarder installed on Rocky Linux, shipping logs on port `9997`

![Splunk home](../screenshots/08-splunk-enterprise-home.png)
