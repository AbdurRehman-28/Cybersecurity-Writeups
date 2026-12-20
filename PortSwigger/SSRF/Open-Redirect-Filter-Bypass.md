# SSRF with filter bypass via open redirection vulnerability

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Repeater)

## Goal
Chain an open redirect vulnerability with a path-restricted SSRF filter to reach the internal admin interface and delete the user "carlos".

## Vulnerable endpoints
```
POST /product/stock
GET  /product/nextProduct?currentProductId=<id>&path=<url>   (open redirect)
```

## Steps
1. Captured the stock-check request. Tried `stockApi=http://192.168.0.12:8080` directly; the server rejected it with "Invalid external stock check url," confirming the stock checker is restricted to only accept local/relative application paths, not arbitrary external URLs.
2. While browsing, noticed a "next product" feature making a request like:
   ```
   GET /product/nextProduct?currentProductId=3&path=/product?productId=4
   ```
   This takes a `path` parameter and redirects the browser there, suggesting it may redirect to any supplied path without validating that it stays within the application.
3. Confirmed this is an open redirect by supplying an external URL in the `path` parameter and observing the server redirect there.
4. Since the stock checker only validates that the supplied `stockApi` value is a path local to the application (not an external URL), used the open redirect feature's own local path as the `stockApi` value, with the actual internal target embedded in its `path` parameter:
   ```
   stockApi=/product/nextProduct?path=http://192.168.0.12:8080/admin
   ```
5. This passed the stock checker's local-path validation (since the value starts as a relative, local-looking path), and the server followed the embedded redirect through to the actual internal admin interface. Adjusted the path for the delete action.

## Payload
```
stockApi=/product/nextProduct?path=http://192.168.0.12:8080/admin/delete?username=carlos
```

## Result
The server validated the supplied value as a local path (satisfying the SSRF filter), then internally followed the open redirect to the internal admin interface, which performed the delete action against "carlos", confirming the lab was solved.

## Why it works
The stock checker's SSRF defense only validates that the supplied value appears to be a legitimate, local path within the application, rejecting anything that looks like a direct external URL. However, the application has a separate feature (`nextProduct`) that performs an open redirect, taking a `path` parameter and sending the request onward to wherever it specifies, without validating that the target stays within the application. By supplying this redirect feature's own local URL as the `stockApi` value (which passes the local-path check), with the real target embedded inside its `path` parameter, the stock checker's own request is redirected to the attacker's chosen destination after the filter's check has already passed, since the filter only ever examines the initial, local-looking URL, not where it ultimately leads.

## Impact
A restrictive SSRF filter that only permits local, relative paths can still be fully bypassed if any other feature in the application performs an unvalidated open redirect, since that feature can be used as a stepping stone to reach any external or internal destination.

## Remediation
- Fix the open redirect: validate that the `path` parameter only points to legitimate, expected destinations within the application (e.g., an allowlist of valid paths, or ensuring the value cannot be an absolute URL to a different host).
- Do not assume that validating "looks like a local path" is sufficient for the stock checker; the final destination after any redirects should also be validated, or redirects should not be followed at all by the server-side request logic.

## Takeaways
- An SSRF filter that only checks the initial request destination can be defeated if the application has a separate, unrelated open redirect feature, since the filter has no visibility into what the redirect ultimately resolves to.
- Features like "next product," "go back," or similar navigation helpers that accept a path/URL parameter are worth testing for open redirects, especially when a stricter SSRF filter elsewhere makes direct exploitation difficult.
