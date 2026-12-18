# Infrastructure and forwarder configuration

## Recovered topology
Three Vultr VMs shared a VPC: ADDC01 (10.6.96.4), a Windows test machine (10.6.96.3), and a Linux Splunk server (10.6.96.5). These private lab addresses are preserved for topology context, not reachable public addresses. The test machine pointed DNS to the domain controller and joined MYDFIR.local. The original conversation records the join and IP design, not the full AD export. Domain joins depend on reaching the internal AD DNS service and the domain controller, rather than just knowing a domain name.

## Universal Forwarder
- The exact three-line [inputs.conf](inputs.conf) was provided on 2026-10-14 at 17:59 UTC. The stanza identifies the Security log and destination index.
- The lab operator confirmed the configured output pointed to the Splunk server. The actual group name, port and full configuration file were not pasted.
- [outputs.conf.example](outputs.conf.example) is a newly written illustrative fragment, not recovered evidence. Port 9997 is the conventional forwarding example from the historical discussion, not a confirmed effective port.

Place local overrides in the appropriate Universal Forwarder configuration location; do not replace the vendor defaults. Ensure the index exists, receiver is enabled, and private network/firewall connectivity and authentication are configured.

## Suggested validation (not rerun during recovery)
- Review effective settings with `splunk btool inputs list --debug` and `splunk btool outputs list --debug`.
- Check active forwarder destinations with `splunk list forward-server`.
- Confirm records in the expected index and compare event fields with the Windows Security log.
- Confirm the logging host is the destination of the activity for Type 10 RDP monitoring. Domain controller telemetry alone will not establish every endpoint's interactive session.
- Use authenticated, encrypted forwarding and tightly restricted management interfaces.

The original AD export, users/OUs/GPO exports, exact Sysmon policy and endpoint forwarder settings were not recovered.
