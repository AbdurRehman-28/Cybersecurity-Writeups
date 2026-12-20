# CSRF with broken Referer validation

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite, PortSwigger exploit server

## Goal
Bypass a naive Referer validation check that only verifies the expected domain appears somewhere in the Referer string, rather than properly checking the actual origin.

## Vulnerable endpoint
```
POST /my-account/change-email
```

## Steps
1. Logged in and captured the change-email request, then tested the Referer check in Repeater with crafted values:
   - `Referer: https://hello.com/0a5d...web-security-academy.net` — accepted
   - `Referer: https://0a5d...web-security-academy.net/hello.com` — accepted
   
   Both succeeded, confirming the server only checks whether the lab's domain appears as a substring anywhere in the Referer, rather than verifying it's the actual origin.
2. Built an exploit page that uses `history.pushState` to rewrite the browser's visible URL to include the lab's domain as a query string, without actually navigating away:
   ```html
   <script>history.pushState("", "", "/?0a5d00da03fc2cdc80b162210030003b.web-security-academy.net")</script>
   ```
3. Initial attempt failed, because the browser's default `Referrer-Policy` (`strict-origin-when-cross-origin`) strips the path and query string from the Referer header on cross-origin requests, so the crafted query string never actually appeared in the real Referer header sent.
4. Added a `Referrer-Policy: unsafe-url` response header to the exploit page (via the exploit server's response head field), which forces the browser to send the full URL, including the crafted path/query, in the Referer header even cross-origin.
5. Combined into one exploit: the pushState trick plus the policy header plus an auto-submitting form, then delivered it to the victim.

## Payload
```
Response headers:
Content-Type: text/html; charset=utf-8
Referrer-Policy: unsafe-url

Body:
<script>history.pushState("", "", "/?0a5d00da03fc2cdc80b162210030003b.web-security-academy.net")</script>
<form method="POST" action="https://<lab-host>/my-account/change-email">
    <input type="hidden" name="email" value="hack@read.com">
</form>
<script>
    document.forms[0].submit();
</script>
```

## Result
When the victim's browser loaded the exploit page, the crafted URL (containing the lab's domain as a query string) was sent as the full Referer header, thanks to the `unsafe-url` policy, and the server's naive check accepted it, changing the victim's email and confirming the lab was solved.

## Why it works
The server validates the Referer header by checking only that the expected domain appears somewhere within the string, rather than properly parsing and verifying the actual origin. This can be bypassed by placing the expected domain anywhere in a URL the attacker controls, such as in a query string or as a fake subdomain prefix. However, by default, browsers truncate the Referer header to just the origin on cross-origin requests (via the `strict-origin-when-cross-origin` policy), stripping away any path or query string. Setting `Referrer-Policy: unsafe-url` on the attacker's page overrides this, forcing the browser to send the full crafted URL as the Referer, which is what makes the "contains" bypass actually deliverable against a real victim's browser.

**Note on `history.pushState`:** this is a standard browser API (used by real sites for URL changes without page reloads) that lets JavaScript rewrite the browser's current URL state without navigating. The Referer header is built from this current URL state at the moment a request fires, so using `pushState` to insert the lab's domain into the exploit page's own URL causes that domain to appear in the Referer sent by the form submission right after.

## Impact
Any naive Referer validation that checks for presence/substring matching rather than exact origin matching can be fully bypassed, achieving the same account takeover impact as if no CSRF defense existed.

## Remediation
- Never validate the Referer header with a substring or "starts with" check; parse the header properly and compare the full origin (scheme + host + port) against an exact allowlist.
- Prefer CSRF tokens as the primary defense; Referer-based validation, even implemented correctly, is inherently weaker since the header's presence and content are not fully guaranteed in every browser context.

## Takeaways
- Testing a security check's logic (substring vs. prefix vs. exact match) by placing the expected value in different positions of a crafted string is a standard technique for finding naive validation bugs.
- Browser defaults like `Referrer-Policy: strict-origin-when-cross-origin` can unintentionally block an otherwise-working exploit; `Referrer-Policy: unsafe-url` is the override needed to make a crafted Referer actually reach the server.
