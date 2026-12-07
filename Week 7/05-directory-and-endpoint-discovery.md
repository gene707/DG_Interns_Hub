# 5. Directory and Endpoint Discovery

Directory and endpoint discovery uses a list of candidate paths to identify resources that may exist on a web server. It is useful for authorized application mapping, but it can generate substantial traffic.

## How wordlists work

A **wordlist** is a text file containing candidate directory or file names. A discovery tool requests each candidate path and evaluates the response.

For example, a small wordlist might contain:

```text
admin
api
backup
uploads
login
```

A tool combines each word with the target URL:

```text
https://example.test/admin
https://example.test/api
https://example.test/backup
```

The response is evaluated using factors such as:

- HTTP status code.
- Response size or word count.
- Redirect behavior.
- Response content or similarity.
- Response time.

A response such as `200 OK` does not automatically mean a useful or accessible resource was found. Applications may return the same status for custom error pages.

## SecLists

**SecLists** is a widely used collection of security-testing wordlists. It contains lists for directory and file discovery, usernames, passwords, parameters, and other testing categories.

Choose a list that fits the application and the authorized test. Larger lists take longer and create more traffic. Avoid using password lists against real authentication systems unless the engagement explicitly authorizes that activity.

## ffuf vs. Gobuster vs. dirsearch

| Tool | Main Strength | Typical Use | Notes |
|---|---|---|---|
| **ffuf** | Flexible and fast web fuzzer with configurable matchers and filters. | Discover paths, files, virtual hosts, or parameter values in a lab. | Highly configurable; filtering false positives is important. |
| **Gobuster** | Straightforward Go-based enumeration tool. | Directory/file discovery and DNS or virtual-host enumeration. | Simple command-line workflow and several enumeration modes. |
| **dirsearch** | Web path scanner with useful extension and response-handling options. | Search for directories and files using wordlists. | Convenient for common web content discovery tasks. |

## Example commands for a controlled lab

Use only a lab target or an explicitly authorized host.

```bash
ffuf -u http://192.0.2.10/FUZZ -w /path/to/wordlist.txt
```

```bash
gobuster dir -u http://192.0.2.10 -w /path/to/wordlist.txt
```

```bash
python3 dirsearch.py -u http://192.0.2.10 -w /path/to/wordlist.txt
```

`192.0.2.10` is an example documentation address, not a real target. Replace it only with the address of your authorized lab.

## Why rate-limit scans?

Rate limiting helps to:

- Reduce load on the target server.
- Avoid degrading service for legitimate users.
- Reduce the chance of triggering account lockouts or defensive controls.
- Keep testing predictable and easier to attribute.
- Stay within the engagement's agreed traffic limits.

## Responsible discovery checklist

- Confirm scope and permission before scanning.
- Start with a small, relevant wordlist.
- Use a conservative request rate and concurrency.
- Avoid aggressive recursion unless approved.
- Stop if the service becomes unstable or the owner requests it.
- Record the command, wordlist, time, rate, and notable responses.
- Manually verify candidate paths before reporting them.
