# MITRE ATT&CK mapping

Techniques observed in the EICAR exercise and the surrounding telemetry. The table separates two things that are easy to blur. Observed techniques come from fields Wazuh populated on the alert itself. Inferred techniques were added through analyst reasoning about what the chain represents, rather than taken from a field the SIEM recorded.

Reference. https://attack.mitre.org/

| Technique | ID | Basis | Note |
|---|---|---|---|
| Exploitation for Client Execution | T1203 | Observed | Populated from the alert's technique fields. |
| Stored Data Manipulation | T1565.001 | Observed | Populated from the alert's technique fields. |
| File Deletion | T1070.004 | Observed | Seen through the FIM delete event. |
| Data Destruction | T1485 | Observed | Populated from the alert's technique fields. |
| Abuse Elevation Control Mechanism — Bypass UAC | T1548.002 | Observed | Populated from the alert's technique fields. |
| Ingress Tool Transfer | T1105 | Inferred | The retrieval of a file onto the endpoint fits this pattern, though the SIEM did not label it. |
| Lateral Tool Transfer | T1570 | Inferred | The same transfer could also represent movement between hosts, which the analyst notes rather than the tool. |

## Why inference is needed

A SIEM labels an event with the techniques its rules recognize. It does not reason about intent across a sequence. The transfer of a file onto a host is a case in point. The individual events were captured, but no single rule declared the chain to be tool ingestion or lateral movement. Naming that pattern is analyst work. Recording it as inferred keeps the mapping honest about what the platform asserted versus what a human concluded, and it marks a multi-step detection worth building as a tuning step for this environment.
