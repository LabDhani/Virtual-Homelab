# Incident Report: SSH Brute-Force Attack Simulation & Detection

## 1. Executive Summary

- **Incident Date:** December 11, 2026
- **Attack Type:** SSH Brute-Force Attack (Password Guessing)
- **MITRE ATT&CK Mapping:** T1110.001 (Brute Force: Password Guessing)
- **Attacker Source:** Kali Linux (`10.0.2.3`)
- **Target Asset:** Ubuntu Server (`dantarget` / `10.0.2.4`, Port `22/TCP`)
- **SIEM Detection:** Wazuh SIEM (`10.0.2.15`)
- **Verdict:** **True Positive** (Simulated Attack) — Account `pentest` was compromised (`Spring2021`).

---

## 2. Lab Environment & Network Topology

- **Attacker Machine:** Kali Linux (`10.0.2.3`) executing THC-Hydra v9.7.
- **Target Host:** Ubuntu Server (`10.0.2.4`, hostname `dantarget`) running OpenSSH and Wazuh Agent.
- **SIEM Server:** Ubuntu Desktop (`10.0.2.15`) running Wazuh Manager & Dashboard.

---

## 3. Attack Execution (Red Team Phase)

An automated dictionary-based brute-force attack was launched from Kali Linux (`10.0.2.3`) against the SSH service on `10.0.2.4` targeting the `pentest` user account using the `fasttrack.txt` wordlist (262 entries).

### Command Executed

```bash
hydra -l pentest -P /usr/share/wordlists/fasttrack.txt ssh://10.0.2.4 -t 4 -V -f
```

### Execution Result

- **Compromised Credentials:** `login: pentest` | `password: Spring2021`
- **Discovery:** Valid credentials were identified on the 3rd login attempt across 4 parallel tasks (`-t 4`).

![Hydra SSH Brute Force Execution](./images/bruteforce-hydra.png)
![Hydra SSH Brute Force Execution](./images/ssh-hydra.png)

---

## 4. Target Host Log Analysis (`/var/log/auth.log`)

Inspection of `/var/log/auth.log` on the target host (`dantarget`) confirmed rapid, concurrent SSH authentication attempts originating from `10.0.2.3`:

- **Failed Authentication Attempts:** Multiple `pam_unix(sshd:auth): authentication failure` and `Failed password for pentest from 10.0.2.3` events occurred within milliseconds across ephemeral source ports (`37650`, `37652`, `37660`, `37664`).
- **Successful Compromise:** At `12:07:30 UTC`, the log recorded `Accepted password for pentest from 10.0.2.3 port 37656 ssh2`, followed immediately by `pam_unix(sshd:session): session opened for user pentest(uid=1001)`.

![Target Host Auth Log Analysis](./images/tail-from-target.png)

---

## 5. SIEM Detection & Alert Triage (Wazuh)

Logs from `dantarget` were forwarded to the Wazuh Manager and analyzed in the **Threat Hunting** module (`query: sshd`, showing **300 hits**). Wazuh correlated the activity using the following built-in detection rules:

| Rule ID         | Level | Rule Description                      | Significance                                                                  |
| :-------------- | :---- | :------------------------------------ | :---------------------------------------------------------------------------- |
| **5760**        | 5     | `sshd: authentication failed.`        | Indicates repeated invalid password guesses against SSH.                      |
| **5503**        | 5     | `PAM: User login failed.`             | Confirms failed authentication at the Linux PAM layer.                        |
| **5715**        | 3     | `sshd: authentication success.`       | Critical indicator confirming the attacker successfully guessed the password. |
| **5501 / 5502** | 3     | `PAM: Login session opened / closed.` | Tracks the lifecycle of the unauthorized SSH session opened by `pentest`.     |

![Wazuh Threat Hunting Alerts](./images/ssh-success.png)

---

## 6. Indicators of Compromise (IoCs)

- **Attacker IP Address:** `10.0.2.3`
- **Target IP & Service:** `10.0.2.4:22` (`sshd`)
- **Compromised Account:** `pentest` (`uid=1001`)
- **Behavioral Pattern:** High-frequency SSH connection attempts from multiple source ports (`37650`–`37664`) within a 2-second window followed by an accepted session.

---

## 7. Remediation & Hardening Recommendations

1. **Enforce SSH Key-Based Authentication:** Disable password logins in `/etc/ssh/sshd_config` (`PasswordAuthentication no`) to eliminate password-guessing attacks.
2. **Enable Wazuh Active Response / Fail2Ban:** Configure automated IP blocking rules when an IP triggers multiple Rule `5760` alerts within a short timeframe.
3. **Password Complexity Policy:** Enforce strong, non-dictionary passwords and audit existing accounts against common wordlists (`fasttrack.txt`, `rockyou.txt`).
4. **Restrict SSH Access:** Limit port `22/TCP` access via UFW firewall rules to trusted management IPs only.
