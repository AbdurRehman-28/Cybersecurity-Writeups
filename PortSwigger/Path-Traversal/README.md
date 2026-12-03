# Path Traversal | Server-Side Topic |

Path traversal (also called directory traversal) is a vulnerability that lets an attacker read files outside the folder an application meant to expose. It happens when the app uses user-controlled input, such as a file name, to build a path on the server's filesystem without checking where that path really ends up.

**OWASP 2025 category:** A01 Broken Access Control

## What an attacker can read
The attacker can access any file the web server process has permission to open, for example:
- Application source code
- Config files and credentials for backend systems (database passwords, API keys)
- Sensitive operating system files such as `/etc/passwd` on Linux or `win.ini` on Windows

In some cases the same flaw allows writing files, which can lead to code execution.

## How it works
The app takes a value like `?filename=report.pdf` and joins it to a base directory. By adding `../` (go up one folder) to the value, the attacker climbs out of that directory and reaches other parts of the filesystem.

## Common bypass techniques (covered in the labs)
- Plain `../` sequences
- Absolute path (`/etc/passwd`) when traversal sequences are blocked
- Nested sequences (`....//`) when the app strips `../` only once
- URL encoding and double URL encoding
- Expected base folder at the start of the path
- Null byte (`%00`) to get past a required file extension

## Prevention
1. **Avoid passing user input to filesystem APIs.** Many features can be rewritten so the user picks an ID or a name from a fixed list, and the server maps it to a file.
2. **If that isn't possible, use two layers of defense:**
   - **Validate the input.** Best is an allowlist of permitted values. If not, accept only safe characters (for example alphanumeric only).
   - **Canonicalize and check the final path.** Join the input to the base directory, resolve the full path with the platform's filesystem API, and confirm the result is still inside the base directory.
3. Run the web server with least privilege so it can't read sensitive files even if a bug exists.

Example (Java):

```java
File base = new File(BASE_DIRECTORY).getCanonicalFile();
File file = new File(base, userInput).getCanonicalFile();

if (file.toPath().startsWith(base.toPath())) {
    // safe to process the file
}
```

Comparing paths with `Path.startsWith` (instead of comparing strings) avoids a bypass where a sibling folder like `/var/www/images-evil` would match the string prefix `/var/www/images`.

## Labs

| # | Lab | Write-up |
|---|-----|----------|
| 1 | File path traversal, simple case | [Write-up](./File-Path-Traversal-Simple-Case.md) |
| 2 | File path traversal, traversal sequences blocked with absolute path bypass | [Write-up](./Absolute-Path-Bypass.md) |
| 3 | File path traversal, traversal sequences stripped non-recursively | [Write-up](./Non-Recursive-Strip-Bypass.md) |
| 4 | File path traversal, traversal sequences stripped with superfluous URL-decode | [Write-up](./Double-URL-Decode-Bypass.md) |
| 5 | File path traversal, validation of start of path | [Write-up](./Start-Of-Path-Validation-Bypass.md) |
| 6 | File path traversal, validation of file extension with null byte bypass | [Write-up](./Null-Byte-Extension-Bypass.md) |
