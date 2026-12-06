# CSRF vulnerability with no defenses

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite, PortSwigger exploit server

## Goal
Craft an HTML page that uses CSRF to change the victim's email address, with no CSRF protections present.

## Vulnerable endpoint
```
POST /my-account/change-email
```

## Steps
1. Logged in with the given credentials (`wiener:peter`) and used the "change email" feature to see the request format.
2. Confirmed the request is a simple `POST` with an `email` parameter and no CSRF token anywhere in the form or request.
3. Built an auto-submitting HTML form targeting the endpoint, hosted on the provided exploit server.
4. Stored the exploit and delivered it to the victim.

## Payload
```html
<form method="POST" action="https://<lab-host>/my-account/change-email">
    <input type="hidden" name="email" value="hgfhfhfhfhg@gfg">
</form>
<script>
    document.forms[0].submit();
</script>
```

## Result
When the victim's browser loaded the exploit page, the form submitted automatically in the background, and the victim's email address was changed, confirming the lab was solved.

## Why it works
The `change-email` endpoint has no CSRF defenses at all: no CSRF token, no check on the `Referer` header, and no restrictive `SameSite` attribute on the session cookie. Since the victim is already logged in to the real site, their browser automatically attaches their session cookie to any request sent to that site's domain, regardless of which page triggered the request. The exploit page's auto-submitting form fires a request to the real endpoint, the browser attaches the victim's valid session cookie, and the server processes it exactly as if the victim had submitted the form themselves.

## Impact
Any attacker can change a victim's email address (and from there, likely trigger a password reset to that attacker-controlled address, leading to full account takeover) just by getting the victim to load a malicious page, with no interaction beyond visiting it.

## Remediation
- Implement a CSRF token: a unique, unpredictable value generated per session, required on the request, and validated server-side against the session it was issued for.
- Set the session cookie's `SameSite` attribute to `Lax` or `Strict` to prevent it from being attached to cross-site requests like this one.
- Optionally use Referer/Origin header validation as a secondary, defense-in-depth measure (not a replacement for a CSRF token).

## Takeaways
- An endpoint with no CSRF token, no SameSite restriction, and no Referer check is fully exploitable with the most basic auto-submitting form technique.
- The exploit server workflow (build HTML, host it, "deliver to victim") simulates exactly how a real attacker would deliver a CSRF page via a link or embedded content.
