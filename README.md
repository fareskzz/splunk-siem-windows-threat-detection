# SIEM Deployment & Threat Detection Using Splunk Enterprise

## Overview
This repository documents an end-to-end deployment of a Security Information and Event Management (SIEM) pipeline using **Splunk Enterprise 10.4.0**. The environment routes real-time Windows Security Event Logs from a host machine to a Splunk indexer on Kali Linux for ingestion, search engineering, threat detection, and attack surface analysis[cite: 7].

## Architecture & Data Flow
* **Splunk Indexer / Server:** Kali Linux 2025.2 (VMware) — `192.168.222.133`[cite: 7]
* **Monitored Endpoint (Client):** Windows 11 Host (`LENOVO`)[cite: 7]
* **Log Forwarding Agent:** Splunk Universal Forwarder listening on TCP Port `9997`[cite: 7]
* **Log Ingestion Sources:** `WinEventLog:Security`, `WinEventLog:System`, `WinEventLog:Application`[cite: 7]

## Operational Matrix & Port Mapping
| Component / Port | Protocol | Service / Function | Security Risk & Mitigations |
| :--- | :--- | :--- | :--- |
| **Port 8000** | TCP | Splunk Web UI Dashboard | Web Admin Panel — Enforce MFA & IP Restrict[cite: 7] |
| **Port 9997** | TCP | Splunk Data Receiver Input | Ingestion Port — Restrict to Universal Forwarders[cite: 7] |
| **Port 8089** | TCP | REST API / Management Port | Mgmt API — Disable external routing[cite: 7] |
| **Port 22** | TCP | SSH Server Access | OS Control — Require SSH Keys & disable root login[cite: 7] |

## Key Capabilities & Detection Engineering
* **SPL Querying:** Filtered index data using Splunk Processing Language (`search source="WinEventLog:*" index="main"`)[cite: 7].
* **Event Investigation:** Analyzed high-frequency **EventCode 4798** (Local group membership enumeration) for potential automated discovery activity[cite: 7].
* **Reconnaissance Detection:** Modeled Nmap port scan detection rules using Windows Filtering Platform events (**EventCode 5156/5157**)[cite: 7].

## Full Documentation
Download the complete implementation report: [SIEM Splunk Deployment Report PDF](docs/SIEM_Splunk_Report.pdf)[cite: 7].