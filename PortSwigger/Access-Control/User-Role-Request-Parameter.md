# User role controlled by request parameter

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater), browser

## Goal
Access the admin panel at `/admin` and use it to delete the user "carlos", without being an admin.

## Vulnerable endpoint
```
GET /admin
```

## Steps
1. Logged in as a normal user and navigated to `/admin`. The page displayed a message saying only admins can access it.
2. Sent that request to Repeater.
3. In the request, found a cookie: `Cookie: Admin=false; session=...`
4. Changed the cookie value from `Admin=false` to `Admin=true` and sent the request again.
5. The admin panel loaded, and the delete link for "carlos" was used to remove the user.

## Payload
```
GET /admin HTTP/2
Cookie: Admin=true; session=KveAv4g6gv55NhldYeJpKVLmDyka7uVb
```

## Result
Changing the `Admin` cookie value to `true` granted full access to the admin panel, confirming the lab was solved.

## Why it works
The server trusts a value sent by the client (the `Admin` cookie) to decide whether the current user is an admin. Since cookies are stored and sent by the browser, which is under the user's own control, the user can read and change this value before the request reaches the server. The server never independently verifies the user's actual role (for example, by looking it up in its own database based on the logged-in session); it simply believes whatever the cookie says, which allows any user to grant themselves admin access just by editing a cookie.

## Impact
Any logged-in user can escalate to admin privileges with no more effort than editing one cookie value, then perform any action the admin panel allows, including deleting other users.

## Remediation
- Never let the client state its own privilege level. The server must determine a user's role independently, by looking it up server-side (e.g., in a database, tied to the authenticated session) rather than reading it from a cookie, header, or parameter supplied by the browser.
- Treat all client-supplied input, including cookies, as untrusted, since the user fully controls what their browser sends.
- Re-verify authorization server-side on every sensitive request, rather than relying on a value set once at login.

## Takeaways
- Always inspect cookies, not just URL parameters, when looking for access control weaknesses. Anything sent by the client is a potential tampering point.
- A role, permission level, or similar security-relevant value should never be trusted if it originates from the client; the server must be the sole source of truth for authorization decisions.
- This is a vertical privilege escalation: a normal user gained admin-level functionality.
