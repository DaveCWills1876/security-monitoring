# security-monitoring

Hands-on labs in SIEM deployment, log pipelines, and detection engineering. The focus is host and log based monitoring — standing up a SIEM, feeding it endpoint telemetry, and turning that telemetry into detections mapped to adversary techniques.

## Projects

| Project | Summary |
|---|---|
| [wazuh-siem-lab](./wazuh-siem-lab) | Centralized monitoring with Wazuh (all-in-one). Windows endpoint telemetry via Sysmon, file integrity monitoring, VirusTotal enrichment, and firewall syslog ingestion, with detections mapped to MITRE ATT&CK. |
| [endpoint-hardening-detection](./endpoint-hardening-detection) | Detection engineering — CIS Docker Benchmark hardening, an SBOM-to-KEV vulnerability pipeline (Syft, Grype), and authored Sigma rules with a detection-capability assessment against available log sources. |

## Notes on sanitization

These projects are rebuilt from isolated lab environments. By design the repository excludes credentials, API keys, raw or full log exports, packet captures, and virtual machine images. Configuration is shown as sanitized excerpts with secrets replaced by placeholders. See each project's README for details.

## Related repositories

Part of a type-organized portfolio. Companion repositories cover threat intelligence, network security, identity and zero trust, and secure architecture, tied together by the profile README.
