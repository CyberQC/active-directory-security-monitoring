# Detection engineering

## Original historical search
[original-unlock-search.spl](original-unlock-search.spl) preserves the query pasted by the lab operator on October 15, 2026 at 17:06 UTC. Its original alert name was `MyDFIR-Unauthorized-Successful-Login-RDP`.

- Event ID 4624 is successful logon.
- Type 7 is workstation/session unlock, not new RDP authentication.
- `Source_Network_Address!="-" ` excludes the dash placeholder; `Source_Network_Address!=40.*` excludes the lab-specific prefix, not all trusted sources.
- `stats count by` groups on event time, computer, source, user and type. Missing grouping fields may affect returned results.

## Proposed RDP hunt — not run in the lab
[rdp-hunt-proposed.spl](rdp-hunt-proposed.spl) uses Type 10 for remote interactive logons, drops the arbitrary 40.* exclusion and adds a readable timestamp with timezone offset. It is a **hunt candidate**, not an unauthorized-access verdict. It retains the recovered field names and assumes they are extracted consistently; adapt them to the local Windows add-on, event format and data model.

Validate on the destination endpoint because logon evidence is recorded on the computer accessed. Inventory approved jump hosts, VPN egress, authorized users and expected time windows before building a policy-aware alert. Correlate related logon failures, account and group changes where present, and RDP session telemetry; test expected and unexpected sessions separately. Account lockout or disablement requires independent investigation and approval.

The historical discussion suggested `strftime(_time, "%Y-%m-%d %H:%M:%S")` and `$exec.result.readable_time`. The proposed file includes an explicit timezone offset as a portfolio improvement. Neither the new search nor message modification has been verified against a live Splunk instance.

Reference: [Microsoft Event 4624](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624).
