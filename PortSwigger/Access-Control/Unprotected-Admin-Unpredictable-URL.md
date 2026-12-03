# Unprotected admin functionality with unpredictable URL

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater), browser

## Goal
Find a hidden admin panel at an unpredictable URL and use it to delete the user "carlos".

## Recon
Unlike the previous lab, this admin URL is not a common guess and is not listed in `robots.txt`. The lab description states the location is "disclosed somewhere in the application," so the URL had to be found in the app's own code.

Looking at the page's inline JavaScript revealed:

```javascript
var isAdmin = false;
if (isAdmin) {
   var topLinksTag = document.getElementsByClassName("top-links")[0];
   var adminPanelTag = document.createElement('a');
   adminPanelTag.setAttribute('href', '/admin-fnl1sp');
   adminPanelTag.innerText = 'Admin panel';
   topLinksTag.append(adminPanelTag);
   ...
}
```

The script only adds a visible "Admin panel" link to the page if `isAdmin` is true. Since `isAdmin` was `false`, no link ever appeared on the page. However, the browser still downloads and can read the entire script regardless of the `isAdmin` value, so the URL `/admin-fnl1sp` was visible directly in the page source.

## Vulnerable endpoint
```
GET /admin-fnl1sp
```

## Steps
1. Viewed the page source / Burp's response for the main page and found the inline script above.
2. Noted the hidden admin URL, `/admin-fnl1sp`, even though `isAdmin` was false and no link was rendered.
3. Navigated directly to `/admin-fnl1sp`. The admin panel loaded fully, with no login required.
4. Used the panel's delete link to remove the user `carlos`.

## Result
The admin panel and its delete functionality were accessible with no authentication and no authorization check, confirming the lab was solved.

## Why it works
Hiding the admin link with a client-side JavaScript check (`if (isAdmin)`) only controls what is rendered on the page. The check runs entirely in the browser, which the user controls, so the user can read the script and the URL it was guarding, regardless of whether the condition is true. The check has no way to stop a request for that URL made directly, since real access control has to be enforced on the server for every request, not only decided by what the client chooses to display. Because the server never checked whether the requester was actually an admin, anyone who found the URL could use the panel freely.

## Impact
Any unauthenticated user who reads the application's client-side code can discover and use this admin panel, including performing destructive actions like deleting a user.

## Remediation
- Never use client-side logic (JavaScript conditions, hidden elements) as a security control; it can always be read and bypassed by the user.
- Enforce authentication and role-based authorization checks on the server for every request to a sensitive endpoint.
- Avoid embedding sensitive paths or logic in client-side code at all, since anything sent to the browser can be read by the user.

## Takeaways
- Always inspect a page's full JavaScript source, including inline `<script>` blocks, as a standard recon step, not only external JS files.
- A condition like `if (isAdmin)` in client-side code only affects what renders; it provides no actual protection.
- "Unpredictable" does not mean secure. A URL is often still discoverable through the application's own code.
