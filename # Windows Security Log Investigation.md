# Windows Security Log Investigation

## Objective
Inspect Windows login events.

## Event IDs
- 4624: Successful logon
- 4625: Failed logon

## Procedure
1. Opened Event Viewer.
2. Navigated to Windows Logs > Security.
3. Filtered Event IDs 4624 and 4625.
4. Inspected available event details.

## Findings
- 4624 events:Audit Success
- 4625 events:Audit Failure
- Logon types:2
- Source addresses:microsoft windows security
- Any access errors:

## Conclusion
Only record observations verified on my system.