# Wazuh SIEM Lab — Centralized Monitoring and Detection

A self-built lab that stands up a centralized SIEM, feeds it endpoint and firewall telemetry, and turns that telemetry into detections mapped to adversary techniques. The work covers the full path from raw event to triaged alert — agent onboarding, file integrity monitoring, threat-intelligence enrichment, and a short threat hunt that surfaces a real visibility gap.

## 1. Overview

The goal was to show how a small team gains central visibility over hosts it owns without buying a commercial platform. Wazuh provides the manager, indexer, and dashboard in one deployment. A Windows endpoint is onboarded with an agent and Sysmon for high-fidelity process and network telemetry. File integrity monitoring, VirusTotal enrichment, and firewall syslog round out the picture. Detections are then reasoned about against MITRE ATT&CK.

## 2. Architecture

![Lab topology](./architecture/topology.png)

The environment is a single isolated host-only segment behind an OPNsense firewall, with no bridge or route to the outside network. The firewall is the only path out, which keeps the lab self-contained and satisfies the isolation boundary the exercise required.

| Role | Function |
|---|---|
| Firewall / router | OPNsense. Gateway for the segment and the syslog source. |
| SIEM server | Ubuntu running Wazuh all-in-one (manager, indexer, dashboard). |
| Monitored endpoint | Windows 10 with the Wazuh agent and Sysmon. |
| Attacker / staging host | Kali. Serves a test file. Unmanaged by design, so it has no agent telemetry. |

## 3. Stack

- **Wazuh all-in-one** — manager, OpenSearch-based indexer, and dashboard on one host.
- **Wazuh agent** — installed on the Windows endpoint for log collection and FIM.
- **Sysmon** with the SwiftOnSecurity configuration — granular process creation, network connection, and image-load events that the default Windows logs do not provide.
- **File integrity monitoring (syscheck)** — watches selected directories for create, modify, and delete events.
- **VirusTotal integration** — enriches FIM events with reputation lookups on file hashes.
- **OPNsense syslog** — firewall events forwarded to the manager over the standard syslog port.

## 4. What I built

**Telemetry ingestion.** Onboarded the Windows endpoint and confirmed events flowing into the dashboard. Added Sysmon so the manager receives detailed process and network records rather than coarse native logs.

**File integrity monitoring.** Configured syscheck on a watched directory and generated create, modify, and delete events to confirm each is captured with the acting process and file hash.

**Threat-intelligence enrichment.** Wired the VirusTotal integration to FIM events. Staged a standard EICAR test file from the unmanaged host, retrieved it with the monitored endpoint, and confirmed the hash lookup returned a malicious verdict, producing an enriched alert.

**Firewall telemetry.** Forwarded OPNsense syslog to the manager and confirmed the firewall facility was being parsed and indexed alongside host events.

## 5. Detection highlights

**EICAR retrieval chain.** The file retrieval on the monitored endpoint produced a linked sequence — process creation, network connection, file write, and the VirusTotal verdict — that reconstructs the event as a short attack chain on one host.

**MITRE ATT&CK mapping.** Alerts were mapped to techniques, separating what Wazuh populated from its own rule fields (observed) from what analyst reasoning added (inferred). The mapping is in [detection/mitre-attack-mapping.md](./detection/mitre-attack-mapping.md).

**Visibility gap found.** The staging host carried no agent, so its own activity produced no host telemetry, and two hosts on the same segment never cross the firewall, so that east-west traffic is invisible to a firewall-only view. The lab names this gap rather than hiding it, and points to passive network monitoring (for example Zeek or Suricata) as the way to close it.

## 6. Skills demonstrated

- SIEM deployment and agent onboarding.
- Building a log pipeline from endpoint and network sources into one platform.
- Detection engineering — turning telemetry into alerts and reasoning about coverage.
- Threat-intelligence enrichment with reputation lookups.
- MITRE ATT&CK mapping, with an honest split between observed and inferred techniques.
- Threat hunting that identifies and documents a monitoring blind spot.

## 7. Sanitization

This project is rebuilt from an isolated lab. The repository deliberately excludes the SIEM admin password, the VirusTotal API key, raw and full log exports, packet captures, and virtual machine images. The configuration files here are sanitized excerpts, with any secret replaced by a placeholder such as `<YOUR_API_KEY>`.

## References

- Wazuh Documentation. Defining an alert level threshold. https://documentation.wazuh.com/current/user-manual/manager/alert-threshold.html
- Wazuh Documentation. Local configuration (ossec.conf), global options logall and logall_json. https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/global.html
- Zeek Project. About Zeek. https://docs.zeek.org/en/lts/about.html
- Open Information Security Foundation. Suricata. https://suricata.io/
- MITRE ATT&CK. https://attack.mitre.org/
