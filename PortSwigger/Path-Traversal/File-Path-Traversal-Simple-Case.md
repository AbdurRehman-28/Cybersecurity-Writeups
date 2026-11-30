# File path traversal, simple case

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater)

## Goal
Retrieve the contents of `/etc/passwd` from the server by abusing a file-path parameter.

## Vulnerable endpoint
The shop loads product images through a separate request:

````
GET /image?filename=21.jpg
````

The `filename` parameter is user-controlled and is used by the server to read a file from disk.

## Steps
1. Browsed the shop with Burp's proxy on and opened a product page.
2. In Proxy > HTTP history, found the request that loads the product image: `/image?filename=21.jpg`.
3. Sent that request to Repeater.
4. Replaced the `filename` value with `../../../etc/passwd` and sent the request.

## Payload
````
GET /image?filename=../../../etc/passwd
````

## Result
The server responded with `200 OK` and the body contained the real contents of `/etc/passwd` (user accounts such as `root`, `daemon`, `www-data`), which confirms the traversal worked.

Notes on the response:
- `Content-Type` was `image/jpeg` even though the body was plain text. The server sets the type for that endpoint regardless of the file served, so the browser would show a broken image and the result has to be read in Burp.

## Why it works
The app most likely stores images in a folder such as `/var/www/images/`, builds the path by joining that folder with the `filename` value, and reads the file. It does not check that the final path stays inside the images folder. Each `../` moves one directory up, so three of them reach the filesystem root (`/`), and `etc/passwd` is then read from there. Extra `../` sequences are harmless on Linux because going up from `/` stays at `/`.

## Impact
An attacker can read any file the web server process has permission to open, such as application source code, config files containing credentials or API keys, and OS files. In a real application this could lead to full compromise if secrets are exposed.

## Remediation
- Avoid building file paths from raw user input; use an allowlist of permitted filenames or IDs.
- If user input must be used, canonicalize the final path (resolve `..` and symlinks) and verify it starts with the intended base directory before reading.
- Run the web server with least privilege so it cannot read sensitive files outside the application folder.

## Takeaways
- Look for any parameter that points to a file or path (`filename`, `file`, `doc`, `template`, `page`, `download`), not only this exact name.
- Test the parameter in Repeater and read the response body, not only the rendered page.
- Changing `productId` in the URL only helped me find a new image request; the vulnerability is in `/image?filename=`.
````
````

The outer block uses four backticks so the inner three-backtick blocks copy correctly. Copy everything inside it, without the outer fence lines, into the GitHub file.
