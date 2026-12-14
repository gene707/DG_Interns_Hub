# 9. MITRE ATT&CK Mapping: Capstone Attack Steps and Detection Gaps

## Purpose

MITRE ATT&CK is a knowledge base that describes adversary tactics and techniques observed in real-world activity. Mapping an assessment to ATT&CK gives defenders a consistent vocabulary for discussing behavior and planning detections.

The mapping below uses the **Mediroza General Hospital black-box web application capstone** as the example. It reflects the documented assessment chain: public-facing reconnaissance, patient-portal SQL injection, authentication bypass, access to patient reports, PDF password assessment and metadata review, and discovery of an exposed database backup. Only map a step when the evidence supports it.

ATT&CK describes adversary behavior. It does not certify that a particular technique was successfully used, and not every test action has a perfect one-to-one mapping.

## Capstone attack-chain mapping

| Capstone step / observation | ATT&CK tactic | Candidate technique | Why this mapping fits | Detection opportunity |
|---|---|---|---|---|
| Public-facing information gathering and discovery of web paths | Reconnaissance | T1595.002 - Active Scanning: Vulnerability Scanning, where active scanning was performed | Active probing of the external application can fit this technique; passive research should be mapped separately or left unmapped if the evidence is insufficient | Web access logs, WAF events, unusual request patterns, and external attack-surface monitoring |
| Testing the patient portal login input and identifying SQL injection | Initial Access / Discovery, depending on the exact behavior | T1190 - Exploit Public-Facing Application | This technique applies when an attacker exploits a vulnerability in an internet-facing application to gain access | WAF and application logs for suspicious input, database errors, anomalous query behavior, and repeated crafted requests |
| SQL injection used to bypass the patient portal login | Initial Access | T1190 - Exploit Public-Facing Application | The documented weakness affected a public-facing application and enabled unauthorized access | Correlate login events with application exceptions, unusual database queries, and access from unexpected sources |
| Access to confidential patient report PDFs after bypass | Collection | T1213 - Data from Information Repositories, if the reports were accessed from an application-backed repository | The technique may fit access to information stored in a repository; confirm the application's storage and retrieval architecture before finalizing the mapping | Log access to sensitive report records and files; alert on unusual volume, user context, or access patterns |
| Assessment of weak PDF passwords after obtaining protected documents | Credential Access | T1110 - Brute Force, only if password guessing was actually performed | This is a conditional mapping. Password-hash extraction or offline guessing should only be mapped when that activity is documented; merely opening a password-protected PDF is not enough | Monitor access to protected document stores and investigate exposure of password-protected files; use endpoint telemetry where offline cracking is in scope |
| Review of PDF metadata for sensitive information | Collection | No direct ATT&CK technique is necessary unless the collection behavior clearly matches a technique | Metadata inspection is an analysis step; avoid forcing an ATT&CK label where the behavior does not fit | Use document sanitization and data-loss controls; monitor bulk document access and publication workflows |
| Discovery and retrieval of an exposed database backup through a publicly listed directory | Collection | T1005 - Data from Local System may be relevant only if data was collected from a local system; otherwise map according to the actual storage/retrieval path | The exact technique depends on where the backup was stored and how it was accessed. Do not assign a technique solely because a backup file was downloaded | Alert on requests for backup/export extensions and unexpected access to sensitive directories; remove backups from the web root |
| Access to employee and shareholder information contained in the backup | Collection | T1213 may apply if retrieved from an information repository; otherwise document as data collection without over-specific mapping | The data was obtained from an exposed database backup; the storage context determines the best technique | Monitor bulk data access, sensitive-file downloads, and unusual database export activity |

## Important mapping cautions

- **T1190** is the strongest direct mapping for the demonstrated public-facing SQL injection and authentication-bypass path.
- Do not map every reconnaissance action to ATT&CK. For example, passive review of public information may not have enough detail for a specific technique.
- **T1110** should be used only if password guessing or brute-force behavior was actually performed and evidenced.
- **T1213** is appropriate when the accessed data comes from an information repository. Confirm the architecture before using it.
- The exposed-backup step needs a storage-aware mapping. If the exact ATT&CK technique is unclear, describe the behavior in plain language rather than forcing a weak mapping.
- ATT&CK technique IDs and descriptions can change. Verify the current ATT&CK knowledge base before publishing a formal mapping.

## How a detection rule closes the gap

A detection rule should connect the observed behavior to reliable telemetry and a response action. For the Mediroza example:

| Red-team evidence | Defensive gap | Proposed detection / control | How it closes the gap |
|---|---|---|---|
| Crafted requests reached the login endpoint | Suspicious input was not adequately identified | WAF rule plus application-side parameterized-query controls and alerting on SQL errors | Blocks or detects injection attempts and reduces the chance of successful exploitation |
| Login succeeded without valid credentials | Authentication telemetry did not reveal the abnormal path | Correlate login success with preceding application errors, unusual request patterns, and identity context | Helps identify authentication bypass rather than treating the login event as normal |
| Sensitive patient reports were accessed | File-level access was not sufficiently monitored | Log report access by account, record, source, and volume; alert on abnormal patterns | Makes unauthorized or unusual access visible to responders |
| Weak document passwords were identified | Document protection depended on guessable passwords | Replace weak passwords with managed access controls and strong encryption practices; monitor bulk retrieval | Reduces exposure and makes access auditable |
| Public directory exposed a database backup | Backup files were reachable through the web server | Store backups outside the web root, deny public access, and alert on backup-file requests | Removes the exposed path and detects attempted access |
| Sensitive staff and shareholder data was present in the backup | Sensitive data was not adequately minimized or protected | Encrypt backups, restrict access, apply retention controls, and monitor downloads | Limits the impact of future backup exposure |

## Example detection logic (conceptual)

A useful alert for the backup exposure scenario could combine:

- An HTTP request for a file with a backup or database-export extension.
- A request to a directory that should not be publicly accessible.
- A successful response, especially one returning a large file.
- An unusual source, time, user agent, or request volume.

The alert should include the requested path, response status, source address, timestamp, and relevant web-server context. The team should test the rule with an approved simulation and normal traffic to tune false positives.

For the SQL injection scenario, detection should not rely only on matching a few characters. Combine WAF signals, application errors, database telemetry, and authentication outcomes. Parameterized queries are the primary preventive control; detection is a supporting layer.

## Closing the loop

1. Map each evidenced behavior to the most accurate ATT&CK technique.
2. Identify the telemetry needed to observe that behavior.
3. Confirm that logs are collected, timestamped, retained, and searchable.
4. Create or improve the detection rule.
5. Replay the authorized test behavior.
6. Confirm that an alert is generated with enough context for investigation.
7. Record the result in a detection coverage matrix and track remaining gaps.

## Conclusion

ATT&CK mapping translates capstone activity into a shared defensive language. The real value comes from pairing each evidenced behavior with a tested detection or preventive control. A technique without telemetry is a visibility gap; a rule that has not been tested is only an assumption.
