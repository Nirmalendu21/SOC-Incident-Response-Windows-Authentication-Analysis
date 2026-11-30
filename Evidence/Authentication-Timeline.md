Windows Authentication Timeline

1. Overview

This timeline summarizes the successful and failed Windows authentication events observed during the investigation.

2. Event Timeline

| Date and Time | Event ID | Logon Type | Event Description |
|---|---:|---:|---|
| 27-11-2026, 09:15:04 AM | 4624 | 2 | Successful Interactive Logon |
| 28-11-2026, 08:56:14 AM | 4624 | 2 | Successful Interactive Logon |
| 30-11-2026, 08:07:18 AM | 4624 | 2 | Successful Interactive Logon |
| [Insert actual timestamp] | 4624 | 7 | Successful Workstation Unlock |
| [Insert actual timestamp] | 4625 | 2 | Failed Interactive Logon |

Note: Replace the placeholder timestamps with the actual timestamps from your Event Viewer records. The successful logon timestamps above are based on the collected PowerShell output.*

3. Observations

- Multiple successful interactive logon events were recorded.
- A successful workstation unlock event was identified.
- A failed interactive logon event was also recorded.
- The failed event contained the source address 127.0.0.1.
- The failed event did not provide an account name.

4. Investigation Summary

The collected events demonstrate both successful and unsuccessful Windows authentication activity.

The available evidence does not establish a security compromise. Additional event correlation and contextual investigation would be necessary to determine whether the failed attempt was suspicious.

5. Conclusion

Windows Security logs provide useful information for monitoring authentication activity and supporting SOC incident investigations.