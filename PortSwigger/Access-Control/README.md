# Access Control | Server-Side Topic |

Access control means deciding which user can do what. It is often confused with authentication, but they are two different things.

- **Authentication** checks who a user is, usually by verifying their username and password.
- **Authorization** checks what a validated user is allowed to do, once they are logged in.

Access control vulnerabilities are authorization failures. The app may know exactly who you are, but it fails to properly check what you should be allowed to see or do.

**OWASP 2025 category:** A01 Broken Access Control

## Types of access control

- **Vertical access control:** restricts a user from reaching a higher role's functionality. A normal user must not be able to do what an admin can do.
- **Horizontal access control:** restricts a user from accessing another user's data at the same privilege level.

## Types of privilege escalation

- **Vertical privilege escalation:** when a normal user gains access to a higher role (such as admin) and can perform that role's actions.
- **Horizontal privilege escalation:** when a normal user gains access to another normal user's data.

Sometimes these combine: a user may escalate horizontally into another account, which happens to be an admin account, giving them vertical access too.

## Common causes seen in these labs

- Admin or sensitive functionality with no link in the UI, but reachable if the URL is found (hidden, not protected).
- Unpredictable or guessable URLs used as the only form of protection.
- A user's role or ID stored in something the user can control, like a cookie, hidden form field, or parameter.
- Checks applied to the URL path or HTTP method but not consistently to every way of reaching the same function.
- IDOR (Insecure Direct Object Reference): an ID in a URL or parameter points directly to a record, with no check that the record belongs to the logged-in user.
- A multi-step process where access control is only enforced on the first step, not the later ones.
- Access control based on the `Referer` header, which is sent by the browser and easy to forge.
- Static files (such as backups or exports) placed in a public location with no access control at all.

## Prevention

- Never depend on hiding or obscuring a resource as the only defense ("security through obscurity"); a URL being hard to find or guess is not real protection.
- Start from a "deny by default" position: unless a resource is meant to be public, it should require proper authorization automatically, rather than being open unless someone remembers to lock it down.
- Where possible, enforce access control through one shared, application-wide mechanism, rather than writing a separate, inconsistent check for each individual feature.
- At the code level, require developers to explicitly declare who is allowed to access each resource, defaulting to no access unless stated otherwise.
- Check that the logged-in user actually owns or is permitted to access the specific record being requested, not just that they are logged in at all.
- Apply the same checks regardless of HTTP method (GET, POST, PUT, DELETE) or how the request is phrased.
- Never trust any value the user can change (cookies, hidden fields, parameters, headers) to determine their role or which records they can access.
- Test and audit access controls regularly and thoroughly, rather than assuming they work correctly once written.

## Labs

| # | Lab | Write-up |
|---|-----|----------|
| 1 | Unprotected admin functionality | [Write-up](./Unprotected-Admin-Functionality.md) |
| 2 | Unprotected admin functionality with unpredictable URL | [Write-up](./Unprotected-Admin-Unpredictable-URL.md) |
| 3 | User role controlled by request parameter | [Write-up](./User-Role-Request-Parameter.md) |
| 4 | User role can be modified in user profile | [Write-up](./User-Role-Profile-Modification.md) |
| 5 | URL-based access control can be circumvented | [Write-up](./URL-Based-Access-Control-Bypass.md) |
| 6 | Method-based access control can be circumvented | [Write-up](./Method-Based-Access-Control-Bypass.md) |
| 7 | User ID controlled by request parameter | [Write-up](./User-ID-Request-Parameter.md) |
| 8 | User ID controlled by request parameter, with unpredictable user IDs | [Write-up](./User-ID-Unpredictable.md) |
| 9 | User ID controlled by request parameter with data leakage in redirect | [Write-up](./Data-Leakage-In-Redirect.md) |
| 10 | User ID controlled by request parameter with password disclosure | [Write-up](./Password-Disclosure-Via-IDOR.md) |
| 11 | Insecure direct object references | [Write-up](./Insecure-Direct-Object-References.md) |
| 12 | Multi-step process with no access control on one step | [Write-up](./Multi-Step-Process-No-Access-Control.md) |
| 13 | Referer-based access control | [Write-up](./Referer-Based-Access-Control.md) |
