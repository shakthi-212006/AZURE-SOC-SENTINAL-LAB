# 🛡️ Azure SOC Lab — Microsoft Sentinel SIEM Project

![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Sentinel](https://img.shields.io/badge/Microsoft%20Sentinel-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Windows](https://img.shields.io/badge/Windows%20Server%202022-0078D4?style=for-the-badge&logo=windows&logoColor=white)

## Overview

I built this project to get real hands-on experience with a SIEM — not just watch tutorials, but actually deploy one and see what happens. I set up Microsoft Sentinel on Azure, exposed a Windows Server VM to the internet, and waited.

Within 1 HOUR , real attackers started hitting the server. Over the next few hours, Sentinel captured **26,700+ security events** from brute force attempts originating in Ukraine and India. I investigated the incidents, tracked the attacker IPs, and went through the full SOC analyst workflow from detection to response.

---

## Architecture
```
Windows Server 2022 VM
        ↓
Azure Monitor Agent
        ↓
Data Collection Rule (SOC-DCR)
        ↓
Log Analytics Workspace
        ↓
Microsoft Sentinel (SIEM)
        ↓
Detection → Alert → Incident → Response
```

---

## Azure Services Used

| Service | Purpose |
|---------|---------|
| Microsoft Sentinel | SIEM — detection, alerting, incident management |
| Log Analytics Workspace | Centralized log storage and KQL queries |
| Azure Monitor Agent | Log collection from VM |
| Data Collection Rule | Forward Security Events to workspace |
| Windows Server 2022 VM | Honeypot — intentionally exposed via RDP |
| Microsoft Defender Threat Intelligence | IP indicator management |

---

## What This Project Covers

- ✅ Deploying and configuring Microsoft Sentinel from scratch
- ✅ Ingesting logs via Azure Monitor Agent and Data Collection Rules
- ✅ Writing KQL queries to detect brute force attacks (Event ID 4625)
- ✅ Building a custom analytics rule that fires real alerts
- ✅ Investigating and managing security incidents end-to-end
- ✅ Adding threat intelligence indicators from live attack data
- ✅ Building a custom SOC dashboard in Azure Workbooks

---

## KQL Detection Query
```kql
SecurityEvent
| where EventID == 4625
| project TimeGenerated, Account, IpAddress, Computer
| order by TimeGenerated desc
```

---

## Results

| Metric | Value |
|--------|-------|
| Total Security Events | 26,700+ |
| Failed Login Attempts | 11,855+ |
| Attacker IPs Identified | 4 |
| Countries of Origin | Ukraine, India |
| Security Incidents Generated | 14 |
| Threat Intel Indicators Added | 1 |

### Top Attacker IPs

| IP Address | Country | Failed Attempts |
|-----------|---------|----------------|
| 185.156.73.173 | Ukraine | 5,946 |
| 92.63.197.9 | Ukraine | 5,892 |
| 27.62.56.253 | India | 12 |
| 157.51.121.211 | India | 5 |

---

## Screenshots

### Resource Group
![Resource Group](01-resource-group.png)

### Virtual Machine
![VM Overview](02-vm-overview.png)

### Log Analytics Workspace
![Log Analytics](03-loganalytics-workspace.png)

### Microsoft Sentinel
![Sentinel](04-sentinel-overview.png)

### Data Connectors
![Data Connectors](05-data-connectors.png)

### Brute Force Detection Rule
![Analytics Rule](06-analytics-rule.png)

### Incidents
![Incidents](07-incidents-list.png)

### Incident Detail
![Incident Detail](08-incident-detail.png)

### Live Attack Logs
![Attack Logs](09-logs-attack-data.png)

### Threat Intelligence
![Threat Intel](10-threat-intelligence.png)

### SOC Attack Dashboard
![Dashboard](11-soc-attack-dashboard.png)

---

## Key Takeaways

The most interesting part of this project was seeing how fast real attackers find an exposed service. The VM had RDP open for less than an hour before the brute force attempts started flooding in. Sentinel handled everything automatically — ingesting the logs, firing the alert, and creating the incident. My job was to investigate, confirm it was a true positive, and close it out.
It gave me a solid understanding of what day-to-day SOC work actually looks like.
