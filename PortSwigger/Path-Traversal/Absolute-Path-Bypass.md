# File path traversal, traversal sequences blocked with absolute path bypass

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater)

## Goal
Retrieve the contents of `/etc/passwd` even though the app blocks directory traversal sequences.

## Vulnerable endpoint
The shop loads product images through a separate request:

~~~
GET /image?filename=21.jpg
~~~

The `filename` parameter is user-controlled and is used by the server to read a file from disk.

## Steps
1. Browsed the shop with Burp's proxy on and opened a product page.
2. In Proxy > HTTP history, found the request that loads the product image: `/image?filename=21.jpg`.
3. Sent that request to Repeater.
4. Tried the payload from the previous lab, `../../../etc/passwd`. It did not work, which showed the app filters traversal sequences.
5. Replaced the `filename` value with the absolute path `/etc/passwd` and sent the request.

## Payload
~~~
GET /image?filename=/etc/passwd
~~~

## Result
The server responded with `200 OK` and the body contained the real contents of `/etc/passwd` (user accounts such as `root`, `daemon`, `www-data`), which confirms the bypass worked.

## Why it works
The app tries to stop path traversal by blocking `../` sequences, but it only checks for that one pattern. An absolute path starts from the filesystem root (`/`), so it needs no `../` and nothing in the filter catches it. The app then uses the input directly as the file path instead of forcing it to stay inside the images folder, so the server opens `/etc/passwd`.

## Impact
An attacker can read any file the web server process has permission to open, such as application source code, config files containing credentials or API keys, and OS files, even when a basic traversal filter is in place.

## Remediation
- Avoid building file paths from raw user input; use an allowlist of permitted filenames or IDs.
- Do not rely on blocking bad patterns like `../`. There are many ways to write the same path, and a filter will miss some.
- Canonicalize the final path (resolve `..` and symlinks) and verify it starts with the intended base directory before reading.
- Run the web server with least privilege so it cannot read sensitive files outside the application folder.

## Takeaways
- A filter that blocks one pattern is weak protection. Always try other ways to reach the same file.
- When `../` is blocked, test an absolute path.
- Read the response body in Burp, since the response is labeled as an image even when it contains text.
