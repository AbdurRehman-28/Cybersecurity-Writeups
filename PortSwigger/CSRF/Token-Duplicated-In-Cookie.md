# CSRF where token is duplicated in cookie

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite, PortSwigger exploit server

## Goal
Exploit a CSRF token that is duplicated as a cookie, where validation only checks that the form value matches the cookie value.

## Vulnerable endpoints
```
POST /my-account/change-email
GET  /?search=...   (reflects input into a Set-Cookie response header)
```

## Steps
1. Logged in with the given credentials and captured the change-email request, noting a `csrf` form parameter and a `csrf` cookie holding the same value.
2. Found that the `search` parameter is reflected unsanitized into a response header, allowing CRLF injection to set an arbitrary `Set-Cookie` header, the same technique used in the previous lab.
3. Used this to set an attacker-chosen `csrf` cookie value on the victim's browser, matching the same value placed in the forged form.
4. Combined both into one exploit page: an `<img>` tag triggers the cookie-injection request, and its `onerror` handler submits the forged form once the cookie is set.

## Payload
```html
<form method="POST" action="https://<lab-host>/my-account/change-email">
    <input type="hidden" name="email" value="welm@gift.com93">
    <input type="hidden" name="csrf" value="5WFQnNQj6QAlzFyt7HeBTPBGTV0p73iN">
</form>
<img src="https://<lab-host>/?search=test%0d%0aSet-Cookie:%20csrf=5WFQnNQj6QAlzFyt7HeBTPBGTV0p73iN%3b%20SameSite=None"
     onerror="document.forms[0].submit();"/>
```

## Result
When the victim's browser loaded the exploit page, the cookie-injection request set the `csrf` cookie to the attacker's chosen value, the form then submitted with the same value, and the server accepted the match and changed the victim's email, confirming the lab was solved.

## Why it works
The server duplicates the CSRF token into a cookie and validates a request by checking only that the form's `csrf` value matches the `csrf` cookie's value, a pattern called the "double submit cookie" pattern. This pattern only works as a defense if an attacker genuinely cannot set or overwrite that cookie on the victim's browser. Here, a separate header injection vulnerability (the unsanitized `search` parameter) allows exactly that, letting the attacker set the cookie to any value of their choosing and then submit a matching value in the forged form, defeating the check entirely.

## Impact
The double-submit cookie CSRF defense is fully bypassed by chaining it with a header injection vulnerability that allows the attacker to control the victim's cookie value, leading to CSRF-driven account takeover.

## Remediation
- Fix the header injection vulnerability: never reflect unsanitized user input into any HTTP response header.
- Do not rely solely on the double-submit cookie pattern; tie the CSRF token to the authenticated session server-side as the primary defense, so that even if a cookie can be set or overwritten, the request still fails validation.

## Takeaways
- The "double submit cookie" CSRF pattern is only as strong as the application's resistance to any mechanism (XSS, header injection, subdomain cookie tossing) that lets an attacker set cookies in the victim's browser.
- A single underlying bug (header injection here) can be reused to defeat multiple different CSRF protection mechanisms across different labs.
