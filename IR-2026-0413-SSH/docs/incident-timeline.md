# Incident Timeline & Raw Evidence

## Phase 1 — Reconnaissance (T1046: Network Service Discovery)

```bash
sudo nmap -sS 10.1.3.100
sudo nmap -A 10.1.3.100
```

Result: SSH (22/tcp), shell (514/tcp), and a zeus-admin service (9090/tcp) identified as open.

![Nmap aggressive scan](../screenshots/09-nmap-aggressive-scan.png)
![Nmap ping/scan](../screenshots/10-nmap-ping-scan.png)

## Phase 2 — SSH Brute Force (T1110.001: Brute Force / Password Guessing)

```bash
hydra -L username -P password -t 4 ssh://10.1.3.100
```

396 login attempts queued across 4 parallel tasks against `ssh://10.1.3.100:22`.

![Hydra brute force](../screenshots/11-hydra-bruteforce.png)

> No successful login was captured in the log data for this source/target pair — the activity stayed at the credential-access attempt stage.

## Investigation (Splunk)

Standard SOC triage questions, answered directly from Splunk:

| Question | Answer |
|---|---|
| What IP is attacking? | `10.1.4.100` (Parrot OS) |
| What's the target? | `10.1.3.100` (Rocky Linux), SSH port 22 |
| When did it happen? | Sustained activity 18:00–20:30 on 2026-04-13 |
| Was access successful? | No — no matching successful-authentication event found |

![Splunk search on secure log](../screenshots/12-splunk-search-secure-log.png)
![Top attacking IPs](../screenshots/13-spl-top-attacking-ips.png)
![Failed password count](../screenshots/14-spl-failed-password-count.png)
![Timechart of remote.log](../screenshots/15-spl-timechart-remotelog.png)

## Volume Summary

| Metric | Value |
|---|---|
| Total security events (24h) | 3,719 |
| Failed password attempts | 939 |
| Unique attacking IPs | 1 |
| High-volume attackers (>100 attempts) | 1 |
| Peak 30-min event volume | 5,625 (18:30 window) |
