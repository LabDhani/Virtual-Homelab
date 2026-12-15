# Phishing Analysis

- **Platform:** Blue Team Labs Online (BTLO)
- **Domain:** Security Operations (SO)
- **Difficulty:** Easy (10 Points)
- **Completed Date:** December 10, 2026

## Key Skills & Takeaways

- **Email Header Inspection:** Analyzed SMTP routing headers (`Received`, `Return-Path`, `Reply-To`) and authentication records (`SPF`, `DKIM`, `DMARC`) to identify sender spoofing.
- **Artifact & IOC Extraction:** Safely extracted and analyzed suspicious URLs, sender IP addresses, and attachment metadata using threat intelligence workflows (VirusTotal, AbuseIPDB, urlscan.io, PhishTool).
- **SOC Triage Decision:** Determined verdict (True Positive Phishing) and outlined containment steps (blocking sender domain/IP, purging malicious emails from user inboxes).
  ![BTLO Phishing Analysis Badge](./phishing-analysis/phishing-analysis.png)
