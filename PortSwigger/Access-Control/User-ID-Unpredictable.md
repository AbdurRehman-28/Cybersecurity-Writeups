# User ID controlled by request parameter, with unpredictable user IDs

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy), browser

## Goal
Find carlos's GUID (an unguessable identifier) and use it to access his account page and obtain his API key.

## Vulnerable endpoint
```
GET /my-account?id=<GUID>
```

## Steps
1. Logged in with the given credentials (`wiener:peter`).
2. Browsed the application's blog feature and found a post authored by "carlos."
3. Clicked the author link, which navigated to a page containing carlos's GUID in the URL, leaking his identifier through an unrelated feature.
4. Took that GUID and used it as the `id` parameter on the account page: `/my-account?id=669a2561-7c7c-4ac2-b77c-364fd24ee510`.
5. The page returned carlos's account details, including his API key.

## Payload
```
GET /my-account?id=669a2561-7c7c-4ac2-b77c-364fd24ee510 HTTP/2
Host: <lab-host>
Cookie: session=...
```

## Result
The server returned carlos's account page using his GUID, exposing his API key, confirming the lab was solved.

## Why it works
Using a GUID instead of a simple numeric or predictable ID makes the identifier impossible to guess directly, which raises the bar compared to the previous lab. However, the application still performs no ownership check: it trusts whatever `id` value is supplied and returns that account's data regardless of who is logged in. The vulnerability isn't fixed by making IDs unpredictable; it's only mitigated, since the identifier can still be leaked elsewhere in the application. Here, the blog feature exposed another user's GUID through an author link, a part of the app the developer likely didn't consider security-sensitive.

## Impact
Any user who discovers another user's GUID, through any feature that leaks it, can view that user's full account data, including sensitive values like API keys. Unpredictability alone does not prevent horizontal privilege escalation if the identifier is exposed anywhere else in the application.

## Remediation
- Do not treat an unguessable identifier as sufficient access control on its own; still verify server-side that the requested resource belongs to the authenticated user.
- Audit all parts of the application that might inadvertently expose another user's identifiers (author bylines, activity feeds, shared links, etc.).
- Apply the same ownership check used elsewhere in the app consistently to every endpoint that accepts a user identifier.

## Takeaways
- An unpredictable ID (GUID, UUID) reduces the risk of brute-forcing but does not eliminate IDOR; the identifier can still leak through another feature.
- When testing for IDOR with non-sequential IDs, look across the whole application for places that might reveal another user's ID indirectly, not just the vulnerable endpoint itself.
