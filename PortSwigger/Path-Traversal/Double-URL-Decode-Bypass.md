# File path traversal, traversal sequences stripped with superfluous URL-decode

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater)

## Goal
Retrieve the contents of `/etc/passwd` even though the app URL-decodes the input and strips `../` from the result.

## Vulnerable endpoint
The shop loads product images through a separate request:

~~~
GET /image?filename=21.jpg
~~~

The `filename` parameter is user-controlled and is used by the server to read a file from disk.

## Steps
1. Browsed the shop with Burp's proxy on and opened a product page (`product?productId=12`).
2. In Proxy > HTTP history, found the request that loads the product image: `/image?filename=21.jpg`.
3. Sent that request to Repeater.
4. A single URL-encoded payload would decode to `../` before the strip check and get removed, so I double URL-encoded the traversal sequence instead.
5. Replaced the `filename` value with `%252e%252e%252f%252e%252e%252f%252e%252e%252fetc/passwd` and sent the request.

## Payload
~~~
GET /image?filename=%252e%252e%252f%252e%252e%252f%252e%252e%252fetc/passwd
~~~

## Result
The server responded with `200 OK` and the body contained the real contents of `/etc/passwd`, which confirms the bypass worked.

## Why it works
The app decodes the input and checks it for `../` only once, right after that first decode. Sending a double-encoded sequence (`%252e%252e%252f`) means the first decode only turns `%25` into `%`, producing `%2e%2e%2f` — which does not look like `../` yet, so the filter finds nothing to strip and lets it through. Later, in a separate part of the app (when the file is actually opened), the value is decoded a second time, and this time `%2e%2e%2f` becomes `../`. No filter runs at this second stage, so the traversal sequence reaches the filesystem untouched.

## Impact
An attacker can read any file the web server process has permission to open, such as application source code, config files containing credentials or API keys, and OS files, even when the app decodes input and strips traversal sequences.

## Remediation
- Avoid building file paths from raw user input; use an allowlist of permitted filenames or IDs.
- Decode user input fully (to a stable, final form) exactly once, then validate; never decode the same value more than once at different stages of processing.
- Canonicalize the final path (resolve `..` and symlinks) and verify it starts with the intended base directory before reading.
- Run the web server with least privilege so it cannot read sensitive files outside the application folder.

## Takeaways
- When a filter decodes and checks input, test whether a second, hidden layer of encoding slips past the check and gets revealed later.
- A single encode vs. a double encode behave very differently depending on how many times the app decodes before use.
