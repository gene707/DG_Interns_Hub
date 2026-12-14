# 2. Nmap NSE and Service/Version Enumeration

## Purpose

Nmap helps identify reachable hosts, open ports, and the services listening on those ports. Service/version detection adds context that can be used to investigate possible vulnerabilities.

The Nmap Scripting Engine (NSE) runs scripts for tasks such as service discovery, safe checks, and vulnerability-oriented checks. Script output should be treated as evidence to investigate, not as a final vulnerability verdict.

## A safe lab workflow

For an authorized lab target:

```bash
nmap -sV -sC -oN service-enum.txt <LAB_TARGET>
```

- `-sV` attempts to identify service versions.
- `-sC` runs the default NSE script set.
- `-oN` saves readable output for later review.

For a more focused investigation, identify the service and consult the relevant NSE script documentation before selecting scripts. Avoid running intrusive scripts against production systems without explicit approval.

## Turning scan output into suspected vulnerabilities

1. **Record the observation:** note the host, port, protocol, service name, and version.
2. **Confirm the fingerprint:** banners can be hidden, changed, or misleading. Corroborate with another safe check where possible.
3. **Research the exact version:** consult vendor advisories, CVE records, and trusted vulnerability databases.
4. **Check applicability:** compare the installed package revision, operating system, configuration, and enabled features with the advisory's affected conditions.
5. **Use NSE output as supporting evidence:** a script may identify a known condition, but it can also produce false positives or incomplete results.
6. **Validate safely:** use a non-destructive check or controlled lab reproduction where authorized.
7. **Document uncertainty:** label the item as confirmed, suspected, or not applicable.

## Example: FTP on Metasploitable 2

A common Metasploitable 2 lab example exposes an FTP service identified by Nmap as `vsftpd 2.3.4` on TCP port 21.

| Observation | What it suggests | What to do next |
|---|---|---|
| TCP/21 is open | An FTP service is reachable | Confirm whether FTP is required and intended to be exposed |
| Service fingerprint says `vsftpd 2.3.4` | The version may correspond to a historically vulnerable build | Verify the exact build and package provenance |
| A vulnerability reference associates that build with CVE-2011-2523 | There may be a known backdoor issue in the specific compromised distribution | Check whether the target is the intentionally vulnerable lab image and record the evidence |
| The target is a training VM | Controlled validation may be appropriate | Keep any validation inside the isolated lab and follow the lab rules |

The version string alone does **not** prove that the vulnerability is present. The known issue is associated with a compromised vsftpd 2.3.4 distribution, so package origin and exact build matter.

## Example finding note

- **Asset:** Metasploitable 2 lab VM
- **Service:** FTP, TCP/21
- **Observed version:** vsftpd 2.3.4
- **Status:** Suspected until the exact build and applicability are confirmed
- **Evidence:** Nmap service/version output and relevant advisory reference
- **Recommendation:** Remove FTP if unnecessary; otherwise upgrade to a trusted supported package, disable anonymous access unless required, and restrict network access.

## Key takeaway

A scan result becomes a defensible vulnerability finding only after the tester connects the observed service to an applicable weakness and validates the result with appropriate evidence.
