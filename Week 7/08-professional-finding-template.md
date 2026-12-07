# 8. Anatomy of a Professional Security Finding

A professional security finding should let a developer or reviewer understand what is wrong, reproduce it safely, assess its impact, and verify the fix.

## Required sections

| Section | What to Include |
|---|---|
| **Title** | Short, specific description of the weakness and affected function. |
| **Severity** | Critical, High, Medium, Low, or Informational, based on evidence and context. |
| **CVSS** | CVSS version, vector string, and calculated score when appropriate. State assumptions. |
| **Affected URL and parameter** | Exact in-scope endpoint, HTTP method, and relevant parameter or object. Redact secrets. |
| **Description** | Explain the weakness, its root cause, and the security boundary that failed. |
| **Proof of concept (PoC)** | Numbered, repeatable steps using authorized test accounts and synthetic data. |
| **Evidence** | Sanitized request/response excerpts, screenshots, timestamps, and relevant logs. |
| **Impact** | Explain realistic confidentiality, integrity, and availability consequences. |
| **Remediation** | Specific code, configuration, or process changes that address the root cause. |
| **References** | Relevant standards, vendor guidance, CWE, OWASP, or MITRE references. |

## Severity and CVSS

Severity should reflect the demonstrated risk, not simply the presence of a suspicious response.

- Use the current CVSS version required by the engagement or reporting standard.
- Include the vector string so reviewers can understand the score.
- Explain assumptions about attack vector, privileges, user interaction, and impact.
- If there is not enough evidence to calculate a defensible score, state that the score is pending validation rather than inventing one.

## Finding template

Copy the template below for each confirmed issue.

```markdown
# [Finding ID] - [Specific Vulnerability Title]

## 1. Summary
- **Finding ID:**
- **Title:**
- **Severity:**
- **CVSS Version:**
- **CVSS Score:**
- **CVSS Vector:**
- **Status:** Open / In Progress / Fixed / Accepted Risk

## 2. Affected Asset
- **Application/Host:**
- **Affected URL:**
- **HTTP Method:**
- **Affected Parameter or Object:**
- **Affected Role/Account:**
- **Environment:** Test / Staging / Production

## 3. Description
Describe the vulnerability, how it occurs, and which security control failed.

## 4. Proof of Concept
**Preconditions:**
- List the authorized test accounts, roles, and test data required.

**Steps to Reproduce:**
1. 
2. 
3. 

**Expected Result:**
Describe the secure behavior that should occur.

**Actual Result:**
Describe the observed behavior.

## 5. Evidence
- **Evidence ID(s):**
- **Timestamp and Time Zone:**
- **Request/Response:** Attach sanitized excerpts.
- **Screenshots/Logs:** Attach relevant evidence.
- **Redactions:** Identify any secrets or personal data removed.

## 6. Impact
Explain the realistic effect on confidentiality, integrity, and/or availability.
State the affected users, records, or business processes where known.

## 7. Remediation
Provide specific steps to correct the root cause.
Include server-side validation, authorization, configuration, or monitoring changes as applicable.

## 8. References
- [Relevant OWASP guidance]
- [Relevant CWE entry]
- [Relevant vendor or framework documentation]
- [Other applicable standard]

## 9. Retest
- **Retest Date:**
- **Retested By:**
- **Result:** Fixed / Partially Fixed / Not Fixed
- **Retest Evidence:**
- **Additional Notes:**
```

## Example of a clear title

Weak: `Access Control Issue`

Better: `Horizontal IDOR Allows One Standard User to Read Another Test User's Invoice`

The stronger title identifies the access-control weakness and the demonstrated impact without exaggerating the evidence.

## Evidence-handling checklist

- Use only authorized test accounts and synthetic records.
- Include enough request and response context to reproduce the issue.
- Remove passwords, session cookies, API keys, and personal data from screenshots and logs.
- Record the date, time zone, target environment, and tool version when relevant.
- Preserve original evidence securely according to the engagement's rules.
- Do not claim an impact that was not demonstrated or reasonably supported.
