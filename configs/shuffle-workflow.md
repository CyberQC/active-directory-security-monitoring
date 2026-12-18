# Shuffle SOAR workflow

## Recovered Slack message template

Action: `chat_postmessage` (Slack `chat.postMessage`).

```text
Alert: $exec.search_name
Time: $exec.result._time
User: $exec.result.user
SourceIP: $exec.result.Source_Network_Address
```

These references are transcribed from the historical screenshot and conversation. The raw incoming JSON and full exported workflow are unavailable. Do not assume the same nesting in a different webhook payload.

The pre-activation messages had empty fields. Activation of the workflow was followed by a populated notification. A readability enhancement using `readable_time` was discussed but not independently validated.

## Authentication
The default one-click OAuth installation returned an invalid-permissions error. The lab operator subsequently confirmed setting up a connection and authentication. The exact final scopes and credentials are not available; no secrets are included. For a new authorized deployment, use the minimum required message-posting scope, restrict channel access, and keep secrets outside source control.

## Email approval
On 2026-10-15 at 20:19 UTC, the lab operator explicitly confirmed completing Email Approval. The exact email content, execution trace and approval handling were not recovered. A future validated response should verify the approval identity, target account, decision and outcome, and record the decision before any approved account change. No automatic disablement or confirmation message is claimed.
