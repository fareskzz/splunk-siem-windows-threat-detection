# SIEM Security Recommendations

The following recommendations are based on the security hardening and monitoring improvements documented in the implementation report.

## Splunk Server Hardening

1. Restrict Splunk Web (TCP 8000) to authorized management IP addresses.
2. Enable TLS/SSL for Splunk Web and the management REST API.
3. Change default Splunk credentials and enforce strong password requirements.
4. Disable remote management access on TCP 8089 when it is not required.
5. Harden SSH by disabling root login and using key-based authentication.
6. Deploy fail2ban for SSH protection.

## Log Collection

7. Collect Windows Security, System, and Application event logs.
8. Enable Sysmon for additional process, network, and file telemetry.
9. Maintain real-time log forwarding to minimize detection delay.
10. Optimize field extraction for high-volume EventCode searches.

## Detection & Alerting

11. Alert on abnormal EventCode 4798 activity, such as 10+ events from the same account within 5 minutes.
12. Detect potential port scanning by correlating Windows Filtering Platform events 5156/5157 by source IP.
13. Build dashboards for failed logons (4625), privilege escalation (4672), and account lockouts (4740).
14. Integrate Splunk with a ticketing system for high-severity incidents.

## Attack Surface Considerations

The lab identified four important exposed services on the Splunk server:

| Port | Service | Primary Security Consideration |
|---:|---|---|
| 22 | SSH | Protect against brute force and unauthorized OS access |
| 8000 | Splunk Web | Restrict administrative access and protect authentication |
| 8089 | Splunk REST API | Restrict to trusted management systems |
| 9997 | Splunk Data Receiver | Restrict ingestion to authorized forwarders |

These controls should be evaluated before exposing a Splunk deployment beyond an isolated lab environment.
