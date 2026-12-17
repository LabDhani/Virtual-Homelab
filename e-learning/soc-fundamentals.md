# SOC Fundamentals

- **Badge Earned:** SOC Member
- **Completed Date:** November 26, 2026
- **Key Takeaways:**
  - Learned Security Operations Center (SOC) workflows, Tier 1/2/3 analyst responsibilities, and core defensive tooling (SIEM, EDR, SOAR, Threat Intel).
    ![LetsDefend SOC Fundamentals Badge](./soc-fundamentals/soc-fundamentals.png)

---

- **Module Syllabus & Hands-On Lab Exercises:**
  Covered core Security Operations Center (SOC) architecture, analyst workflows, and practical telemetry investigation across the entire module syllabus:

1. **SOC Operations, Types & Analyst Roles:** Learned SOC operational models (In-house, Managed/MSSP, Hybrid) and Tier 1/2/3 analyst responsibilities, including alert lifecycle tracking from active monitoring queues to **Closed Alerts** archives.
   ![LetsDefend SOC Fundamentals](./soc-fundamentals/siem.png)

---

2. **SIEM & Log Management:** Practiced querying centralized firewall, proxy, and DNS logs to trace internal source IPs accessing external URLs (`https://github.com/apache/flink/compare` from `172.16.17.54`) and classifying log types (`DNS` queries involving `8.8.8.8`).
   ![LetsDefend SOC Fundamentals](<./soc-fundamentals/log-management(1).png>)
   ![LetsDefend SOC Fundamentals](<./soc-fundamentals/log-management(2).png>)
   ![LetsDefend SOC Fundamentals](./soc-fundamentals/log-management.png)

---

3. **Endpoint Detection and Response (EDR):** Investigated host-level execution telemetry by hunting file hashes (`83e0cfc95de1153d405e839e53d408f5` for `nmap` on host `EricProd`) and inspecting command-line execution trees (`C:/Windows/System32/mshta.exe` launching `Ps1.hta` on host `Roberto`).
   ![LetsDefend SOC Fundamentals](<./soc-fundamentals/edr(1).png>)
   ![LetsDefend SOC Fundamentals](<./soc-fundamentals/edr(2).png>)
   ![LetsDefend SOC Fundamentals](<./soc-fundamentals/edr(3).png>)
   ![LetsDefend SOC Fundamentals](./soc-fundamentals/edr.png)

---

4. **Threat Intelligence Feeds:** Enriched suspicious file hashes (`e1def6e8ab4b5bcb650037df234e2973`) against external threat intelligence repositories (**AbuseCH**) to validate malware reputation.
   ![LetsDefend SOC Fundamentals](<./soc-fundamentals/threat(1).png>)
   ![LetsDefend SOC Fundamentals](./soc-fundamentals/threat.png)

---

5. **SOAR & Common SOC Pitfalls:** Understood Security Orchestration, Automation, and Response (SOAR) playbook automation alongside common Tier 1 analytical mistakes (alert fatigue, incomplete log correlation, premature ticket closure).

- **SOC Relevance:**
  - Establishes core operational fluency across **SIEM**, **EDR**, **SOAR**, and **Threat Intelligence** platforms required for daily Tier 1 alert triage and escalation.
