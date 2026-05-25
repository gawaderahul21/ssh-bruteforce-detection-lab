# 🔐 SSH Brute-Force Detection Lab

> A hands-on cybersecurity project simulating a real-world SSH brute-force attack and detecting it using Splunk SIEM.

---

## 📌 Project Overview

This lab demonstrates the complete attack-and-detect lifecycle of an SSH brute-force attack in a controlled virtual environment. The project covers penetration testing, log analysis, and SIEM-based detection — skills used daily by SOC analysts.

**Role played:**
- 🔴 **Attacker** — Kali Linux running Hydra to brute-force SSH
- 🔵 **Defender** — Splunk SIEM ingesting logs and detecting the attack

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Kali Linux | Attacker machine |
| Ubuntu | Victim machine (SSH server) |
| VirtualBox | Virtualization platform |
| Nmap | Port scanning — confirm SSH is open |
| Hydra | Automated brute-force attack tool |
| rockyou.txt | Password wordlist (14M real passwords) |
| Splunk Enterprise | SIEM — log ingestion, search, alerting |
| SPL | Splunk search query language |

---

## 🖥️ Lab Environment

```
Attacker:  Kali Linux   — IP: 10.0.2.15
Victim:    Ubuntu        — IP: 10.0.2.5
Network:   NAT Network (MyNetwork) in VirtualBox
SSH Port:  22 (default)
Log File:  /var/log/auth.log (on Ubuntu)
```

---

## 🔴 Phase 1 — Attack (Kali Linux)

### Step 1: Confirm SSH is open on victim
```bash
nmap -p 22 10.0.2.5
# Output: 22/tcp open ssh
```

### Step 2: Run Hydra brute-force
```bash
hydra -l testuser -P /usr/share/wordlists/rockyou.txt ssh://10.0.2.5 -t 4 -V
```
- `-l testuser` — target username
- `-P rockyou.txt` — 14 million password wordlist
- `-t 4` — 4 parallel threads
- `-V` — verbose output

### Screenshot: Hydra Attack in Progress
![Hydra Attack](screenshots/hydra_attack.png)

---

## 📋 Phase 2 — Log Collection (Ubuntu)

Every failed SSH login is recorded in `/var/log/auth.log`.

```bash
sudo grep -a "Failed password" /var/log/auth.log
```

### Screenshot: auth.log — Failed Passwords (Early Phase)
![Auth Log Early](screenshots/authlog_early.png)

### Screenshot: auth.log — Failed Passwords (Later Phase)
![Auth Log Late](screenshots/authlog_late.png)

---

## 🔵 Phase 3 — Detection (Splunk SIEM)

### Splunk Detection Query (SPL)
```spl
index=* "Failed password"
| stats count by host, user
| where count > 5
| sort -count
```

### Splunk Alert
- Trigger: Number of Results > 0
- Type: Scheduled
- Name: SSH Brute Force Alert

### Screenshot: Splunk Dashboard
![Splunk Dashboard](screenshots/splunk_dashboard.png)

---

## 🔍 Key Findings

| # | Finding |
|---|---------|
| 1 | Hydra successfully automated thousands of SSH login attempts using 4 parallel threads |
| 2 | Ubuntu's auth.log captured every failed attempt with timestamp, source IP, username, and port |
| 3 | Millisecond-level timestamps (e.g. 13:40:45.486, .499, .519) confirm machine-speed automated attack |
| 4 | Both testuser and vboxuser accounts were targeted — consistent with real brute-force enumeration |
| 5 | Splunk ingested 276+ events and the dashboard clearly identified attacker IP 10.0.2.15 |
| 6 | Full SOC workflow demonstrated: attack → log → ingest → detect → alert → dashboard |

---

## 🛡️ Security Recommendations

Based on the findings, the following controls would prevent or mitigate this attack:

1. **Enable fail2ban** — auto-block IPs after N failed SSH attempts
2. **Disable password authentication** — use SSH keys only
3. **Change SSH port** from 22 to a non-standard port
4. **Set up real-time SIEM alerts** — immediate notification on brute-force patterns
5. **Implement account lockout policies** — lock accounts after repeated failures

---

## 📊 Results Summary

- **Total attack duration:** ~14 minutes
- **Passwords attempted:** 200+ from rockyou.txt
- **Log entries generated:** 276+ failed authentication events
- **Accounts targeted:** testuser, vboxuser
- **Attacker IP detected:** 10.0.2.15 (Kali Linux)
- **Detection:** ✅ Successful via Splunk dashboard and alert

---

## 📁 Repository Structure

```
ssh-bruteforce-detection/
│
├── README.md                          ← This file
├── screenshots/
│   ├── hydra_attack.png               ← Hydra running the attack
│   ├── authlog_early.png              ← auth.log early phase
│   ├── authlog_late.png               ← auth.log later phase
│   └── splunk_dashboard.png           ← Splunk detection dashboard
│
└── docs/
    ├── SSH_BruteForce_Detection_Lab_Documentation.docx
    └── SSH_BruteForce_Results_and_Findings_Report.docx
```

---

## 📄 Resume Bullet Point

> **SSH Brute-Force Detection Lab** — Simulated real-world brute-force attacks using Hydra (rockyou.txt, 4 threads) against an Ubuntu SSH server, captured 276+ failed login events in auth.log, ingested logs into Splunk SIEM, and built SPL detection queries, automated alerts, and a monitoring dashboard identifying attacker IP across multiple target accounts.
>
> *Tech: Kali Linux, Ubuntu, VirtualBox, Hydra, Nmap, Splunk Enterprise, SPL*

---

## 👤 Author

**Cybersecurity Lab Project**
Completed: May 2026
