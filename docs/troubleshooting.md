# Troubleshooting record

| Date (UTC) | Symptom | Findings and outcome |
|---|---|---|
| Oct 13 | Distinguishing public and private interfaces; domain join and DNS questions | Identified the VPC IPs and configured the test endpoint to use the AD DNS address. Operator reported a successful join. |
| Oct 14 | Splunk startup as root blocked; initial administrator password rejected | Recorded the root-run warning and password setup issue. Later alerting establishes that a working SIEM was ultimately available, but the exact successful startup command and service account are not recovered. |
| Oct 14 | Forwarder input vs output confusion | Confirmed the Security log input stanza and the target Splunk server address in the output configuration. |
| Oct 15 | Shuffle one-click Slack OAuth installation rejected | Slack reported invalid permissions. Subsequent app authentication was configured; exact granted scopes and initial invalid scope not established. |
| Oct 15 | Slack message received without alert values | Message action returned HTTP 200 / ok=true. That demonstrated transport, not correct event data. Workflow activation was missing. |
| Oct 15 | Successful workflow | Activated Shuffle; operator then reported the populated Slack message with alert name, epoch, user and source IP. |
| Oct 15 | Timestamp not human-readable | Discussed converting epoch with SPL strftime and forwarding a readable_time field. Live validation of this change not recovered. |

## Diagnostic approach
Separately validate each integration boundary: Splunk query result → webhook payload → workflow activation/execution → field mapping → Slack API status → populated channel message. Do not assume an API success response proves the original payload was correct.

## Original troubleshooting screenshots

![Slack authentication setup](../assets/shuffle-slack-authentication.png)

OAuth setup before credentials were entered.

![OAuth installation failure](../assets/slack-oauth-error.png)

Browser title/address bar omitted to protect workspace identity.

![Empty Slack notification](../assets/slack-empty-notifications.png)

The workspace membership line was cropped out. This is an intermediate failure, not a successful final notification.
