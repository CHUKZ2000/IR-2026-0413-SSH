# IR-2026-0413-SSH

**Internal Reconnaissance and SSH Brute-Force Attack — Detection, Investigation & Reporting**

A self-built SOC lab exercise: simulate a realistic Nmap-recon-into-SSH-brute-force attack against a hardened Linux target, detect it end-to-end through centralized logging in Splunk, investigate it like an analyst, and report it to IR standard — including a MITRE ATT&CK mapping and a reusable Splunk triage dashboard.

![Severity](https://img.shields.io/badge/severity-medium-yellow)
![Status](https://img.shields.io/badge/status-closed-lightgrey)
![Tooling](https://img.shields.io/badge/SIEM-Splunk-black)

---

## Table of Contents
- [Overview](#overview)
- [Lab Architecture](#lab-architecture)
- [Attack Timeline](#attack-timeline)
- [Kill Chain / MITRE ATT&CK Mapping](#kill-chain--mitre-attck-mapping)
- [Detection](#detection)
- [Dashboard](#dashboard)
- [Findings & Recommendations](#findings--recommendations)
- [Repository Structure](#repository-structure)
- [Full Report](#full-report)
- [Author](#author)

---

## Overview

| | |
|---|---|
| **Incident ID** | IR-2026-0413-SSH |
| **Date** | 13 April 2026 |
| **Severity** | Medium (sustained credential-access attempt, no confirmed compromise) |
| **Attacker** | Parrot OS — `10.1.4.100` |
| **Target** | Rocky Linux — `10.1.3.100` (SSH, port 22) |
| **Detection stack** | rsyslog → Splunk Enterprise (Universal Forwarder) |
| **Outcome** | Attack detected and fully traced; no successful authentication observed |

The attacker performed reconnaissance with Nmap, then launched an automated SSH credential brute-force with Hydra. All activity was captured via `rsyslog`-forwarded logs (`/var/log/secure`, `/var/log/remote.log`) ingested into Splunk, then triaged through a purpose-built dashboard.

## Lab Architecture

```mermaid
flowchart LR
    subgraph pfSense["pfSense Firewall/Router"]
        WAN["WAN (NAT)"]
    end

    subgraph LAN["Segmented LAN"]
        WIN10["Windows 10<br/>Splunk Enterprise (SIEM)"]
        WINSRV["Windows Server 2022"]
        ROCKY["Rocky Linux — 10.1.3.100<br/>Target (SSH:22) + rsyslog"]
        PARROT["Parrot OS — 10.1.4.100<br/>Attacker (Nmap, Hydra)"]
    end

    WAN --> pfSense
    pfSense --> WIN10
    pfSense --> WINSRV
    pfSense --> ROCKY
    pfSense --> PARROT

    PARROT -- "1. Nmap scan" --> ROCKY
    PARROT -- "2. Hydra brute force (SSH)" --> ROCKY
    ROCKY -- "3. rsyslog forward :514" --> WIN10
    WIN10 -- "4. Splunk detection + dashboard" --> WIN10
```

All VMs run on VMware Workstation, with pfSense providing LAN segmentation and routing between every host — see [`docs/architecture.md`](docs/architecture.md) for full environment detail and screenshots.

## Attack Timeline

| Time (UTC) | Event |
|---|---|
| 06:00 | Reconnaissance begins — Nmap SYN scan (`-sS`) against 10.1.3.100 |
| ~08:00 | Aggressive scan (`-A`) confirms SSH (22), shell (514), zeus-admin (9090) open |
| 18:00–20:30 | Sustained Hydra brute-force burst — peak of 5,625 events in a single 30-min window |
| 20:30 | Attack volume drops off; no successful authentication recorded at any point |

Full raw evidence: [`docs/incident-timeline.md`](docs/incident-timeline.md)

## Kill Chain / MITRE ATT&CK Mapping

| Phase | Tactic | Technique | Tool | Evidence |
|---|---|---|---|---|
| 1 | Discovery | [T1046 — Network Service Discovery](https://attack.mitre.org/techniques/T1046/) | Nmap (`-sS`, `-A -T4`) | Port/service enumeration of 10.1.3.100 |
| 2 | Credential Access | [T1110.001 — Brute Force: Password Guessing](https://attack.mitre.org/techniques/T1110/001/) | Hydra | 939 failed password events, single source IP |

Only techniques with direct log evidence are mapped — the observed chain did not progress past credential access.

## Detection

Detection logic and the exact SPL used at each stage of the investigation is in [`detection/spl_queries.spl`](detection/spl_queries.spl). Summary:

```spl
# Isolate high-volume source IPs against the target
index=* source="/var/log/secure"
| stats count by rhost
| where count > 100
```

| Screenshot | What it shows |
|---|---|
| ![nmap](screenshots/09-nmap-aggressive-scan.png) | Nmap aggressive scan revealing open SSH/shell/zeus-admin ports |
| ![hydra](screenshots/11-hydra-bruteforce.png) | Hydra launched against `ssh://10.1.3.100:22` |
| ![splunk search](screenshots/14-spl-failed-password-count.png) | 962 failed-password events isolated in Splunk |

## Dashboard

A tokenized Splunk Simple XML dashboard (source: [`detection/dashboard.xml`](detection/dashboard.xml)) surfaces this detection pattern for ongoing triage:

![dashboard](screenshots/17-dashboard-kpis-timeline.png)

- **KPIs:** total events, failed password count, unique attacking IPs, high-volume attacker count
- **Timelines:** overall event volume + failed-password-specific volume
- **Drill-downs:** top attacking IPs, recent authentication failures, raw failed-password events
- **Embedded incident summary panel** for one-glance triage

## Findings & Recommendations

- No confirmed unauthorized access — all captured authentication attempts failed
- SSH exposed to sustained automated password guessing for over 2 hours
- **Recommended:** block `10.1.4.100` at the pfSense firewall, move to key-based SSH auth, deploy fail2ban, add Suricata/Snort on pfSense for network-layer brute-force detection

Full detail in [`reports/IR-2026-0413-SSH_Report.docx`](reports/IR-2026-0413-SSH_Report.docx).

## Repository Structure

```
IR-2026-0413-SSH/
├── README.md
├── docs/
│   ├── architecture.md        # Full environment build-out, with screenshots
│   └── incident-timeline.md   # Raw evidence log, timestamped
├── detection/
│   ├── spl_queries.spl        # All SPL used during investigation
│   └── dashboard.xml          # Splunk Simple XML dashboard source
├── screenshots/               # 19 annotated screenshots, numbered by step
└── reports/
    └── IR-2026-0413-SSH_Report.docx   # Full formal incident report
```

## Full Report

The complete formal incident report (executive summary, environment table, MITRE mapping, impact assessment, and recommendations) is available at [`reports/IR-2026-0413-SSH_Report.docx`](reports/IR-2026-0413-SSH_Report.docx).

## Author

**Obu Chukwuemeka Godwin (Chukz)** — SOC Analyst / Detection Engineering
ISC2 CC · Google Cybersecurity Professional Certificate · ISO/IEC 27001:2022 Lead Auditor
