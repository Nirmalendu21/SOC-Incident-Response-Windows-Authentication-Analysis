Windows Security Event ID Notes

1. Event ID 4624 – Successful Logon

Event ID 4624 is generated when Windows successfully creates a logon session.

Important Logon Types:
- Type 2 – Interactive Logon
- Type 3 – Network Logon
- Type 5 – Service Logon
- Type 7 – Workstation Unlock
- Type 10 – Remote Interactive Logon

2. Event ID 4625 – Failed Logon

Event ID 4625 is generated when a logon attempt fails.

Important Investigation Fields:**
- Account Name
- Logon Type
- Failure Reason
- Status and Sub Status
- Process Name
- Source Network Address

3. Investigation Objective

The objective is to analyze successful and failed Windows authentication events to understand login activity and identify potentially suspicious behavior.

4. Tools Used
- Windows 11
- Windows Event Viewer
- Windows Security Logs
- Windows PowerShell

5. Conclusion

Windows Security Event IDs 4624 and 4625 provide useful information for investigating authentication activity and identifying unusual login attempts.