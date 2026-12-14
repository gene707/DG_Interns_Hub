# 8. Reporting for Executive and Technical Audiences

## Why use two reporting layers?

Executives and technical teams need different levels of detail. The executive view supports decisions about business risk and resources. The technical view helps engineers reproduce, fix, and verify the issue.

## Executive vs technical report

| Element | Executive audience | Technical audience |
|---|---|---|
| Main question | What is the business risk and what decision is needed? | What is vulnerable, how was it validated, and how should it be fixed? |
| Language | Clear, non-specialist language | Precise technical terminology |
| Content | Overall posture, major risks, business impact, priorities | Affected assets, steps to reproduce, evidence, root cause, remediation |
| Metrics | Risk distribution, affected business processes, remediation progress | CVE/CWE where relevant, versions, request/response evidence, logs |
| Detail level | Short and decision-focused | Detailed and reproducible |
| Audience action | Approve resources, accept or reduce risk | Implement fixes, test changes, monitor |

## What a useful finding contains

- **Title:** Short description of the weakness.
- **Severity:** A justified rating based on likelihood and impact.
- **Affected asset:** Host, application, endpoint, or component.
- **Description:** What the weakness is and why it matters.
- **Evidence:** Relevant screenshots, logs, requests, responses, or scan output.
- **Impact:** What an attacker could realistically access or change.
- **Recommendation:** Specific remediation steps.
- **References:** Relevant standards, advisories, CWE, or ATT&CK mapping.
- **Retest status:** Whether the issue was fixed and verified.

## Prioritizing remediation with a risk matrix

Risk should reflect both **likelihood** and **impact**. A simple matrix can help teams prioritize, but the rating should also consider asset criticality, exposure, existing controls, and business context.

| Likelihood \ Impact | Low | Medium | High | Critical |
|---|---|---|---|---|
| High | Medium | High | Critical | Critical |
| Medium | Low | Medium | High | Critical |
| Low | Low | Low | Medium | High |
| Very low | Low | Low | Low | Medium |

### Suggested response priority

| Risk rating | Suggested response |
|---|---|
| Critical | Immediate containment or mitigation; assign an owner and urgent remediation |
| High | Prioritize for the next remediation cycle; apply compensating controls if a full fix takes time |
| Medium | Schedule remediation and track it to completion |
| Low | Address through normal maintenance or accept with documented justification |

## Example

An unauthenticated SQL injection issue in a patient portal that can expose confidential records should receive a very high priority because:

- The application is externally reachable.
- Exploitation may not require a valid account.
- The affected information is sensitive.
- The potential business, privacy, and regulatory consequences are substantial.

A low-impact informational banner disclosure would normally rank lower, unless it contributes to a larger attack path.

## Good reporting practices

- Separate confirmed findings from suspected issues.
- Avoid overstating impact beyond the evidence.
- Redact personal, patient, employee, and credential data.
- Give each remediation action an owner and target date.
- Explain residual risk when a complete fix is not immediately possible.
- Retest fixes and update the report rather than assuming that a change worked.

## Conclusion

An executive report explains why action matters. A technical report explains exactly what action to take. Both should tell the same evidence-based story.
