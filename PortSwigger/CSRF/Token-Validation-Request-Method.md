# CSRF where token validation depends on request method

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite, PortSwigger exploit server

## Goal
Bypass CSRF token validation by changing the request method, since the defense only applies to certain request types.

## Vulnerable endpoint
```
GET /my-account/change-email
POST /my-account/change-email  (protected with a CSRF token)
```

## Steps
1. Logged in with the given credentials (`wiener:peter`) and observed that the normal "change email" form submits via `POST` and includes a CSRF token, which is validated by the server.
2. Tested sending the same request as `GET` instead of `POST`. The server accepted it and performed the email change without requiring any CSRF token.
3. Built an auto-submitting HTML form using `method="GET"` instead of `POST`, hosted on the exploit server, and delivered it to the victim.

## Payload
```html
<form method="GET" action="https://<lab-host>/my-account/change-email">
    <input type="hidden" name="email" value="hgfhfhfhfhg@gfg">
</form>
<script>
    document.forms[0].submit();
</script>
```

## Result
When the victim's browser loaded the exploit page, the form auto-submitted a `GET` request, which the server processed without checking for a CSRF token, and the victim's email was changed.

## Why it works
The server only validates the CSRF token when the request method is `POST`. It never checks whether the same underlying action (changing the email) is also reachable via a different method like `GET`, and still performs the action regardless of which method was used to reach it. This mirrors a pattern seen earlier in Access Control labs: a security check that is tied to "how the request arrived" instead of "what action is being performed" leaves every other method as an unguarded path to the same functionality.

## Impact
An attacker can fully bypass CSRF protection simply by changing the HTTP method of the forged request, achieving the same account takeover potential as if no CSRF defense existed at all.

## Remediation
- Enforce CSRF token validation consistently across every method that can trigger a given sensitive action, not only the method the legitimate UI happens to use.
- Where possible, restrict sensitive state-changing actions (like changing an email) to a single, specific HTTP method (typically `POST`), and reject the same action on any other method entirely, rather than silently processing it unprotected.

## Takeaways
- Whenever a CSRF (or other) protection appears to apply only to the "normal" request flow, test the same action via other HTTP methods to see if the check was method-specific.
- This is the same category of bug as "method-based access control can be circumvented" from the Access Control topic, applied specifically to CSRF token checks.
