# 1. Intercepting Proxy and HTTPS Interception

## What is an intercepting proxy?

An **intercepting proxy** sits between a browser (client) and a web server. Instead of sending a request directly to the server, the browser sends it to the proxy. The proxy can inspect, pause, modify, forward, or replay HTTP traffic.

### Request flow

1. The browser is configured to send web traffic to the proxy.
2. The proxy receives the browser's HTTP request.
3. The tester can inspect or modify the request.
4. The proxy forwards the request to the destination server.
5. The server responds to the proxy.
6. The proxy displays the response and returns it to the browser.

```text
Browser  <---->  Burp Suite Proxy  <---->  Web Server
             inspect / modify
```

## How HTTPS interception works

HTTPS encrypts traffic between a client and a server using TLS. To inspect HTTPS traffic, Burp creates two separate TLS connections:

- Browser to Burp: Burp presents a certificate signed by its own **Burp CA**.
- Burp to website: Burp establishes a separate TLS connection with the real website and validates its certificate.

The browser must trust Burp's CA certificate. Otherwise, it will show a certificate warning because the certificate presented by Burp is not signed by a CA the browser trusts.

### Configure the Burp CA certificate

1. Start Burp Suite and open **Proxy**.
2. Confirm the proxy listener is running, commonly at `127.0.0.1:8080`.
3. Configure the browser to use that proxy.
4. While the browser is proxied through Burp, visit `http://burp` or use Burp's certificate download option.
5. Download the **CA Certificate**.
6. Import it into the browser's certificate authorities/trust store and enable it for identifying websites, if the browser offers that option.
7. Revisit an HTTPS site and confirm that requests and responses appear in Burp.

> Only install a proxy CA certificate in a browser or test environment you control. Remove it when it is no longer needed.

## Point the browser to `127.0.0.1:8080`

In the browser's network or proxy settings, select manual proxy configuration and enter:

| Setting | Value |
|---|---|
| HTTP proxy | `127.0.0.1` |
| HTTPS proxy | `127.0.0.1` |
| Port | `8080` |
| Use this proxy for all protocols | Enable if available |
| Bypass list | Keep local addresses excluded only if required by the lab |

`127.0.0.1` is the loopback address, meaning the proxy is running on the same computer as the browser. `8080` is Burp's common default listener port; verify the actual listener configuration in Burp.

## Quick verification

- Open a test website.
- Check **Proxy > HTTP history** in Burp.
- Confirm that the browser's requests appear.
- If HTTPS requests show certificate errors, verify that the Burp CA is correctly installed and trusted.
- If no traffic appears, check the listener, browser proxy settings, and any VPN or system proxy configuration.
