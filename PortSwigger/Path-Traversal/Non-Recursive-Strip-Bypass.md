# File path traversal, traversal sequences stripped non-recursively

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater)

## Goal
Retrieve the contents of `/etc/passwd` even though the app strips `../` sequences from the input.

## Vulnerable endpoint
The shop loads product images through a separate request:

~~~
GET /image?filename=54.jpg
~~~

The `filename` parameter is user-controlled and is used by the server to read a file from disk.

## Steps
1. Browsed the shop with Burp's proxy on and opened a product page.
2. In Proxy > HTTP history, found the request that loads the product image: `/image?filename=54.jpg`.
3. Sent that request to Repeater.
4. Tried `../../../etc/passwd`. It did not work, since the app strips `../` sequences from the input.
5. Replaced the `filename` value with `....//....//....//etc/passwd` and sent the request.

## Payload
~~~
GET /image?filename=....//....//....//etc/passwd
~~~

## Result
The server responded with `200 OK` and the body contained the real contents of `/etc/passwd` (user accounts such as `root`, `daemon`, `www-data`), which confirms the bypass worked.

## Why it works
The app strips `../` from the input, but only in a single pass: it does not re-scan its own output after stripping. Each `....//` block contains a `../` in the middle, flanked by extra `.` and `/` characters. When the filter removes the inner `../`, the leftover characters on either side join back together into a new `../`. Doing this three times reconstructs `../../../`, which still reaches the filesystem root, and `etc/passwd` is then read from there.

Unlike the previous lab, this app's defense also blocked plain absolute paths (`/etc/passwd` did not work on its own), so the bypass had to target the non-recursive stripping logic instead.

## Impact
An attacker can read any file the web server process has permission to open, such as application source code, config files containing credentials or API keys, and OS files, even when the app actively removes traversal sequences.

## Remediation
- Avoid building file paths from raw user input; use an allowlist of permitted filenames or IDs.
- Don't strip a pattern once and assume the result is safe. Either reject the request outright when a bad pattern is found, or strip in a loop until no more matches remain.
- Canonicalize the final path (resolve `..` and symlinks) and verify it starts with the intended base directory before reading.
- Run the web server with least privilege so it cannot read sensitive files outside the application folder.

## Takeaways
- A sanitizer that deletes a bad pattern instead of rejecting the input can often be defeated by nesting the pattern inside itself.
- Don't assume a bypass technique from one lab or app will work on the next; test what the specific filter actually blocks.
- Absolute path alone didn't work here, which showed this app's defense is different from the previous lab's.
