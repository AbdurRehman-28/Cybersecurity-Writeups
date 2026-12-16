# SameSite Strict bypass via client-side redirect

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite, PortSwigger exploit server

## Goal
Bypass SameSite=Strict cookie restrictions by chaining an open client-side redirect on the real site to reach a sensitive action without a cross-site hop on the final request.

## Vulnerable endpoints
```
GET /post/comment/confirmation?postId=<value>   (open client-side redirect)
POST /my-account/change-email                    (sensitive action, no CSRF token)
```

## Steps
1. Identified that `/post/comment/confirmation?postId=` performs a client-side redirect based on the `postId` value, normally used to send the user back to the blog post they commented on.
2. Tested that this parameter is not properly restricted to numeric post IDs, and could instead be given a path, allowing it to redirect to arbitrary paths on the same site. Tried several payloads to confirm the behavior, including path traversal to escape the expected directory and reach `/my-account/`.
3. Built a payload that redirects through this page straight into the sensitive change-email action, with parameters appended.
4. Since the first hop (attacker's page to `lms-style` real site) is cross-site, and `SameSite=Strict` normally blocks the cookie, the trick is that the final sensitive request is triggered by the real site's own client-side redirect, making that specific hop appear same-site, so the cookie is attached there.
5. Hosted the exploit on the exploit server and delivered it to the victim.

## Payload
```html
<script>
    document.location = "https://<lab-host>/post/comment/confirmation?postId=../../my-account/change-email?email=jojo%40qwerty%26submit=1";
</script>
```

## Result
When the victim's browser loaded the exploit page, it navigated to the real site's comment confirmation page, which then client-side redirected (via the manipulated `postId`) directly into the change-email action, with the session cookie attached (because that final hop was same-site), successfully changing the victim's email and confirming the lab was solved.

## Why it works
`SameSite=Strict` evaluates each individual request's origin, not the overall chain that led to it. The attacker's page only triggers the first, cross-site hop, to a real, legitimate page on the target site that happens to have an open-redirect flaw. That page's own client-side JavaScript then performs a second navigation, which is same-site (since the browser is now already on the real site), so the cookie is attached to this final, sensitive request. By using the open-redirect feature as an intermediate stepping stone, the attacker makes the request that actually matters appear to originate from the site itself.

## Impact
SameSite=Strict's protection is fully bypassed by chaining it with an unrelated open-redirect vulnerability, allowing the same account takeover impact as if SameSite offered no protection at all.

## Remediation
- Fix the open redirect: validate that the `postId` parameter (or any redirect target) is a legitimate identifier (e.g., a numeric ID matching an existing record), never an arbitrary path or URL.
- Do not rely on SameSite cookies as the sole CSRF defense; pair them with a CSRF token so that even a same-site request can't trigger the sensitive action without the correct token.

## Takeaways
- SameSite protections can be defeated by chaining an unrelated vulnerability (an open redirect) that lets an attacker make a request appear to originate from the target site itself.
- Any parameter that controls where a user is redirected is worth testing for path traversal or arbitrary redirect targets, especially on applications relying on SameSite as a primary CSRF defense.
