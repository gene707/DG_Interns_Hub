# 7. Purple Teaming and Detection Coverage

## What is purple teaming?

Purple teaming is a collaborative process in which red-team testers and blue-team defenders work together to improve security detection and response.

- **Red team:** Simulates approved attacker behavior and records the techniques used.
- **Blue team:** Monitors systems, investigates alerts, and builds or improves detections.
- **Purple team:** Connects the two sides so that each test produces a measurable defensive improvement.

Purple teaming is not simply a red team handing over a report. It includes retesting to confirm that the defensive change works.

## From red-team finding to blue-team detection

1. The red team documents an observed behavior, affected asset, and evidence.
2. The team maps the behavior to a relevant MITRE ATT&CK technique where appropriate.
3. Blue-team analysts identify which logs and telemetry could reveal the behavior.
4. A detection rule or analytic is created or improved.
5. The team replays the approved test behavior in a controlled environment.
6. Analysts check whether the event was collected, detected, triaged, and escalated correctly.
7. Gaps are documented and the detection is refined.

## Example

| Red-team observation | Useful telemetry | Possible blue-team detection |
|---|---|---|
| Repeated failed logins | Authentication logs, identity-provider events | Alert on unusual failure volume or distributed password spraying patterns |
| Access to an exposed backup file | Web server access logs, file integrity monitoring | Alert on requests for backup or database-export file patterns |
| SQL injection attempts against a login form | Web application firewall and application logs | Detect suspicious input patterns and unusual database errors |
| Unexpected privileged command execution | Process creation and audit logs | Alert on unusual privilege changes or unexpected administrative process chains |

A detection should be based on behavior and context, not only a single suspicious string. Rules should be tested against both malicious simulations and normal activity to reduce false positives.

## What is a detection coverage matrix?

A detection coverage matrix maps attack techniques or test cases against the defensive controls and telemetry intended to detect them.

It helps answer:

- Which techniques have a detection?
- Which data sources feed that detection?
- Has the detection been tested?
- Does it generate an alert with useful context?
- Who owns the rule and what still needs improvement?

### Example matrix

| Technique / behavior | Data source | Detection exists? | Tested? | Gap / next action |
|---|---|---:|---:|---|
| Repeated authentication failures | Identity and authentication logs | Yes | Yes | Tune thresholds for normal user behavior |
| SQL injection indicators | WAF and application logs | Partial | Partial | Add application-level context and retest |
| Sensitive backup access | Web server logs | No | No | Create alert for exposed backup-file requests |
| Privileged process activity | Endpoint process and audit logs | Partial | No | Confirm telemetry collection and test rule |

## Measuring improvement

Useful measures include:

- Technique coverage: percentage of in-scope techniques with a working detection.
- Telemetry coverage: whether the required logs are collected and retained.
- Alert quality: whether alerts contain enough context for investigation.
- Detection time: how quickly the behavior is identified.
- Response readiness: whether the team follows a documented triage process.

## Conclusion

Purple teaming turns offensive testing into defensive improvement. A coverage matrix makes detection gaps visible and gives the team a practical plan for closing them.
