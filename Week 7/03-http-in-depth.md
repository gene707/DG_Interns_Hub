# 3. HTTP in Depth

HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for communication between clients and web servers. HTTPS is HTTP protected by TLS.

## HTTP methods

| Method | Typical Purpose | Security Notes |
|---|---|---|
| `GET` | Retrieve a resource. | Should not normally change server state. |
| `POST` | Submit data or trigger an operation. | Validate input, authorization, and CSRF protections where relevant. |
| `PUT` | Create or replace a resource at a known URI. | Enforce authorization and validate the complete submitted object. |
| `PATCH` | Partially update a resource. | Prevent users from changing fields they are not allowed to control. |
| `DELETE` | Delete a resource. | Verify ownership and authorization before deletion. |
| `HEAD` | Retrieve headers without the response body. | Can reveal metadata about a resource. |
| `OPTIONS` | Describe supported communication options. | May reveal allowed methods and CORS-related behavior. |
| `TRACE` | Diagnostic method that echoes a request in some configurations. | Usually disabled in production unless specifically needed. |

## Status codes and security implications

| Status Code | Meaning | Security Implication |
|---|---|---|
| `200 OK` | Request succeeded. | Check that the returned data is authorized for the requester. |
| `201 Created` | A resource was created. | Confirm that only permitted users can create the resource. |
| `204 No Content` | Request succeeded with no response body. | A state-changing action may have occurred; verify authorization. |
| `301 Moved Permanently` | Resource has a permanent redirect. | Review redirect destinations and avoid unsafe redirect handling. |
| `302 Found` | Temporary redirect. | Check whether user-controlled redirect targets are accepted. |
| `400 Bad Request` | Request is malformed. | Verbose errors may expose implementation details. |
| `401 Unauthorized` | Authentication is missing or invalid. | Authentication controls should consistently reject invalid credentials. |
| `403 Forbidden` | Server refuses the request. | Useful evidence that authorization is being enforced, though behavior must be tested across endpoints. |
| `404 Not Found` | Resource was not found. | Some systems use this to conceal the existence of restricted resources. |
| `405 Method Not Allowed` | Method is not supported for the resource. | Review whether alternative methods bypass intended access controls. |
| `429 Too Many Requests` | Client exceeded a rate limit. | Indicates throttling; respect limits and avoid disrupting the service. |
| `500 Internal Server Error` | Unexpected server error. | Repeated errors may reveal fragile input handling or leak diagnostic information. |

## Important HTTP headers

| Header | Purpose | Security Consideration |
|---|---|---|
| `Host` | Identifies the target host. | Incorrect trust in this value can contribute to host-header issues. |
| `User-Agent` | Describes the client software. | It is client-controlled and should not be treated as proof of identity. |
| `Content-Type` | Describes the request or response body format. | Servers should validate that the body matches the expected format. |
| `Authorization` | Carries authentication credentials or tokens. | Protect it in transit and avoid logging secrets. |
| `Cookie` | Sends stored cookies to the server. | Session cookies must be protected and scoped appropriately. |
| `Set-Cookie` | Instructs the browser to store a cookie. | Set appropriate security attributes. |
| `Origin` | Identifies the origin making a request. | It is relevant to CORS and should not be treated as authentication. |
| `Access-Control-Allow-Origin` | Specifies origins allowed to read a response through CORS. | Avoid overly broad or unsafe origin policies when credentials are involved. |
| `Content-Security-Policy` | Restricts sources and behaviors permitted by the browser. | Helps reduce the impact of some injection attacks. |
| `Strict-Transport-Security` | Requests HTTPS-only access for future visits. | Helps prevent downgrade to insecure HTTP after the policy is learned. |
| `X-Content-Type-Options` | Can prevent MIME-type sniffing with `nosniff`. | Helps reduce risks from incorrect content-type interpretation. |

## Cookies

Cookies allow a website to store small pieces of data in the browser and send them with later requests. Session cookies commonly represent an authenticated session.

| Attribute | Meaning | Security Benefit |
|---|---|---|
| `HttpOnly` | Prevents ordinary JavaScript from reading the cookie. | Reduces direct cookie theft through many XSS scenarios. |
| `Secure` | Sends the cookie only over secure HTTPS connections. | Reduces exposure over plaintext HTTP. |
| `SameSite=Strict` | Restricts sending the cookie on cross-site requests. | Stronger cross-site request protection, but can affect user flows. |
| `SameSite=Lax` | Allows cookies in some top-level cross-site navigations. | A practical balance for many session cookies. |
| `SameSite=None` | Allows cross-site sending. | Must be paired with `Secure` in modern browsers and used only when needed. |

## CORS

**Cross-Origin Resource Sharing (CORS)** is a browser mechanism that controls whether JavaScript from one origin can read responses from another origin.

- An **origin** is the combination of scheme, host, and port.
- The server can return headers such as `Access-Control-Allow-Origin`.
- A browser may send a preflight `OPTIONS` request before certain cross-origin requests.
- CORS is not an authentication or authorization mechanism. A server must still enforce access control for every request.
- Avoid reflecting arbitrary origins, and be especially careful when allowing credentials.

## Common content types

| Content-Type | Typical Data |
|---|---|
| `application/json` | JSON API request or response. |
| `application/x-www-form-urlencoded` | Form fields encoded as key-value pairs. |
| `multipart/form-data` | Form submissions containing files and fields. |
| `text/plain` | Plain text. |
| `text/html` | HTML document. |
| `application/xml` | XML data. |
| `application/octet-stream` | Generic binary data. |

## Testing checklist

- Identify the method, path, headers, cookies, and body of important requests.
- Check whether the server validates input and enforces authorization.
- Review cookie attributes and session handling.
- Review CORS behavior using controlled, authorized test origins.
- Confirm that errors do not expose secrets, stack traces, or internal paths.
