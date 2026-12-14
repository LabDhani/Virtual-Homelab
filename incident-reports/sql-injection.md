# Incident Report: DVWA Deployment & SQL Injection Detection

## 1. Executive Summary

- **Incident Date:** December 7, 2026
- **Attack Type:** SQL Injection (SQLi) — Authentication/Query Manipulation
- **MITRE ATT&CK Mapping:** T1190 (Exploit Public-Facing Application)
- **Attacker Source:** Kali Linux (`10.0.2.3`)
- **Target Asset:** Ubuntu Server (`dantarget` / `10.0.2.4`, Apache2 + PHP 8.5 + MariaDB)
- **SIEM Detection:** Wazuh SIEM (`10.0.2.15`, Agent ID `002`)
- **Verdict:** **True Positive** (Simulated Attack) — Unauthorized database record enumeration via SQLi (`Rule ID 31106`).

---

## 2. Environment Setup & Log Forwarding Configuration

### A. Web Stack Deployment on Target (`dantarget`)

A vulnerable web application environment (**DVWA**) was manually deployed on the Ubuntu Server target (`10.0.2.4`) by installing and configuring **Apache2**, **PHP 8.5** (`php8.5`, `libapache2-mod-php8.5`, `php8.5-gd`), and **MariaDB Server**.

![Apache2 and PHP Stack Setup](./images/make-dvwa.png)

### B. Wazuh Agent Apache Log Monitoring

To enable real-time web attack detection, the Wazuh Agent (`v4.14.10`) on `dantarget` was configured in `/var/ossec/etc/ossec.conf` to monitor Apache's access log:

```xml
<localfile>
  <log_format>apache</log_format>
  <location>/var/log/apache2/access.log</location>
</localfile>
```

After restarting `wazuh-agent`, inspection of `/var/ossec/logs/ossec.log` confirmed `wazuh-logcollector` actively analyzing `/var/log/apache2/access.log`.

![Wazuh Agent Apache Log Configuration](./images/dvwa-wazuh.png)
![Wazuh Agent Apache Log Configuration](./images/checkstatus-wazuh-agent-apache2.png)
![Wazuh Agent Apache Log Configuration](./images/status-apache2-mariadb.png)

---

## 3. Attack Execution: SQL Injection (Red Team Phase)

From the Kali Linux attacker browser, the **DVWA SQL Injection** module (`http://10.0.2.4/dvwa/vulnerabilities/sqli/`) was targeted using a classic boolean-based SQL injection payload:

- **Payload Injected:** `1' OR '1'='1`
- **Captured HTTP GET Request:**
  ```text
  GET /dvwa/vulnerabilities/sqli/?id=1%27+OR+%271%27%3D%271&Submit=Submit HTTP/1.1
  ```
- **Impact:** The application failed to sanitize user input, causing the backend MariaDB query to evaluate as always true and dump all user records (`admin`, `Gordon Brown`, `Hack Me`, `Pablo Picasso`, `Bob Smith`).

![DVWA SQL Injection Exploitation](./images/sqlinjection.png)

---

## 4. SIEM Detection & Alert Triage (Wazuh)

Wazuh Manager ingested the Apache access log from `dantarget` (`agent.id: 002`) and flagged the malicious URI string in the **Threat Hunting** module (`query: rule.groups: "web"`):

| Timestamp (UTC)            | Agent               | Rule ID   | Level | Rule Description                            |
| :------------------------- | :------------------ | :-------- | :---- | :------------------------------------------ |
| Dec 7, 2026 @ 07:18:29.889 | `dantarget` (`002`) | **31106** | **6** | `A web attack returned code 200 (success).` |

- **Alert Significance:** Rule `31106` specifically alerts when an HTTP request containing web attack signatures (such as URL-encoded SQLi operators `%27`, `OR`, `%3D`) receives an **HTTP 200 OK** response, indicating the exploit likely succeeded rather than being blocked (`403`/`404`).

![Wazuh SQL Injection Alert](./images/monitoring-sqli.png)

---

## 5. Indicators of Compromise (IoCs)

- **Target URL:** `http://10.0.2.4/dvwa/vulnerabilities/sqli/`
- **Malicious Query String:** `?id=1%27+OR+%271%27%3D%271&Submit=Submit`
- **HTTP Status Code:** `200 OK` (Successful data retrieval)

---

## 6. Remediation & Hardening Recommendations

1. **Use Parameterized Queries (Prepared Statements):** Replace dynamic SQL string concatenation in PHP with PDO or MySQLi prepared statements so user input is treated strictly as data, not executable SQL commands.
2. **Input Validation & Sanitization:** Enforce strict server-side type checking (e.g., validating that `id` is strictly an integer).
3. **Deploy a Web Application Firewall (WAF):** Implement ModSecurity on Apache2 with the OWASP Core Rule Set (CRS) to automatically inspect and block SQLi payloads before they reach the application.
4. **Principle of Least Privilege:** Restrict the database user account used by the web application so it only has permissions required for normal operation.
