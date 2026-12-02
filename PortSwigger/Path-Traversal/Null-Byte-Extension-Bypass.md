# File path traversal, validation of file extension with null byte bypass

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater)

## Goal
Retrieve the contents of `/etc/passwd` even though the app validates that the filename ends with an expected extension.

## Vulnerable endpoint
The shop loads product images through a separate request:

~~~
GET /image?filename=21.jpg
~~~

The `filename` parameter is user-controlled and is used by the server to read a file from disk. This app requires the filename to end in an image extension such as `.jpg` or `.png`.

## Steps
1. Browsed the shop with Burp's proxy on and opened a product page.
2. In Proxy > HTTP history, found the request that loads the product image.
3. Sent that request to Repeater.
4. Built a traversal payload ending in a required extension, with a URL-encoded null byte (`%00`) placed between the real target and the fake extension.
5. Replaced the `filename` value with `../../../etc/passwd%00.png` and sent the request.

## Payload
~~~
GET /image?filename=../../../etc/passwd%00.png
~~~

## Result
The server responded with `200 OK` and the body contained the real contents of `/etc/passwd`, which confirms the bypass worked.

## Why it works
Two separate parts of the app treat the string differently. The extension validator reads the entire string, including everything after the null byte, and sees that it ends in `.png` as plain text, so it passes the check. Separately, the lower-level code that actually opens the file treats the null byte as the end of the string, so it only processes `../../../etc/passwd` and never reaches `.png`. Because the file that actually exists (`/etc/passwd`) and the file the validator thinks it checked (`...passwd%00.png`) are not the same string, the check approves a filename that is never the one actually opened.

## Impact
An attacker can read any file the web server process has permission to open, such as application source code, config files containing credentials or API keys, and OS files, even when the app restricts filenames to a specific extension.

## Remediation
- Avoid building file paths from raw user input; use an allowlist of permitted filenames or IDs.
- Reject any input containing a null byte before further processing.
- Use modern, memory-safe APIs for file handling that treat strings by their full length rather than stopping at a null byte.
- Canonicalize the final path (resolve `..` and symlinks) and verify it starts with the intended base directory before reading.

## Takeaways
- A null byte can make two different parts of an application disagree about where a string ends, letting one check pass while a different, unchecked part of the string is what actually gets used.
- This bypass is largely a legacy/historical technique (most modern languages and frameworks reject null bytes outright), but it's a good reminder to test how different layers of an app interpret the same input differently.
