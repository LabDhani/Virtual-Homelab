# 🛡️ SOC Home Lab & Attack Detection Simulation

This repository contains hands-on technical documentation, attack simulations, and incident investigation reports from my virtualized Security Operations Center (SOC) home lab.

---

## 🏗️ Lab Architecture

- **SIEM Server (Blue Team):** Ubuntu Desktop running **Wazuh Manager & Dashboard** for centralized log collection, correlation, and alert monitoring.
- **Target Machine:** Ubuntu Server configured with **Wazuh Agent**, OpenSSH service, and a manually deployed **DVWA** stack (Apache + MariaDB).
- **Attacker Machine (Red Team):** Kali Linux used to simulate reconnaissance, brute-force, and web application attacks.

---

## 📂 Incident Investigation Reports

| No. | Scenario                           | Attack Tool     | Documentation                                                               |
| :-- | :--------------------------------- | :-------------- | :-------------------------------------------------------------------------- |
| 1.  | **SSH Brute-Force**                | Hydra           | [View Incident Report](./incident-reports/ssh-bruteforce-hydra.md)          |
| 2.  | **Web Application Attacks (SQLi)** | DVWA / Browser  | [View Incident Report](./incident-reports/sql-injection.mdsql-injection.md) |
| 3.  | **Network Reconnaissance**         | Nmap, WireShark | [View Incident Report](./incident-reports/nmap-recon.md)                    |

---

## 🏆 Hands-on Training & Blue Team Labs

| No. | Platform                     | Module/Challenge | Focus |
| :-- | :--------------------------- | :--------------- | :---- |
| 1.  | TryHackMe                    |                  |       |
| 2.  | LetsDefend.io                |                  |       |
| 3.  | Blue Team Labs Online (BTLO) |                  |

---

⬅️ **[Back to Main Portfolio](https://github.com/LabDhani/Portfolio)**
