# Real Phishing Gopay

## Phishing Investigation: GoPay Brand Impersonation (`gopay.co.id` Spoofing)

## 1. Executive Summary

- **Investigation Date:** October 22, 2026
- **Incident Type:** Phishing / Brand Impersonation (Credential Harvesting)
- **MITRE ATT&CK Mapping:** T1566.002 (Phishing: Spearphishing Link) & T1583.001 (Acquire Infrastructure: Domains)
- **Initial Vector:** Suspicious SMS/WA message impersonating official GoPay support sent to a close contact
- **Analysis Tool:** `urlscan.io` (Web Sandbox & Infrastructure Analysis)
- **Verdict:** **True Positive — Malicious Phishing Campaign** (Zero-Day / Unclassified by automated engines at time of triage)

---

## 2. Investigation & Sandbox Analysis (`urlscan.io`)

To safely analyze the suspicious link without exposing a local browser to potential drive-by downloads or credential harvesting forms, the URL was submitted to the `urlscan.io` public sandbox (`Scan ID: October 22, 2026, 13:30:34 UTC`).

### Key Forensic Findings

1. **HTTP 302 Redirection Chain (Evasion Technique):**
   - **Submitted URL:** `hxxps://pusat-bantuan-gopay-co-id[.]pages[.]dev/4n1` (Hosted on Cloudflare Pages free tier, registered ~1 month prior).
   - **Effective Destination URL:** Redirected via `HTTP 302` to `hxxps://websitee[.]idd[.]fwh[.]is/gopay.co.id/4n1/` (Newly registered domain, only **2 days old** at the time of analysis, utilizing path spoofing `/gopay.co.id/` to deceive mobile users).
2. **Infrastructure & Certificate Analysis:**
   - **Primary Resolved IP:** `172.66.44.117` (`AS13335` — Cloudflare, Inc., US), used to mask the underlying origin hosting server.
   - **Network Footprint:** Contacted 7 IPs across 3 countries and 8 domains over 9 HTTP transactions.
   - **TLS/SSL Certificate:** Free automated certificate issued by **WE1** (Google Trust Services) on October 20, 2026 (valid for 3 months), demonstrating how attackers use HTTPS to appear legitimate.
3. **Visual & Brand Impersonation Verification:**
   - **Page Title:** `"GoPay Indonesia - Layanan Resmi"`
   - **Sandbox Screenshot:** Rendered a cloned GoPay customer support portal (_"Pusat Bantuan Gopay - Support"_) featuring fake help menu options designed to lure victims into entering sensitive account credentials or OTPs.
4. **Detection Gap Analysis (Zero-Day Nature):**
   - Both `urlscan.io` and **Google Safe Browsing** returned _"No classification"_ because the final payload domain (`websitee[.]idd[.]fwh[.]is`) had only been live for 2 days. This highlights why manual SOC triage and sandbox inspection are critical when automated reputation feeds have not yet flagged fresh phishing infrastructure.

![urlscan.io Phishing Investigation](../threat-intel/real-phising.png)
![urlscan.io Phishing Investigation](../threat-intel/phising-report.png)

---

## 3. Indicators of Compromise (IoCs) _(Defanged)_

| Indicator Type         | Value (Defanged)                                      | Context / Notes                                    |
| :--------------------- | :---------------------------------------------------- | :------------------------------------------------- |
| **Initial Lure URL**   | `hxxps://pusat-bantuan-gopay-co-id[.]pages[.]dev/4n1` | Cloudflare Pages redirector (`HTTP 302`)           |
| **Final Phishing URL** | `hxxps://websitee[.]idd[.]fwh[.]is/gopay.co.id/4n1/`  | Credential harvesting page using URL path spoofing |
| **Domain**             | `websitee[.]idd[.]fwh[.]is`                           | Newly registered (2 days old)                      |
| **IP Address**         | `172[.]66[.]44[.]117`                                 | Cloudflare CDN proxy (`AS13335`)                   |

---

## 4. Containment & Remediation Recommendations

1. **User Advisories:** Advised the recipient not to interact with the link, never share OTP/PIN codes, and verify support requests strictly through the official GoPay/Gojek mobile application.
2. **Abuse Reporting & Takedown:** Submitted phishing abuse reports to the hosting/CDN providers (**Cloudflare Abuse** for the `.pages.dev` redirector and the `.is` registrar/host) and flagged the URL on **Google Safe Browsing** / **urlscan.io** to protect other potential victims.
3. **Enterprise Defense Equivalent:** In a corporate SOC environment, block both domains at the Secure Web Gateway (SWG) / DNS sinkhole and query proxy logs to ensure no other users accessed the URLs.
