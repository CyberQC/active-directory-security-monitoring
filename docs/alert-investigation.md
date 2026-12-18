# SOC Alert Investigation — Authentication Activity

**Report ID:** AD-LAB-001 (assigned retrospectively)  
**Environment:** Personal Active Directory lab  
**Date:** October 15, 2026  
**Disposition:** Alert delivery validated; successful authentication/unlock detection demonstrated; unauthorized access and compromise not established.

## Observed evidence

| Artifact | Observation |
|---|---|
| Historical Splunk alert name | MyDFIR-Unauthorized-Successful-Login-RDP |
| Historical SPL filter | EventCode 4624; Logon_Type 7 |
| Result context in Slack | Alert name, event timestamp, lab user, source address |
| Event timestamp | 1792082969.865 (2026-10-15 16:49:29.865 UTC / 12:49:29.865 EDT) |
| Slack action response | HTTP 200, ok=true, success=true, warning missing_charset |
| Final notification | Operator reported a populated message after activation |
| Email approval | Operator stated completion later the same day |

The Slack API response was pasted at 16:51:32 UTC; the operator identified the inactive workflow at 17:00:29 UTC, reported success at 17:00:40, and pasted the populated notification at 17:04:23. The epoch belongs to the alert event, not necessarily the notification delivery time. These records may concern different executions, so no latency metric is inferred.

## Interpretation
The historical search filters for successful logon/unlock activity, not a new RDP session. A source-address filter alone cannot prove lack of authorization. The actual raw event XML, computer name in the final message, other authentication records and authorization ticket are not available. The project verifies automated alert handling, but not a real unauthorized login, compromised credentials or account containment.

## Proposed enterprise disposition workflow
1. Review the saved search and original event, including logon type, target host, source address, user and timestamp.
2. Check account role, permitted access paths and expected work context. Validate authorization independently.
3. Review related authentication successes/failures and relevant endpoint/network records within an initial time window, extending scope as necessary.
4. Distinguish a benign expected unlock from a remote-interactive session and from an unauthorized use of credentials.
5. Escalate if suspicious evidence persists. Request human approval for any account-impacting action, record the owner/reason and preserve the audit trail. Close a verified authorized test as such.

This playbook is a proposed analysis framework, not an account change performed or a real incident confirmed in this lab.
