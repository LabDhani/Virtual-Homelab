# Incident Report: Network Reconnaissance (Nmap), Wireshark Packet Analysis & UFW Firewall Hardening

## 1. Executive Summary

- **Incident Date:** December 11, 2026
- **Activity Type:** Network Port Scanning & Service Enumeration (SYN Stealth Scan)
- **MITRE ATT&CK Mapping:** T1046 (Network Service Discovery)
- **Attacker Source:** Kali Linux (`10.0.2.3`)
- **Target Asset:** Ubuntu Server (`dantarget` / `10.0.2.4`)
- **Analysis & Defense Tools:** Wireshark (Packet Capture), UFW (Uncomplicated Firewall)
- **Verdict:** **True Positive** (Simulated Reconnaissance) — Open services (`22/TCP` SSH, `80/TCP` HTTP) enumerated; mitigated via UFW stateful filtering and logging.

---

## 2. Reconnaissance Execution (Red Team Phase — Nmap)

From the Kali Linux attacker machine (`10.0.2.3`), TCP SYN Stealth Scans (`-sS`) and service version detection (`-sV`) were executed against the Ubuntu Server target (`10.0.2.4`) using **Nmap 7.991**.

### Commands Executed

```bash
nmap -sS -sV 10.0.2.4
nmap -sS -p 1-100 10.0.2.4
```

### Scan Findings

- **Host Status:** Up (`0.0010s` latency)
- **Open Ports & Services Identified:**
  - `22/tcp` — `ssh` (`OpenSSH 10.2p1 Ubuntu 2ubuntu3.8`)
  - `80/tcp` — `http` (`Apache httpd 2.4.66 ((Ubuntu))`)
- **MAC Address:** `08:00:27:6B:2F:1D` (Oracle VirtualBox virtual NIC)
- **Filtered Ports:** 998 ports (default scan) / 98 ports (`-p 1-100`) returned no response after firewall enforcement.

![Nmap SYN Scan Results](./images/checkport-nmap.png)

---

## 3. Network Traffic Analysis (Wireshark)

Packet capture on interface `eth0` was filtered in **Wireshark** using `tcp.port==22 && tcp.flags.syn==1` (displaying 16 matching packets out of 4,475 captured) to verify the half-open TCP SYN scan behavior:

- **Probe Packets (`10.0.2.3` -> `10.0.2.4`):** Rapid sequential `TCP [SYN]` packets sent from multiple ephemeral source ports (`53963`, `53968`, `53970`, `39475`, `48213`, `60762`, `33182`, `33190`) toward destination port `22`.
- **Target Responses (`10.0.2.4` -> `10.0.2.3`):** The target host replied with `TCP [SYN, ACK]` packets confirming port `22/TCP` was open and listening, without completing the full 3-way TCP handshake (`ACK`).

![Wireshark TCP SYN Scan Analysis](./images/wireshark-after-ufw.png)

---

## 4. Target Firewall Hardening & Logging (`UFW`)

To restrict unauthorized port exposure and enable network-level logging on the target host (`dantarget`), **Uncomplicated Firewall (UFW)** was configured and activated:

### Commands Executed on `dantarget`

```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw logging medium
sudo ufw enable
sudo ufw status verbose
```

### Firewall Policy Applied

- **Status:** Active (`Logging: on (medium)`)
- **Default Policy:** `deny (incoming)`, `allow (outgoing)`, `disabled (routed)`
- **Explicitly Allowed Rules:** Only `22/tcp` (SSH) and `80/tcp` (HTTP) are permitted (`ALLOW IN` from `Anywhere`), dropping all probes to closed/unassigned ports (`filtered` state observed in Nmap).

![Target UFW Firewall Configuration](./images/firewallufw-for-training.png)

---

## 5. Indicators of Compromise (IoCs)

- **Scanner Source IP:** `10.0.2.3`
- **Target IP:** `10.0.2.4`
- **Traffic Signature:** High-rate `TCP [SYN]` packets across randomized source ports without subsequent `TCP [ACK]` session establishment.

---

## 6. Remediation & Hardening Recommendations

1. **Default-Deny Inbound Policy:** Maintain `ufw default deny incoming` and only whitelist strictly necessary service ports.
2. **Restrict Management Ports by Source IP:** Limit `22/tcp` (SSH) access to trusted administrative IP addresses (e.g., `sudo ufw allow from <admin_ip> to any port 22`) rather than `Anywhere`.
3. **Enable Firewall Logging & SIEM Ingestion:** Forward `/var/log/ufw.log` to Wazuh SIEM to detect port-sweep patterns (`UFW BLOCK` events across multiple destination ports).
4. **Banner Grabbing Reduction:** Configure Apache (`ServerTokens Prod`, `ServerSignature Off`) to minimize version disclosure during `-sV` scans.
