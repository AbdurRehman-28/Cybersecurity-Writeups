# Method-based access control can be circumvented

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater)

## Goal
Upgrade a normal user's own account to admin, even though the role-upgrade endpoint is restricted to admins.

## Vulnerable endpoint
```
POST /admin-roles
```

## Steps
1. Logged in with the admin-provided credentials and explored the admin panel to see how upgrading a user's role works.
2. Upgraded "carlos" to admin as a test, intercepting the request to see its format:
   ```
   POST /admin-roles HTTP/2
   Content-Type: application/x-www-form-urlencoded

   username=carlos&action=upgrade
   ```
3. Logged in as a normal user and tried sending the same `POST` request with my own username. The server responded "unauthorized," confirming the `POST` method is checked for authorization.
4. Converted the request from `POST` to `GET`, moving the parameters into the query string:
   ```
   GET /admin-roles?username=wiener&action=upgrade HTTP/2
   ```
5. The response still showed a 302 / "unauthorized"-style response, but checking the account afterward confirmed it had actually been upgraded to admin.

## Payload
```
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <lab-host>
Cookie: session=...
```

## Result
Despite the response appearing to indicate the request was unauthorized, the role change was actually applied, and the account became an administrator.

## Why it works
The access control check is only applied to the `POST` method on this endpoint, not to other HTTP methods carrying the same parameters. The application still processes the underlying action (the role upgrade) regardless of which method was used to reach it, so switching to `GET` bypasses the authorization check entirely while the action still executes. This highlights that the check was tied to the method, not to the actual operation being performed.

## Impact
Any user can bypass method-restricted access control by resending the same parameters through a different HTTP method, allowing full privilege escalation to admin with no further technique required.

## Remediation
- Enforce access control checks on the action/endpoint logic itself, independent of which HTTP method was used to invoke it.
- Do not rely on checks implemented only for a specific method; verify authorization at the point the operation is actually performed, before any state change happens.
- Do not trust a misleading response (such as "unauthorized") as proof that an action did not execute; always verify actual application state after testing a bypass.

## Takeaways
- Always test whether an access-controlled action can be reached via a different HTTP method than the one normally used.
- A response that looks like a rejection does not guarantee the action was blocked; confirm the actual result, not just the stated response.
