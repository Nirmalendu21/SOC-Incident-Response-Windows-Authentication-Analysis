SOC Incident Response – Windows Authentication Analysis

Project Overview

This project demonstrates a basic Security Operations Center (SOC) investigation using Windows Security Event Logs. The objective was to monitor and analyze successful and failed authentication events, identify relevant security event details, and document findings in an incident investigation report.

The investigation focuses on Windows Event IDs **4624 (Successful Logon)** and **4625 (Failed Logon)**.

Objectives

- Monitor Windows authentication activities.
- Identify successful and failed logon events.
- Analyze Windows Security Event Logs.
- Understand different Windows logon types.
- Build an authentication event timeline.
- Document investigation findings and security observations.

Tools and Technologies

- Windows 11
- Windows Event Viewer
- Windows PowerShell
- Windows Security Audit Policy
- Microsoft Word
- Git and GitHub

Windows Event IDs Investigated

| Event ID | Description |
|---|---|
| 4624 | An account was successfully logged on |
| 4625 | An account failed to log on |

Windows Logon Types

| Logon Type | Description |
|---|---|
| 2 | Interactive Logon |
| 3 | Network Logon |
| 5 | Service Logon |
| 7 | Workstation Unlock |
| 10 | Remote Interactive Logon (Remote Desktop) |

Investigation Methodology

1. Configure Windows Audit Policy

Enabled successful and failed logon auditing using PowerShell:

```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

Verified the audit policy:

```powershell
auditpol /get /subcategory:"Logon"
```

2. Collect Security Events

Opened Windows Event Viewer:

`Event Viewer → Windows Logs → Security`

Filtered the Security log using Event IDs:

- 4624
- 4625

### 3. Analyze Authentication Events

Reviewed event details, including:

- Date and time
- Event ID
- Logon type
- Account information
- Logon process
- Authentication package
- Source network address
- Failure status and sub-status

4. Export Event Logs

Used PowerShell to collect authentication events from the previous seven days and export them into CSV format for further analysis.

Key Findings

- Identified successful interactive logon events (Event ID 4624, Logon Type 2).
- Observed a successful workstation unlock event (Event ID 4624, Logon Type 7).
- Identified a failed logon event (Event ID 4625).
- Reviewed authentication details, including logon process, authentication package, status codes, and source address.
- Created an authentication timeline to organize observed events.

Investigation Note: The observed failed logon event confirms a failed authentication request. Its available details do not conclusively establish the exact cause or prove malicious activity.

Project Structure

```text
SOC-Incident-Response-Project/
│
├── 01-Screenshots/
│
├── 02-Logs/
│   ├── Security-Events-Analysis.csv
│   └── Event-IDs-Notes.md
│
├── 03-Evidence/
│   ├── Successful-Login-4624.md
│   ├── Failed-Login-4625.md
│   └── Authentication-Timeline.md
│
├── 04-Reports/
│   ├── SOC-Incident-Investigation-Report.docx
│   └── SOC-Incident-Investigation-Report.pdf
│
└── README.md
```

Skills Demonstrated

- Windows Event Log Analysis
- Authentication Monitoring
- Security Event Investigation
- PowerShell Basics
- Log Collection and Analysis
- Incident Documentation
- Security Event Correlation
- SOC L1 Investigation Fundamentals

Learning Outcomes

Through this project, I gained practical experience in monitoring Windows authentication events, understanding logon types, investigating failed authentication requests, collecting security evidence, and preparing an incident investigation report.

Conclusion

This project provided hands-on exposure to a basic SOC investigation workflow using native Windows security tools. It helped strengthen my understanding of authentication monitoring, event analysis, evidence documentation, and foundational SOC Analyst L1 responsibilities.

Disclaimer

This project was conducted in a personal Windows 11 learning environment for educational purposes. Logs and evidence are from the local system. Sensitive personal information has been excluded or should be redacted before public sharing.