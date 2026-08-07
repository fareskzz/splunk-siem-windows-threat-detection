# SIEM Deployment & Threat Detection Using Splunk Enterprise

## Overview

This repository documents an end-to-end SIEM implementation using **Splunk Enterprise 10.4.0** in a VMware virtual lab. A Kali Linux 2025.2 VM acts as the Splunk indexer/search head, while a Windows 11 host (`LENOVO`) forwards Windows Event Logs using the Splunk Universal Forwarder.

The project demonstrates log ingestion, SPL-based investigation, Windows security event analysis, reconnaissance detection, and hardening of the SIEM infrastructure.

> **Report date:** May 21, 2026  
> **Environment:** VMware Workstation / Virtual Lab  
> **SIEM:** Splunk Enterprise 10.4.0  
> **Server:** Kali Linux 2025.2  
> **Client:** Windows 11 (`LENOVO`)

## Architecture

```text
Windows 11 Host (LENOVO)
        |
        | Splunk Universal Forwarder
        | TCP 9997
        v
Kali Linux 2025.2 VM
Splunk Indexer + Search Head
        |
        v
Splunk Web / SPL Investigation
```

### Data Flow

1. Windows generates Security, System, and Application events.
2. The Universal Forwarder monitors the Windows Event Log sources.
3. Events are forwarded to Splunk over TCP port 9997.
4. Splunk parses and indexes the events in the `main` index.
5. The analyst investigates the data through Splunk Web and SPL queries.

## Environment

| Component | Configuration |
|---|---|
| SIEM Server | Kali Linux 2025.2 (amd64) |
| Monitored Endpoint | Windows 11 (`LENOVO`) |
| SIEM Platform | Splunk Enterprise 10.4.0 |
| Forwarder | Splunk Universal Forwarder |
| Hypervisor | VMware Workstation |
| Index | `main` |
| Receiving Port | TCP 9997 |
| Web Interface | TCP 8000 |
| Management API | TCP 8089 |
| Log Sources | Security, System, Application |

## Implementation

The project covered:

- Splunk Enterprise installation on Kali Linux
- Post-installation configuration and boot-start setup
- Splunk receiving-port configuration
- Windows Universal Forwarder deployment
- Windows Event Log collection
- SPL search and field analysis
- Security event investigation
- Nmap reconnaissance analysis
- SIEM attack-surface review
- Security hardening recommendations

The implementation also included troubleshooting installation issues such as an invalid/corrupted package and incorrect package filenames before the successful Splunk installation.

## Log Collection

The Windows Universal Forwarder was configured to monitor:

```text
WinEventLog:Security
WinEventLog:System
WinEventLog:Application
```

Example search used to verify ingestion:

```spl
search source="WinEventLog:*" index="main"
```

The report documents more than 100 EventCodes across the collected logs, with events spanning May 6–21, 2026.

## Detection & Investigation

### EventCode 4798 — Local Group Membership Enumeration

The lab observed repeated **EventCode 4798**, which indicates that a user's local group membership was enumerated. The report notes that repeated/high-frequency occurrences can indicate reconnaissance, automated enumeration tools, or legitimate administrative/security activity.

A production detection could alert on abnormal spikes in this event.

### Nmap Reconnaissance

The project analyzed the Splunk server's exposed services using:

```bash
nmap -Pn 192.168.222.133
```

The report identifies the following expected services:

| Port | Service | Purpose |
|---:|---|---|
| 22 | SSH | Kali Linux remote access |
| 8000 | Splunk Web | Web UI and search |
| 8089 | Splunk Management | REST API / management |
| 9997 | Splunk Receiver | Universal Forwarder data input |

The report also models Windows Filtering Platform events **5156** and **5157** as telemetry for detecting high-volume connection attempts associated with reconnaissance.

## Detection Queries

The reusable SPL examples from the lab are available in [`Detection_Rules/SPL_queries.md`](Detection_Rules/SPL_queries.md).

## Detection Engineering Roadmap

The next natural extension of this lab is to turn the investigated events into reusable SOC detections, including:

- Failed-logon and brute-force detection
- Privilege-escalation monitoring
- Abnormal local-group enumeration detection
- Reconnaissance / port-scan detection using Windows Filtering Platform telemetry
- Account lockout monitoring
- Security dashboards for analyst triage

## Security Recommendations

The assessment recommends:

- Restricting Splunk Web access to management IPs
- Enabling TLS/SSL for Splunk Web and the REST API
- Enforcing strong Splunk account credentials and MFA
- Restricting or disabling remote management access where unnecessary
- Hardening SSH and disabling root SSH login
- Using key-based SSH authentication and fail2ban
- Adding Sysmon for enhanced Windows telemetry
- Creating alerts for abnormal EventCode 4798 activity
- Building port-scan detections using 5156/5157 events
- Creating dashboards for failed logons, privilege escalation, and account lockouts

## Project Structure

```text
.
├── README.md
├── Report/
│   └── SIEM_Splunk_Report.pdf
├── Detection_Rules/
│   └── SPL_queries.md
├── Investigation/
│   └── EventCode_4798_Investigation.md
├── Documentation/
│   └── Security_Recommendations.md
└── Evidence/
    └── screenshots/
```

## Skills Demonstrated

- Security Operations Center (SOC) workflow
- SIEM deployment and administration
- Splunk Enterprise
- Splunk Universal Forwarder
- SPL query development
- Windows Event Log analysis
- Security event investigation
- Reconnaissance detection
- Network security analysis
- SIEM hardening

## Full Report

The complete implementation and security analysis report is included in the [`Report/`](Report/) directory.

## Author

**Fares Khzouz**  
Cybersecurity Student | Security Analyst / SOC Aspirant
