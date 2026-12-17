Realistic SOC alert scenario

Alert: Multiple Failed Logon Attempts
Alert ID: SOC-001
Host: PC-ACCOUNTS-01
Account: employee01
Source IP: 192.168.1.50
Event ID: 4625
Failed attempts: 8
Time window: 5 minutes
Additional event: One successful login afterward.

10:00:01 EventID=4625
Account=employee01
SourceIP=192.168.1.50

10:00:20 EventID=4625
Account=employee01
SourceIP=192.168.1.50

10:01:10 EventID=4625
Account=employee01
SourceIP=192.168.1.50

10:04:45 EventID=4624
Account=employee01
SourceIP=192.168.1.50


Alert: Multiple Failed Logon Attempts

Affected Account: employee01
Affected Host: PC-ACCOUNTS-01
Observed Events: 8 failed and 1 successful logon
Event IDs: 4625 and 4624

Initial Assessment:
Repeated failed authentication attempts were
followed by a successful login.

Risk:
Potential account compromise. Not confirmed.

Next Steps:
1. Verify source device.
2. Confirm activity with account owner.
3. Review subsequent events.
4. Escalate if activity is unauthorized.

Status: Under Investigation