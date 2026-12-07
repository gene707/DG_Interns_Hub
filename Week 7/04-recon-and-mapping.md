# 4. Reconnaissance and Application Mapping

Reconnaissance is the process of collecting information about an application and organizing it into a useful map before deeper testing. Perform it only against systems for which you have explicit authorization.

## Passive vs. active reconnaissance

| Type | Description | Examples | Typical Risk |
|---|---|---|---|
| **Passive** | Collects information without directly probing the target application. | Public documentation, search-engine results, certificate-transparency records, public code repositories. | Usually lower, but public data may still be sensitive. |
| **Active** | Sends requests or probes directly to the target. | Browsing pages, checking headers, crawling, directory discovery, endpoint testing. | Can create logs, trigger defenses, or affect service availability. |

## Useful files and sources

### `robots.txt`

- Commonly located at `/robots.txt`.
- Gives crawlers instructions about paths they should or should not visit.
- May reveal interesting path names.
- It is **not** an access-control mechanism. Disallowed paths are not necessarily private or protected.

### `sitemap.xml`

- Often located at `/sitemap.xml`.
- Lists URLs that a site owner wants search engines to discover.
- Can reveal pages that are not prominent in normal navigation.
- Treat every discovered URL as a lead, not proof that the endpoint is vulnerable.

### JavaScript files

JavaScript can reveal how the front end communicates with the back end.

Look for:

- API route names and URL patterns.
- Parameter names and expected data formats.
- Feature flags and references to application functionality.
- Client-side validation rules.
- References to source maps or other public assets.

Do not assume that a value hidden in client-side code is secret. Real secrets must not be embedded in browser-delivered code.

## Parameters and hidden fields

A parameter is a value supplied to an application, often in a URL, request body, or header.

Examples:

```http
GET /profile?user_id=123 HTTP/1.1
Host: example.test
```

```http
POST /account/update HTTP/1.1
Host: example.test
Content-Type: application/x-www-form-urlencoded

display_name=Alex&timezone=UTC
```

During mapping, record:

- Parameter name and location (query, body, cookie, or header).
- Data type and observed format.
- Whether the value appears user-controlled.
- Whether changing it affects the response.
- Whether the server appears to validate it.

**Hidden form fields** are not security controls. A user can inspect and modify them. The server must independently validate values such as account roles, prices, ownership IDs, and workflow states.

## Build an application map

| Item | What to Record |
|---|---|
| Host and application | In-scope domain, environment, and application name. |
| Pages | Page path, purpose, and access requirement. |
| Endpoints | HTTP method, path, and expected response. |
| Parameters | Name, location, sample format, and behavior. |
| Authentication | Login, logout, password reset, and session behavior. |
| Roles | User types and the functions each role is permitted to perform. |
| JavaScript/API clues | Referenced routes and data formats. |
| Observations | Redirects, errors, unusual responses, and follow-up questions. |

## Safe workflow

1. Confirm the written scope and testing window.
2. Collect passive information.
3. Browse the application using a normal test account.
4. Review `robots.txt`, `sitemap.xml`, and JavaScript assets.
5. Record pages, endpoints, parameters, and roles.
6. Validate findings with low-impact requests.
7. Keep notes and evidence reproducible.
