# SameSite Lax bypass via method override

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite, PortSwigger exploit server

## Goal
Bypass SameSite=Lax cookie restrictions by using a method-override parameter to trigger a state-changing POST action via a GET request.

## Vulnerable endpoint
```
POST /my-account/change-email   (normally, but no CSRF token present)
```

## Steps
1. Logged in and captured the change-email request. Noted it had no CSRF token, so the only protection was the session cookie's default `SameSite=Lax` behavior (which blocks background/script-triggered cross-site POST requests, but still allows cookies on a top-level `GET` navigation).
2. Converted the request from `POST` to `GET`, moving parameters into the query string. This failed with a "method not allowed" style response, since the server's routing only accepts `GET` for reading, not for performing the change.
3. Added a `_method=POST` parameter to the GET request, which the framework uses to override the effective method it processes the request as.
4. Sent this GET request (now internally treated as POST) and it succeeded.
5. Built an exploit page that performs a top-level navigation to this URL, satisfying SameSite=Lax (since the browser sees it as a simple link navigation, not a background request).

## Payload
```html
<script>
    document.location = "https://<lab-host>/my-account/change-email?email=pwned@u&_method=POST";
</script>
```

Resulting request:
```
GET /my-account/change-email?email=pwned@u&_method=POST HTTP/2
Host: <lab-host>
Cookie: session=...
```

## Result
When the victim's browser navigated to this URL, the browser attached the session cookie (since it's a top-level GET navigation, permitted under SameSite=Lax), and the server treated the `_method=POST` override as a genuine POST, changing the victim's email. The server responded `302 Found`, confirming the lab was solved.

## Why it works
SameSite=Lax blocks cookies on cross-site background POST requests, but still allows cookies on a top-level navigation if the request is a GET. Normally, this would stop a CSRF attack on a POST-only sensitive action, since an attacker cannot make a cross-site GET request trigger a POST-only server function. However, this application's framework supports a method-override convenience feature (`_method=POST`), which lets the actual HTTP method used over the network (GET, permitted by SameSite=Lax) differ from the method the server-side application logic processes (POST, which performs the sensitive action). This combination defeats the SameSite=Lax protection entirely, since the attacker gets a GET request's cookie permissions with a POST request's actual effect.

## Impact
An attacker can fully bypass SameSite=Lax's default CSRF protection by forcing a GET request to behave as a POST, achieving the same account takeover impact as having no SameSite protection at all.

## Remediation
- Disable method-override support unless genuinely required, and never honor it for sensitive, state-changing actions.
- Always pair SameSite cookie protections with a proper CSRF token, rather than relying on SameSite alone, since method-override features (and other edge cases) can defeat SameSite protection on their own.
- Ensure sensitive actions are strictly scoped to their intended HTTP method at the routing level, not something that can be reinterpreted by a request parameter.

## Takeaways
- SameSite=Lax is not a complete CSRF defense by itself; it should be combined with CSRF tokens, especially on any endpoint that lacks one.
- Method-override parameters/headers (`_method`, `X-HTTP-Method-Override`) are worth testing whenever a request method appears to be restricted, since they can reintroduce bypassed functionality through a different method entirely.
