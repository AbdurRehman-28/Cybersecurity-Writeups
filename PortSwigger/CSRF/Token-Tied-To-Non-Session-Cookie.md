# CSRF where token is tied to non-session cookie

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite, PortSwigger exploit server, two test accounts

## Goal
Exploit a CSRF token that is validated against a separate cookie (`csrfKey`), rather than being tied to the user's actual session.

## Vulnerable endpoints
```
POST /my-account/change-email
GET  /?search=...   (reflects input into a Set-Cookie response header)
```

## Steps
1. Logged into account 1 (`wiener`), captured the change-email request, and observed it includes both a `csrf` form parameter and a `csrfKey` cookie.
2. Tried tampering with just the `csrf` value while keeping the original `csrfKey` cookie; the request failed, confirming the two are checked against each other.
3. Logged into account 2 (`carlos`), captured its own valid `csrf` value and `csrfKey` cookie pair, and confirmed that swapping in this matching pair (both from the same account) worked on its own request, confirming the token is validated only against the cookie, not against the actual logged-in session.
4. Needed a way to set an arbitrary `csrfKey` cookie on the victim's browser, since the attacker has no direct way to set cookies on another user's domain. Found that the `/?search=` parameter is reflected unsanitized into a response header, allowing CRLF (`%0d%0a`) injection to inject an arbitrary `Set-Cookie` header:
   ```
   GET /?search=test%0d%0aSet-Cookie:%20csrfKey=<value>%3b%20SameSite=None
   ```
5. Combined this into one exploit page: an `<img>` tag whose `src` triggers the cookie-injection request, with its `onerror` handler submitting the forged change-email form (using a matching `csrf` value) once the cookie has been set.

## Payload
```html
<form method="POST" action="https://<lab-host>/my-account/change-email">
    <input type="hidden" name="email" value="helm@gift.com999">
    <input type="hidden" name="csrf" value="nXXXS4Y7U9dcVLXUGw4CYDIgR7ngUS6p">
</form>
<img src="https://<lab-host>/?search=test%0d%0aSet-Cookie:%20csrfKey=bubpSMt1L38pFHAAE3VYxyByfKIZN9OM%3b%20SameSite=None"
     onerror="document.forms[0].submit()">
```

## Result
When the victim's browser loaded the exploit page, the `<img>` request first set a `csrfKey` cookie matching the attacker-chosen `csrf` token value (via the header injection), then the form submitted, and the server accepted the matching pair and changed the victim's email, confirming the lab was solved.

## Why it works
The CSRF protection checks that the `csrf` value in the request matches the `csrfKey` cookie, but it never verifies that this cookie is tied to the victim's actual authenticated session. Since an attacker can obtain a valid, matching `csrf`/`csrfKey` pair from any account (including their own), the only remaining obstacle is getting that specific `csrfKey` value onto the victim's browser. A separate vulnerability, an unsanitized `search` parameter reflected into a response header, allows CRLF injection to forge an arbitrary `Set-Cookie` header, letting the attacker set the exact `csrfKey` value they need on the victim's browser before firing the forged request.

## Impact
The CSRF protection is fully defeated by chaining two separate flaws: a token not bound to the session, and a header injection vulnerability that lets an attacker set cookies on the victim directly. Full account takeover (email change, followed by password reset) is possible.

## Remediation
- Tie the CSRF token validation to the actual authenticated session, not to a separate cookie that is itself attacker-settable.
- Fix the header injection vulnerability: never reflect unsanitized user input into any HTTP response header; strip or encode CR/LF characters from input before using it in headers.

## Takeaways
- A CSRF token tied only to another cookie, rather than the session itself, is still vulnerable if an attacker can independently set that cookie on the victim's browser.
- Keep an eye out for secondary vulnerabilities (like header injection via reflected parameters) that can be chained with a CSRF weakness to achieve a full exploit.
- Testing with two separate accounts is a useful technique to isolate whether a token is genuinely session-bound or just internally self-consistent.
