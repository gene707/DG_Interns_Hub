# HTTP Security Cheatsheet

## HTTP Header or Status Code - Security Meaning - What to Test

This cheatsheet summarizes important HTTP headers and status codes used during web application security testing and Vulnerability Assessment and Penetration Testing (VAPT).

## 1. HTTP Security Headers

| HTTP Header or Status Code | Security Meaning | What to Test |
|---|---|---|
| `Strict-Transport-Security` | Forces browsers to use HTTPS for future connections. | Check whether HSTS is enabled, has an appropriate `max-age`, and includes required subdomains. |
| `Content-Security-Policy` | Restricts which resources a browser can load or execute. Helps mitigate XSS. | Check for unsafe directives such as `unsafe-inline`, `unsafe-eval`, and overly broad sources. |
| `X-Content-Type-Options` | Prevents MIME-type sniffing when set to `nosniff`. | Check whether the header is present and correctly configured. |
| `X-Frame-Options` | Controls whether a page can be embedded in frames. | Check for `DENY` or `SAMEORIGIN` where appropriate and test clickjacking protection. |
| `Referrer-Policy` | Controls how much referrer information is shared with other websites. | Check whether sensitive URL information can leak through the Referer header. |
| `Permissions-Policy` | Controls access to browser features such as camera, microphone, and geolocation. | Check whether unnecessary browser features are restricted. |
| `Access-Control-Allow-Origin` | Specifies which origins can access a response through CORS. | Test arbitrary origin reflection and overly permissive origin policies. |
| `Access-Control-Allow-Credentials` | Allows credentials to be included in cross-origin requests when set to `true`. | Check whether credentialed CORS access is restricted to trusted origins. |
| `Set-Cookie` | Instructs the browser to store a cookie. | Check for `Secure`, `HttpOnly`, and appropriate `SameSite` attributes. |
| `Cache-Control` | Controls whether responses can be stored in caches. | Check whether sensitive authenticated responses use appropriate directives such as `no-store`. |
| `Server` | May disclose server software information. | Check whether unnecessary server version details are exposed. |
| `X-Powered-By` | May disclose application frameworks or technologies. | Check whether unnecessary technology information is exposed. |
| `Access-Control-Allow-Methods` | Lists HTTP methods permitted by CORS. | Check whether unnecessary methods are allowed for cross-origin requests. |
| `Access-Control-Allow-Headers` | Specifies request headers permitted by CORS. | Check whether sensitive or unnecessary headers are allowed. |
| `WWW-Authenticate` | Indicates an authentication challenge, commonly associated with HTTP authentication. | Check authentication mechanisms and whether challenges reveal unnecessary information. |
| `Content-Type` | Defines the format of the HTTP request or response body. | Check MIME-type validation, incorrect content types, and unsafe file handling. |

## 2. HTTP Status Codes

| HTTP Header or Status Code | Security Meaning | What to Test |
|---|---|---|
| `200 OK` | Request succeeded. | Check whether sensitive information is exposed to unauthorized users. |
| `201 Created` | A resource was successfully created. | Check whether unauthorized users can create resources. |
| `204 No Content` | Request succeeded without returning a response body. | Check whether unauthorized state-changing operations are accepted. |
| `301 Moved Permanently` | Resource has permanently moved. | Test redirect handling and potential open redirect vulnerabilities. |
| `302 Found` | Temporary redirect. | Check whether user-controlled redirect parameters can redirect users to external websites. |
| `400 Bad Request` | Server cannot process the malformed request. | Test input validation and check whether detailed error messages expose internal information. |
| `401 Unauthorized` | Authentication is required or credentials are invalid. | Test authentication enforcement and session handling. |
| `403 Forbidden` | Server refuses access to the requested resource. | Test whether access controls can be bypassed through alternate endpoints, roles, or HTTP methods. |
| `404 Not Found` | Requested resource does not exist or is concealed. | Check whether restricted resources are consistently concealed where required. |
| `405 Method Not Allowed` | HTTP method is not supported for the endpoint. | Test whether alternative methods bypass access restrictions. |
| `408 Request Timeout` | Server timed out waiting for a request. | Review timeout handling and resource consumption behavior. |
| `429 Too Many Requests` | Client exceeded the permitted request rate. | Check rate limiting on login, password reset, OTP, and sensitive API endpoints. |
| `500 Internal Server Error` | Server encountered an unexpected error. | Test whether malformed input causes errors or exposes stack traces and internal details. |
| `502 Bad Gateway` | Gateway received an invalid response from an upstream server. | Review error handling and information disclosure. |
| `503 Service Unavailable` | Server is temporarily unable to handle requests. | Review service resilience and whether excessive requests can affect availability. |
| `504 Gateway Timeout` | Gateway did not receive a timely upstream response. | Check timeout handling and potential resource exhaustion conditions. |

