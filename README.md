# Active Directory Security Monitoring & SOAR Automation Lab

A cloud-based security lab built on Vultr to practice Windows domain administration, centralized authentication log collection, Splunk detection engineering, and automated security triage using Shuffle and Slack.

**Completed:** October 2026 · **Environment:** Personal, tutorial-guided lab (MyDFIR Active Directory 2.0)

## Architecture

![Active Directory security monitoring architecture](assets/architecture.png)

Solid paths represent the recovered operational configuration and alert-delivery workflow. Dashed paths represent intended or incompletely evidenced capabilities. This diagram was reconstructed for the portfolio from the original lab design and operation records; it is not the tutorial author's image.

## Lab infrastructure

| Component | Role |
|---|---|
| Windows Server domain controller | Active Directory Domain Services, DNS, Windows Security event collection |
| Windows domain-joined test machine | Authorized authentication activity |
| Ubuntu-based Splunk Enterprise server | Centralized SIEM, SPL searches and alerts |
| Vultr VPC | Private communication among the three cloud VMs |
| Shuffle SOAR | Webhook-triggered workflow and message formatting |
| Slack | SOC notification channel |
| Email approval | Human-in-the-loop response decision; completion self-reported |

The lab used the `MYDFIR.local` domain. The test machine used the domain controller's private address for DNS and successfully joined the domain. Public addresses and credentials are excluded.

## Implementation

### 1. Collect and forward Windows Security events

Configured Splunk Universal Forwarder on the domain controller to collect its Security event log and send data to the dedicated Splunk index.

```ini
[WinEventLog://Security]
index = mydfir-ad
disabled = false
```

The recovered [inputs.conf](configs/inputs.conf) contains this exact historical fragment. The forwarder destination was confirmed in the conversation, but the complete deployed `outputs.conf` was not recovered. See [lab configuration notes](configs/README.md).

### 2. Develop an authentication detection in SPL

The historical search is preserved exactly:

```spl
index = mydfir-ad EventCode=4624 (Logon_Type=7) Source_Network_Address!="-" Source_Network_Address!=40.*
|stats count by _time,ComputerName,Source_Network_Address,user,Logon_Type
```

**Detection review:** Windows Event ID 4624 records successful logons. Logon Type 7 represents an unlock, whereas Type 10 represents a remote interactive logon (including RDP). The original search was named as an unauthorized RDP alert, but its filters alone do not substantiate that conclusion. The `40.*` exclusion is specific to the lab search, not an authoritative trusted-network list. I preserve the original query as historical evidence and provide a separate [RDP investigation candidate](detections/rdp-hunt-proposed.spl), which has not been tested live. See [detection notes](detections/README.md).

### 3. Integrate Splunk with Shuffle and Slack

Splunk alert results were sent to a Shuffle webhook, then mapped to the Slack message action. The original workflow contained these dynamic references:

```text
Alert: $exec.search_name
Time: $exec.result._time
User: $exec.result.user
SourceIP: $exec.result.Source_Network_Address
```

![Recovered Shuffle workflow and message template](assets/shuffle-message-template.png)

*Original lab screenshot: the webhook and Slack action with dynamic field mappings. This was captured during troubleshooting, before the successful populated message.*

### 4. Troubleshoot notification delivery

The default Slack OAuth flow initially failed with an invalid-permissions error. After configuring app authentication, the Slack API accepted a message, but the fields were empty. The workflow had not been activated. Starting it allowed the actual alert data to populate the message.

| OAuth installation failure | Empty notification fields |
|---|---|
| ![OAuth rejection](assets/slack-oauth-error.png) | ![Empty Slack alert](assets/slack-empty-notifications.png) |

*Original screenshots cropped to remove workspace and account identifiers. These show intermediate failures, not the final output.*

Detailed investigation and resolution: [troubleshooting notes](docs/troubleshooting.md).

## Results and validation

On October 15, 2026, Slack's `chat.postMessage` action returned HTTP 200 with `ok: true`. After workflow activation, the recovered conversation recorded a populated Slack notification:

```text
Alert: MyDFIR-Unauthorized-Successful-Login-RDP
Time: 1792082969.865
User: [LAB_USER]
SourceIP: [REDACTED]
```

This is a redacted transcription of the actual reported notification, not a recreated screenshot. Its timestamp converts to **2026-10-15 16:49:29.865 UTC**.

| Capability | Evidence level |
|---|---|
| AD infrastructure and domain join | Recorded configuration and operation |
| Windows Security log forwarding to Splunk | Recorded configuration and alert pipeline |
| SPL authentication search | Exact historical query recovered |
| Splunk → Shuffle → Slack | Successful API result and populated message |
| Email approval in Shuffle | Completion explicitly confirmed in historical conversation |
| Automated account disablement | Not verified; no successful execution evidence recovered |

## SOC investigation and human approval

A successful logon or unlock by itself does not establish compromise. I would review the source, target host, account context, related authentication events and authorized-access policy, then decide whether to close or escalate the alert. An email approval stage was added to the lab to keep account-impacting response decisions under analyst control. There is no recovered evidence that an AD account was actually disabled by the playbook.

See the [alert investigation report](docs/alert-investigation.md) for observed evidence, limitations and a proposed response process.

## Repository contents

- [Infrastructure and forwarder configuration](configs/README.md)
- [Recovered and proposed SPL searches](detections/README.md)
- [Shuffle variable mapping and approval notes](configs/shuffle-workflow.md)
- [Troubleshooting record](docs/troubleshooting.md)
- [SOC alert investigation](docs/alert-investigation.md)
- [Evidence provenance](docs/evidence.md)
- [Resume and interview preparation](docs/interview.md)
- [Sanitized execution excerpts](evidence/notification-excerpts.json)

## Limitations and next steps

This was a personal training deployment, not a production security system. Exact OU/GPO policies, the Sysmon policy, the full forwarder output configuration, approval run details, and the final account-disable result were not recovered. The original search did not establish RDP or unauthorized access. Next steps: validate Type 10 on monitored destination hosts, use an approved allowlist and user/host context, test alert deduplication and negative controls, validate approval outcomes and audit trails, and restrict response privileges.

## Acknowledgments and references

The lab followed MyDFIR's Active Directory 2.0 tutorial series. Screenshots show my own workflow troubleshooting; the architecture diagram is a portfolio reconstruction.

- [Microsoft: Windows Security Event 4624](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)
- [Splunk: Windows event log monitoring](https://help.splunk.com/en/splunk-enterprise/get-started/get-data-in/9.4/get-windows-data/monitor-windows-event-log-data-with-splunk-enterprise)
- [Splunk: date and time functions](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.6/evaluation-functions/date-and-time-functions)
- [Slack: chat:write scope](https://docs.slack.dev/reference/scopes/chat.write/)
