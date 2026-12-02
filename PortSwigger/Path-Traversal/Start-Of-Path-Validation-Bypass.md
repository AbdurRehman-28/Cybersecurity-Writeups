# File path traversal, validation of start of path

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater)

## Goal
Retrieve the contents of `/etc/passwd` even though the app validates that the filename starts with the expected base directory.

## Vulnerable endpoint
The shop loads product images through a separate request:

~~~
GET /image?filename=/var/www/images/14.jpg
~~~

The `filename` parameter is user-controlled and is used by the server to read a file from disk. Unlike earlier labs, the normal request itself reveals the base directory, `/var/www/images/`.

## Steps
1. Browsed the shop with Burp's proxy on and opened a product page (`product?productId=5`).
2. In Proxy > HTTP history, found the request that loads the product image: `/image?filename=/var/www/images/14.jpg`.
3. Sent that request to Repeater.
4. Prepended the expected base directory to a traversal payload and replaced the `filename` value with `/var/www/images/../../../etc/passwd`.

## Payload
~~~
GET /image?filename=/var/www/images/../../../etc/passwd
~~~

## Result
The server responded with `200 OK` and the body contained the real contents of `/etc/passwd`, which confirms the bypass worked.

## Why it works
The app validates that the `filename` value starts with the expected base directory, `/var/www/images/`. It only checks that one condition and does not inspect or restrict anything that follows it. Prepending `/var/www/images/` satisfies the check, so the traversal sequence that comes right after (`../../../etc/passwd`) is passed through untouched and used to build the actual file path, letting it climb back out of the folder the check just confirmed it started in.

## Impact
An attacker can read any file the web server process has permission to open, such as application source code, config files containing credentials or API keys, and OS files, even when the app checks that input starts with a specific directory.

## Remediation
- Avoid building file paths from raw user input; use an allowlist of permitted filenames or IDs.
- Don't validate only the start of a string; canonicalize the full path (resolve `..` and symlinks) and check that the final, resolved path still starts with the base directory.
- Run the web server with least privilege so it cannot read sensitive files outside the application folder.

## Takeaways
- A check on the start of a string says nothing about what comes after it. Always test what happens when you satisfy the check and then append something malicious.
- Canonicalizing the path after validation, not just checking a prefix, is the only reliable defense.
