# Real Phishing Gopay

## Overview

- **Date:** October 22, 2026
- **Vector:** Forwarded WhatsApp message (Social Engineering / Smishing)
- **Tools Used:** `urlscan.io`, `VirusTotal`
- **Result:** Confirmed Phishing (Brand Impersonation)

---

## 1. Initial Incident (WhatsApp)

A close contact received a forwarded WhatsApp message claiming there was a suspicious **GoPay PayLater loan request of IDR 4,000,000** from an unknown device (`Oppo Reno 05 - Android 13`).

The message pressured the victim to immediately cancel the transaction via a fake link (`hxxps://pusat-bantuan-gopay-co-id.pages.dev/4n1`) and warned them not to open their official GoPay app—a classic tactic to prevent the victim from verifying their actual account balance.

![WhatsApp Phishing](../threat-intel/real-phising.png)

---

## 2. Sandbox & Redirection Analysis (`urlscan.io`)

Instead of opening the link directly, I ran it through **`urlscan.io`** to inspect the network behavior and page content safely:

- **Redirect Chain:** The initial `.pages.dev` URL performed an `HTTP 302` redirect to `hxxps://websitee.idd.fwh.is/gopay.co.id/4n1/`.
- **Domain Age & Hosting:** The final domain (`websitee.idd.fwh.is`) was registered only **2 days prior** and routed behind Cloudflare (`172.66.44.117`). It also used URL path spoofing (`/gopay.co.id/`) to look legitimate on mobile screens.
- **Page Content:** The sandbox screenshot showed a cloned _"Pusat Bantuan GoPay"_ support page designed to steal user credentials/OTPs.
- **Initial Detection Gap:** Because the final domain was brand new (2 days old), both `urlscan.io` and Google Safe Browsing showed _"No classification"_ during the initial scan.

![urlscan.io Analysis](../threat-intel/phising-report.png)

---

## 3. Threat Intelligence Check (`VirusTotal`)

Checking the initial redirector URL (`hxxps://pusat-bantuan-gopay-co-id.pages.dev/4n1`) on **VirusTotal** confirmed malicious activity, with **7/93 security vendors** (including BitDefender, ESET, Fortinet, and Netcraft) flagging it as **Phishing / Malicious**.

![VirusTotal Detection](../threat-intel/virus-total.png)

---

## 4. Indicators of Compromise (IoCs)

- **URL:** `hxxps://pusat-bantuan-gopay-co-id.pages.dev/4n1`
- **Final Payload URL:** `hxxps://websitee.idd.fwh.is/gopay.co.id/4n1/`
- **Malicious Domain:** `websitee.idd.fwh.is`
- **Resolved IPs:** `172.66.44.117`, `172.66.44.189` (Cloudflare)

---

## 5. Action Taken

- Advised the contact to ignore the message, block the sender, and never click links outside the official GoPay/Gojek app.
- Reported the phishing URLs to **Cloudflare Abuse** and **Google Safe Browsing** for takedown.
