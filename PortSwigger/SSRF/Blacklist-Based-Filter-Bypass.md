# SSRF with blacklist-based input filter

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Repeater)

## Goal
Bypass a blacklist-based filter that blocks obvious SSRF payloads like `localhost` and `127.0.0.1/admin`, to reach the internal admin interface and delete the user "carlos".

## Vulnerable endpoint
```
POST /product/stock
```

## Steps
1. Captured the stock-check request with its `stockApi` parameter.
2. Tried `http://127.0.0.1/` and `http://127.0.0.1/admin` directly; both were blocked with a message indicating the input was restricted for security reasons, confirming a blacklist filter is checking for `127.0.0.1`/`localhost`-style strings.
3. Tried an alternate representation of the same loopback address, `http://127.1/` (a valid, shorthand IPv4 notation that resolves to `127.0.0.1`, but doesn't match a filter looking for the literal string `127.0.0.1`). This bypassed the first check.
4. Tried `http://127.1/admin` directly; this was still blocked, since the filter also checks for the literal string `admin` in the path.
5. Bypassed the second check by double URL-encoding just the letter `a` in "admin" (`a` → `%61` → `%2561`), producing a path the filter doesn't recognize as matching "admin" at the string-matching stage, but which decodes back to `admin` once the request actually reaches the server:
   ```
   http://127.1/%2561dmin
   ```
6. This returned the admin panel content. Adjusted the path to perform the delete action.

## Payload
```
stockApi=http://127.1/%2561dmin/delete?username=carlos
```

## Result
The request succeeded, bypassing both blacklist checks (the loopback address check and the "admin" path check), and the admin interface's delete action removed the user "carlos", confirming the lab was solved.

## Why it works
A blacklist filter blocks specific, known-bad strings, but there are often many different ways to represent the same effective destination or path. `127.1` is a valid, lesser-known shorthand for `127.0.0.1` that most simple string-matching filters don't anticipate, since they're typically written to catch only the common, expected form of the loopback address. Similarly, double URL-encoding a single character in a restricted keyword (here, `a` in "admin") produces a string that doesn't textually match the filter's blocklist at the point it is checked, but is still decoded back to the original, blocked value by the time the server actually processes the request, since encoding is often resolved after the filter runs. Both bypasses exploit the same underlying weakness: a blacklist can only catch input matching exact, anticipated patterns, and there is frequently more than one way to express the same effective value.

## Impact
An attacker can fully bypass a blacklist-based SSRF defense using well-known alternate address notations and encoding tricks, reaching the same internal functionality as if no filter existed at all.

## Remediation
- Avoid blacklisting as a primary defense for SSRF; it is inherently incomplete, since it requires anticipating every possible way an attacker could represent a blocked value.
- Where possible, use an allowlist of permitted destinations instead, and validate the fully resolved, decoded value (not the raw string) against it.
- Normalize/fully decode input before applying any validation, so that encoding tricks like double URL-encoding cannot slip past the check.

## Takeaways
- Alternate representations of loopback/internal addresses (`127.1`, `0`, `0x7f000001`, IPv6 equivalents like `::1`) are worth testing whenever a blacklist appears to block the standard form.
- Double (or even triple) URL-encoding a single character in a blocked keyword is a reliable technique against filters that check the raw, not-fully-decoded string.
