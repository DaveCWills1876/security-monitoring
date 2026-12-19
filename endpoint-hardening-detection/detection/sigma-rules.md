# Sigma detection rules (notes)

Two detections authored and assessed in this lab. Described here at a design level; the point of the exercise is as much the detection-capability assessment as the rule logic.

## Rule 1 — Industroyer2 scheduled task

- **Technique.** T1053.005 Scheduled Task (Execution and Persistence).
- **Primary source.** Windows Security Event 4698 (scheduled task created).
- **Extension.** Broadened to Event 4702 (scheduled task updated) so task modification is also caught, with an allowlist scoped to SCADA and EMS hosts to cut noise on systems where new tasks are expected.
- **CSF 2.0.** DETECT (DE.CM-09).

**Would it alert in a realistic environment?** No. The EMS Windows Security log is not ingested. EDR telemetry is not the Windows Security log, and Events 4698/4702 require the "Audit Other Object Access Events" policy enabled on that host.

## Rule 2 — MFA push fatigue

- **Scenario.** Repeated MFA push requests followed by an approval (push-fatigue / MFA-bombing).
- **Primary source.** Identity-provider sign-in logs, reading the result field that distinguishes denied from satisfied MFA.
- **Design note.** The "many denials then a success" pattern is best expressed as a Sigma correlation (aggregation) rule rather than a single-event match.
- **CSF 2.0.** DETECT.

**Would it alert in a realistic environment?** No. The identity provider's full sign-in logs (including non-interactive records and the result field the rule reads) are not ingested; the partial audit logs collected do not carry them.

## Takeaway

Both rules are well-formed, and both would stay silent — because the telemetry they depend on is not collected. The actionable output is the list of missing prerequisites (ingest the EMS Security log, enable the audit policy, ingest full identity sign-in logs), not the rule text alone.

## Note

Keep any exported rule files and real log samples out of version control. These notes describe the detections without exposing environment-specific data.
