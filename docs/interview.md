# Interview preparation

## Resume bullets
- Deployed a three-VM Active Directory lab on Vultr, configuring AD DS, DNS, a domain-joined Windows endpoint, and a Linux-based Splunk SIEM.
- Configured Windows Security event forwarding using Splunk Universal Forwarder and wrote SPL searches to analyze successful authentication activity, logon types and source addresses.
- Integrated Splunk alerts with Shuffle SOAR and Slack, resolving OAuth and workflow activation issues and verifying populated alert notifications.
- Implemented an email-based analyst approval stage for human-in-the-loop incident response; automatic account disablement was not verified.

## 60-second project walkthrough
I built an Active Directory monitoring lab on three Vultr VMs. The domain controller and test machine communicated privately through a VPC, and I configured the test machine to use the AD DNS service. I collected Windows Security events using Splunk Universal Forwarder, indexed them in Splunk, and wrote a search for successful authentication activity. I connected the Splunk alert to a Shuffle webhook and posted the relevant result fields to Slack. During troubleshooting, I isolated an OAuth permissions problem and then discovered that the workflow had not been started, so the messages were missing values. After activating it, I verified that the alert name, timestamp, user and source IP appeared in Slack. I also added email approval to the workflow so that an analyst could make a response decision. Looking back, I learned that Logon Type 7 means an unlock and that Type 10 is the better starting point for new RDP monitoring. I would validate the improved detection and approval outcomes before claiming automated containment.

## Questions
- Why use the domain controller for DNS? AD domain discovery relies on its internal DNS records; a public resolver normally cannot resolve those lab records.
- What is inputs.conf versus outputs.conf? The former selects data sources and index; the latter controls forwarding destination.
- Why is a 4624 alert not inherently an incident? It establishes a successful logon, and investigation must establish whether the activity was unexpected or unauthorized.
- Why did an HTTP 200 still produce empty fields? Message transport was successful but the workflow lacked the proper trigger context. Validate both execution status and message contents.
- Why require approval before disabling accounts? Identity changes can disrupt legitimate users and business services; approval and target verification reduce that risk.
