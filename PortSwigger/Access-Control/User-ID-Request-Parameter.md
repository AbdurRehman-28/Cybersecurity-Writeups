# User ID controlled by request parameter

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater), browser

## Goal
Obtain the API key belonging to another user, "carlos," by exploiting a horizontal privilege escalation vulnerability.

## Vulnerable endpoint
```
GET /my-account?id=<username>
```

## Steps
1. Logged in with the given credentials (`wiener:peter`).
2. Noted that the account page URL included an `id` parameter identifying which account to display: `/my-account?id=wiener`.
3. Changed the `id` parameter value from `wiener` to `carlos` and loaded the page.
4. The page displayed carlos's account details, including his API key, with no authorization check preventing access.

## Payload
```
GET /my-account?id=carlos HTTP/2
Host: <lab-host>
Cookie: session=...
```

## Result
The server returned carlos's account page directly, exposing his API key, confirming the lab was solved.

## Why it works
The application uses a direct, user-controlled parameter (`id`) to decide whose account data to return, without checking that the `id` requested belongs to the currently authenticated user. This is a classic IDOR (Insecure Direct Object Reference): the object (another user's account) is referenced directly by an identifier the client controls, with no server-side ownership check in place.

## Impact
Any logged-in user can view any other user's account data, including sensitive information like API keys, simply by changing an identifier in the URL. This is a horizontal privilege escalation, since both accounts share the same privilege level.

## Remediation
- Never trust a client-supplied identifier to determine whose data to return.
- On every request for user-specific data, verify server-side that the requested resource belongs to the currently authenticated session, not just that *some* valid session exists.
- Prefer identifiers tied to the session itself (e.g., deriving the user from the session token) over accepting an arbitrary ID parameter for "my own" data.

## Takeaways
- Any parameter resembling an ID, username, or account reference is worth testing by substituting another user's value.
- This is the textbook IDOR pattern: changing an ID in the URL to access another user's data with no further technique required.
