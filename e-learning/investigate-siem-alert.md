# Investigate SIEM Alert

- **Badge Earned:** How to Investigate a SIEM Alert?
- **Completed Date:** December 03, 2026
- **Key Takeaways:**
  - Practiced step-by-step alert triage workflows: initial alert review, log correlation, endpoint/process verification, and threat intelligence enrichment.
  - Differentiated between **True Positive** and **False Positive** alerts and documented escalation criteria for Tier 2 analysts.
    ![LetsDefend How to Investigate a SIEM Alert Badge](./investigate-siem-alert/investigate-siem-alert.png)

---

- **Module Syllabus & Hands-On Investigation Walkthrough:**
  Practiced a structured, end-to-end Tier 1 SOC alert triage workflow using a simulated phishing & malware incident (**Rule `SOC282` — Phishing Alert - Deceptive Mail Detected**, `EventID: 257`):

1. **Alert Queue & Ownership Management (Detection):** Learned how to claim alerts from the **Main Channel** (_Take Ownership_), execute structured response playbooks, and document final verdicts before closing cases in the **Investigation Channel**.
   ![LetsDefend How to Investigate a SIEM Alert](./investigate-siem-alert/detection.png)

---

2. **Case Creation & Playbook Initial:** Extracted core alert metadata (`Event Time: May 13, 2024, 09:22 AM`, `Type: Exchange`, `SMTP Address: 103.80.134.63`, `Source: free@coffeeshooop.com`, `Destination: Felix@letsdefend.io`).
   ![LetsDefend How to Investigate a SIEM Alert](./investigate-siem-alert/playbook.png)
   ![LetsDefend How to Investigate a SIEM Alert](<./investigate-siem-alert/playbook(1).png>)

---

3. **Email Security Analysis:** Inspected email headers, delivery status (`Allowed`), social engineering lures (`Subject: Free Coffee Voucher`), and malicious compressed attachment (`free-coffee.zip`).
   ![LetsDefend How to Investigate a SIEM Alert](./investigate-siem-alert/email-analysis.png)
   ![LetsDefend How to Investigate a SIEM Alert](<./investigate-siem-alert/email-analysis(1).png>)

---

4. **Network & Raw Log Correlation:** Pivoted to **Log Management** to trace post-delivery network activity from the compromised host (`172.16.20.151`). Identified outbound `TCP` Command-and-Control (C2) communication (`Action: FW Permit`) to external IP `37.120.233.226` over port `3451` initiated by `coffee.exe` after file download at `12:59 PM`.
   ![LetsDefend How to Investigate a SIEM Alert](./investigate-siem-alert/network.png)
   ![LetsDefend How to Investigate a SIEM Alert](./investigate-siem-alert/log-analysis.png)
   ![LetsDefend How to Investigate a SIEM Alert](<./investigate-siem-alert/log-analysis(1).png>)

---

5. **Endpoint Security & Process Analysis:** Verified host-level execution artifacts (process tree, network actions, terminal history, and browser history) to confirm malware execution and determine containment requirements (host isolation & IOC blocking).
   ![LetsDefend How to Investigate a SIEM Alert](./investigate-siem-alert/endpoint-analysis.png)
   ![LetsDefend How to Investigate a SIEM Alert](<./investigate-siem-alert/endpoint-analysis(1).png>)
   ![LetsDefend How to Investigate a SIEM Alert](<./investigate-siem-alert/endpoint-analysis(2).png>)

- **SOC Relevance:**
  - Demonstrates practical proficiency in multi-source log correlation (Email Security + Firewall/Network Logs + EDR Process Telemetry) and structured SOC playbook execution.
