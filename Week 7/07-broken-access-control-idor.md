# 7. Broken Access Control and IDOR

**Broken access control** occurs when an application does not correctly enforce what an authenticated or unauthenticated user is allowed to do.

**Insecure Direct Object Reference (IDOR)** is a common form of broken access control. It occurs when an application exposes a reference to an object, such as an invoice or profile ID, and fails to verify that the requester is authorized to access that object.

## Example concept

A user views:

```http
GET /api/invoices/1001 HTTP/1.1
Host: example.test
Cookie: session=TEST_SESSION
```

If changing the object reference to another value returns another user's invoice without proper authorization, the application may have an IDOR vulnerability.

The numeric ID itself is not the vulnerability. The missing server-side authorization check is the vulnerability.

## How to test safely

Use two test accounts and test records created for the engagement. Do not access real users' data.

### 1. Change object IDs

- Create or identify two test accounts, Account A and Account B.
- Create a test object owned by each account.
- Capture Account A's request for its own object.
- While authenticated as Account A, change the object identifier to the known test object owned by Account B.
- Check whether the server denies access and whether any protected data is returned.
- Repeat for read, update, and delete operations only when explicitly authorized.

### 2. Compare roles

- Use test accounts with different roles, such as standard user and administrator.
- Capture a request made by the higher-privilege test account.
- Replay the request as the lower-privilege account.
- Check whether the server correctly rejects functions the lower-privilege account is not allowed to use.
- Do not assume that hiding a button in the user interface enforces authorization.

### 3. Test HTTP methods

For an authorized test object, check whether access control is enforced consistently across relevant methods:

| Method | Safe Test Question |
|---|---|
| `GET` | Can the user read an object they do not own? |
| `POST` | Can the user create or trigger an operation outside their permissions? |
| `PUT` | Can the user replace an object they do not own? |
| `PATCH` | Can the user modify restricted fields or another user's object? |
| `DELETE` | Can the user delete an object they do not own? |

A server must enforce authorization for every method and endpoint, not only the normal user-interface path.

## Expected secure behavior

- The server identifies the authenticated principal from a trusted session or token.
- The server checks that the principal is authorized for the specific object and action.
- Unauthorized requests are denied without disclosing protected data.
- Authorization is enforced server-side on every relevant endpoint.
- Tests and logs use synthetic records or explicitly approved test accounts.

## Mapping to MITRE ATT&CK T1078: Valid Accounts

MITRE ATT&CK technique **T1078, Valid Accounts**, describes adversaries using legitimate account credentials to gain access or maintain access. It is relevant when an attacker obtains or abuses a valid account and then attempts to access resources beyond the account's intended permissions.

An IDOR is not itself the same thing as T1078. The concepts can overlap in an incident: a valid account may be used to make requests that exploit broken object-level authorization.

### Detection opportunities

| Detection Opportunity | What to Monitor |
|---|---|
| Unusual object access | A user repeatedly requests object IDs that do not belong to them. |
| Sequential enumeration patterns | One account accesses many neighboring or unrelated object identifiers. |
| Authorization failures | Spikes in `403` or application-specific access-denied events. |
| Cross-account access | Requests where the authenticated user and object owner do not match. |
| Unusual account behavior | New device, location, time, or access pattern compared with the account's baseline. |
| Privileged actions | Sensitive changes or administrative actions by accounts that rarely perform them. |
| Session anomalies | Unexpected session reuse, token changes, or concurrent activity that may indicate account compromise. |

### Useful defensive logging fields

- Timestamp and request ID.
- Authenticated user or service identity.
- Object type and object identifier.
- Object owner or tenant identifier.
- Requested action and HTTP method.
- Authorization decision and reason.
- Source IP, user agent, and session identifier (handled according to privacy and retention policies).

## Mitigations

- Enforce object-level authorization on the server for every request.
- Apply deny-by-default access control.
- Scope database queries to the current user or tenant where appropriate.
- Avoid relying on unguessable IDs as a substitute for authorization.
- Log and alert on repeated authorization failures and unusual object access.
- Add automated tests for horizontal and vertical access-control boundaries.
