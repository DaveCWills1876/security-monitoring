# Endpoint Hardening, SBOM Analysis & Detection Engineering

A detection-engineering project across three angles — a CIS Docker Benchmark assessment of a container host, an SBOM-to-KEV vulnerability pipeline, and authored Sigma rules for two threat scenarios — closing with an honest assessment of whether those rules would actually fire given the available log sources.

## Overview

Good detection is not just writing a rule — it is knowing whether the telemetry to trigger it exists. This project hardens and inventories, then writes detections, then checks each detection against the log sources a real environment would have, and finds the gap between a rule that looks correct and a rule that would alert.

## What I did

**Container host hardening.** Built Docker Bench for Security from source and ran it against a Docker host under the CIS Docker Benchmark. A key finding — user-namespace support not enabled, so container root maps to host root (an escape-to-host risk, ATT&CK T1611).

**SBOM-to-KEV pipeline.** Generated a CycloneDX SBOM for an Ubuntu 22.04 image with Syft, scanned it with Grype, and cross-referenced the findings against the CISA KEV catalogue. No KEV matches among 80 unique CVEs — which demonstrates the pipeline can quickly rule known-exploited risk in or out. The write-up also shows where the pipeline cannot reach — a vendor-managed Windows SCADA application has no image to pull and cannot be scanned live without risking availability.

**Sigma detection rules.** Analysed and extended a Sigma rule for the Industroyer2 scheduled task (Windows Event 4698, ATT&CK T1053.005), broadening it to task changes (4702) with an allowlist scoped to SCADA and EMS hosts, and authored a second rule for MFA push fatigue against identity sign-in logs. Rules are in [detection/](./detection) — see [industroyer2_scheduled_task.yml](./detection/industroyer2_scheduled_task.yml).

**Detection capability assessment.** Checked whether each rule would alert in a realistic environment — and both would not, for concrete reasons. The EMS Windows Security log is not ingested (EDR telemetry is not the Security log, and the required audit policy is off), and the identity provider's sign-in logs with the field the MFA rule reads are not collected.

## Highlights

- **A rule is only as good as its telemetry.** The most useful finding is the detection-capability gap — both well-formed rules would stay silent because the log sources they depend on are not ingested. Naming that prerequisite is the real deliverable.
- **An SBOM pipeline gives fast, repeatable vulnerability triage** — and its boundary (vendor-managed production systems) is stated rather than hidden.
- **Detections mapped to ATT&CK and CSF 2.0** — each finding ties to the technique it detects or prevents and the CSF function it supports (Protect, Identify, Detect).
- **Extended, not just copied.** The Industroyer2 rule was broadened field by field with a host allowlist, showing rule tuning rather than reuse.

## Skills demonstrated

- CIS Docker Benchmark assessment and container hardening.
- SBOM generation and vulnerability scanning (Syft, Grype, CycloneDX) with KEV cross-referencing.
- Sigma rule analysis, extension, and authoring.
- Detection-capability assessment against available log sources.
- Mapping detections to MITRE ATT&CK and NIST CSF 2.0.

## Sanitization

Rebuilt from coursework against a fictional scenario. The scanned target was a disposable container image. Detection rules reference public event IDs and techniques. No real organization, credentials, or logs are included.

## References

- CIS Docker Benchmark. https://www.cisecurity.org/benchmark/docker
- Anchore. Syft (SBOM) and Grype (scanner). https://github.com/anchore
- CISA. Known Exploited Vulnerabilities (KEV) Catalog. https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- SigmaHQ. Sigma detection format. https://github.com/SigmaHQ/sigma
- MITRE ATT&CK. https://attack.mitre.org/
