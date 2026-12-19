# Endpoint agent and Sysmon notes

Setup notes for the monitored Windows endpoint. No secrets are included. The real agent key and `client.keys` are never committed (see `.gitignore`).

## Wazuh agent

- Installed the Wazuh agent and registered it to the manager.
- Confirmed the agent reached active status in the dashboard and events began indexing.

## Sysmon

- Deployed Sysmon with the SwiftOnSecurity configuration, a widely used community baseline.
- Sysmon supplies granular process creation, network connection, and image-load events that the default Windows event logs do not capture, which is why it is added rather than relying on native logging alone.
- Many baseline Sysmon events arrive at a low rule level and are retained as telemetry without raising an alert. They remain available for hunting and for reconstructing an event chain after the fact.

## File integrity monitoring (syscheck)

- Enabled `syscheck` on a dedicated watched directory.
- Verified that create, modify, and delete actions were each captured, with the acting process and the file hash recorded.
- FIM events on the watched path are the trigger point for the VirusTotal reputation lookup.
