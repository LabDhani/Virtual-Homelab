# SIEM-101

- **Badge Earned:** SIEM 101
- **Completed Date:** December 06, 2026
- **Key Takeaways:**
  - Understood core SIEM architecture: log collection/forwarding, parsing, normalization, indexing, and correlation rules.
  - Learned how raw endpoint and network logs are transformed into actionable security alerts.
    ![LetsDefend SIEM 101 Badge](./siem-101/siem-101.png)

---

- **Module Syllabus & Key Technical Concepts:**
  Covered end-to-end SIEM architecture, log ingestion pipelines, storage optimization, and detection rule logic across all lessons:

1. **SIEM Introduction & Log Collection:** Differentiated between **Agent-based** (e.g., Splunk _Universal Forwarder_, Wazuh Agent with built-in parsing, buffering, and log rotation) and **Agentless** log collection methods across Linux (`/var/log/auth.log`), Windows, firewall, and proxy sources.
   ![LetsDefend SIEM 101 Badge](./siem-101/log-collection.png)

---

2. **Log Aggregation & Parsing:** Understood the core functions of a log aggregator (**Filtering, Parsing, and Enrichment**—distinct from downstream SIEM correlation/analysis) and practiced calculating SIEM ingestion throughput in **Events Per Second (EPS)** (e.g., `150,000 logs/minute = 2,500 EPS`).
   ![LetsDefend SIEM 101 Badge](./siem-101/log-aggregation.png)

---

3. **Log Storage Architecture:** Learned why SIEM storage prioritizes **read/write query speed** and append-only immutability rather than frequent data updates or deletions, ensuring fast forensic searches and log integrity.
   ![LetsDefend SIEM 101 Badge](./siem-101/log-storage.png)

---

4. **Alerting & Detection Methods:** Contrasted detection rule strategies—using **Blocklists (Blacklists)** to trigger immediate alerts on known malicious IoCs (e.g., confirmed malicious IP addresses), while recognizing the high administrative overhead of maintaining strict **Allowlists (Whitelists)** in dynamic environments.
   ![LetsDefend SIEM 101 Badge](./siem-101/alerting.png)

- **SOC Relevance:**
  - Directly reinforces my hands-on deployment and tuning of **Wazuh SIEM** (configuring `<localfile>` log collectors, monitoring EPS load, and analyzing correlation rules).
