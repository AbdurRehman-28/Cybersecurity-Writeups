# SSRF with whitelist-based input filter

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Repeater)

## Goal
Bypass a whitelist-based filter that only permits requests to `stock.weliketoshop.net`, to reach the internal admin interface and delete the user "carlos".

## Vulnerable endpoint
```
POST /product/stock
```

## Steps
1. Captured the stock-check request with its `stockApi` parameter.
2. Tried `http://127.0.0.1/` and `http://127.0.0.1/admin`; both were rejected with "External stock check host must be stock.weliketoshop.net", confirming a whitelist check on the hostname.
3. Tried embedding credentials in the URL before the expected hostname, `http://gjhgjg@stock.weliketoshop.net/`, to test how the server parses the URL's authority component.
4. Appended a `#` to the fake username; the URL was rejected outright at this stage.
5. Double URL-encoded the `#` (`#` → `%23` → `%2523`), which produced an "Internal Server Error" response suggesting the server attempted to connect using everything before the encoded `#` as the actual target hostname, rather than `stock.weliketoshop.net`.
6. Built the final payload using `localhost` as the real target, disguised before an `@` and an encoded `#`, with the expected whitelisted hostname placed afterward purely to satisfy the filter's string check.

## Payload
```
stockApi=http://localhost:80%2523@stock.weliketoshop.net/admin/delete?username=carlos
```

## Result
The request succeeded in reaching the internal admin interface on `localhost` and performed the delete action against "carlos", confirming the lab was solved.

## Why it works
The whitelist filter checks that the URL contains the expected hostname, `stock.weliketoshop.net`, but it doesn't correctly account for the URL's authority (userinfo) syntax, `scheme://user:password@host`. By placing `localhost:80%2523` before the `@` symbol, the string still appears to end with (or contain) `stock.weliketoshop.net`, satisfying a naive filter check. However, when the URL is actually parsed and connected to, everything before `@` is treated as userinfo (username/password), with the real destination being whatever comes immediately after `@`, except that the double-encoded `#` (`%2523`), once decoded once to `%23`, is interpreted by the underlying HTTP client as a fragment marker ending the authority/host portion early, at `localhost`, causing the actual connection to be made to `localhost` instead of the whitelisted domain. This is a classic URL-parsing confusion: the filter's view of "what is the host" differs from the HTTP client's actual parsing of the same string, and the client's interpretation is what determines where the request truly goes.

## Impact
An attacker can bypass a whitelist-based SSRF filter entirely by exploiting ambiguity in URL parsing (userinfo syntax and fragment markers), reaching arbitrary internal hosts despite the filter appearing to enforce a strict allowlist.

## Remediation
- Avoid relying on substring or naive hostname matching for allowlist validation; properly parse the URL (using a robust, well-tested URL parser) and extract the actual host component before validation.
- Validate the fully resolved, decoded host that the HTTP client will actually connect to, not just the raw string supplied in the request.
- Where possible, use a strict URL parser that rejects ambiguous or unusual constructs (embedded credentials, unexpected encoding) outright rather than attempting to interpret them permissively.

## Takeaways
- URL authority syntax (`user:password@host`) and fragment markers (`#`) are powerful tools for confusing naive hostname-matching filters, since the filter may see one "host" in the raw string while the actual HTTP client resolves a completely different one.
- Error messages (like "Internal Server Error... could not connect") can be valuable signals that a bypass attempt is partially working, even before fully succeeding, worth paying attention to rather than dismissing as just a failure.
- Double URL-encoding a special character (`#` → `%2523`) is a recurring technique across multiple SSRF/filter-bypass scenarios, since it survives one decode pass unnoticed and only reveals its true effect at a later processing stage.
