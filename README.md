# Wazuh SIEM Lab: Agent Deployment and File Integrity Monitoring

A Blue Team lab that deploys a Wazuh 4.14.11 SIEM, connects a Windows and a Linux endpoint, and validates File Integrity Monitoring (FIM) alerts.

## Summary

- Deployed the Wazuh Virtual Appliance and verified the Manager, indexer, dashboard and Filebeat services
- Installed and registered agents on Windows 10 (10.0.0.4) and Kali Linux (10.0.0.3); both show Active
- Enabled realtime FIM on `C:\FIM_Test` (Windows) and `/opt/fim_test` (Linux)
- Validated file create, modify and delete events on both endpoints

| Event | Rule ID |
|---|---|
| File added | 554 |
| Integrity checksum changed | 550 |
| File deleted | 553 |

## Full Report

The step-by-step documentation, commands, configuration snippets, test results and alert analysis are in [`Wazuh_SIEM_Deployment_Report.pdf`](Wazuh_SIEM_Deployment_Report.pdf).

## Repository Contents

```
.
├── README.md
└── Wazuh_SIEM_Deployment_Report.pdf
```

## Tools

Wazuh 4.14.11 (Manager, Agent, FIM / syscheck), Windows 10 Home, Kali Linux 2026.2
