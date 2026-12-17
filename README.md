# 🛡️ SOC Home Lab & Attack Detection Simulation

This repository contains hands-on technical documentation, attack simulations, and incident investigation reports from my virtualized Security Operations Center (SOC) home lab.

---

## 🏗️ Lab Architecture

- **SIEM Server (Blue Team):** Ubuntu Desktop running **Wazuh Manager & Dashboard** for centralized log collection, correlation, and alert monitoring.
- **Target Machine:** Ubuntu Server configured with **Wazuh Agent**, OpenSSH service, and a manually deployed **DVWA** stack (Apache + MariaDB).
- **Attacker Machine (Red Team):** Kali Linux used to simulate reconnaissance, brute-force, and web application attacks.

---

## 📂 Incident Investigation Reports

| No. | Scenario                           | Attack Tool     | Documentation                                                      |
| :-- | :--------------------------------- | :-------------- | :----------------------------------------------------------------- |
| 1.  | **SSH Brute-Force**                | Hydra           | [View Incident Report](./incident-reports/ssh-bruteforce-hydra.md) |
| 2.  | **Web Application Attacks (SQLi)** | DVWA / Browser  | [View Incident Report](./incident-reports/sql-injection.md)        |
| 3.  | **Network Reconnaissance**         | Nmap, WireShark | [View Incident Report](./incident-reports/nmap-recon.md)           |

---

# 🏆 Hands-on Training & Blue Team Labs

This repository documents my structured learning notes, investigation methodologies, and challenge/course completions across defensive cybersecurity platforms (**Blue Team Labs Online**, **LetsDefend**, and **TryHackMe**).

> **Note on Ethics & Platform Rules:** In compliance with platform policies, raw flags and direct quiz answers for active challenges are omitted. Documentation focuses on investigation workflows, analytical methodologies, and key defensive takeaways.

### 1. TryHackMe

| Room                      | Path / Focus                        | Write-Up / Notes                                           |
| :------------------------ | :---------------------------------- | :--------------------------------------------------------- |
| **SOC Role in Blue Team** | Defensive Security & SOC Operations | [View Notes & Proof](./TryHackMe/soc-role-in-blue-team.md) |

### 2. LetsDefend

| Course                               | Badge Earned                     | Focus Area                             | Write-Up / Notes                                             |
| :----------------------------------- | :------------------------------- | :------------------------------------- | :----------------------------------------------------------- |
| **SOC Fundamentals**                 | SOC Member                       | SOC Operations, Roles & Tools          | [View Notes & Badge](./e-learning/soc-fundamentals.md)       |
| **Network Fundamentals**             | Network Cable                    | TCP/IP, OSI Model & Network Protocols  | [View Notes & Badge](./e-learning/network-fundamentals.md)   |
| **How to Investigate a SIEM Alert?** | How to Investigate a SIEM Alert? | Alert Triage & Investigation Playbooks | [View Notes & Badge](./e-learning/investigate-siem-alert.md) |
| **SIEM 101**                         | SIEM 101                         | SIEM Fundamentals & Log Correlation    | [View Notes & Badge](./e-learning/siem-101.md)               |

### 3. Blue Team Labs Online (BTLO)

| Challenge             | Category                 | Write-Up / Notes                                        |
| :-------------------- | :----------------------- | :------------------------------------------------------ |
| **Phishing Analysis** | Security Operations (SO) | [View Notes & Badge](./e-learning/phishing-analysis.md) |
| **The Report**        | Security Operations (SO) | [View Notes & Badge](./e-learning/the-report.md)        |

---

## 🔍 Real-World Threat Intelligence & OSINT Investigations

| Case Study                             | Attack Vector                      | Tools Used          | Key Findings                                                                                                                                                 | Report                                                              |
| :------------------------------------- | :--------------------------------- | :------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------ |
| **GoPay Brand Impersonation Phishing** | SMS Phishing (`HTTP 302` Redirect) | `urlscan.io`, OSINT | Identified newly registered domain (`websitee[.]idd[.]fwh[.]is`, 2 days old) using URL path spoofing (`/gopay.co.id/`) to evade automated reputation engines | [View Full Case Study](./Threat-Intel/real-world-phishing-gopay.md) |

---

⬅️ **[Back to Main Portfolio](https://github.com/LabDhani/Portfolio)**
