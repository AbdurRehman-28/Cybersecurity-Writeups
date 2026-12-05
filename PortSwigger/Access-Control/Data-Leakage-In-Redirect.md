# User ID controlled by request parameter with data leakage in redirect

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater), browser

## Goal
Obtain carlos's API key by exploiting data leakage in the body of a redirect response.

## Vulnerable endpoint
```
GET /my-account?id=<username>
```

## Steps
1. Logged in with the given credentials (`wiener:peter`).
2. Captured the account page request and sent it to Repeater.
3. Changed the `id` parameter from `wiener` to `carlos`: `GET /my-account?id=carlos`.
4. The server responded with `302 Found` and a `Location: /login` header, which a normal browser would follow, silently redirecting away and showing nothing unusual.
5. Reading the response body directly in Burp (rather than letting the browser follow the redirect) revealed that carlos's account data, including his API key, was already present in the body of this 302 response.

## Payload
```
GET /my-account?id=carlos HTTP/2
Host: <lab-host>
Cookie: session=...
```

## Result
```
HTTP/2 302 Found
Location: /login
...
Your username is: carlos
Your API Key is: zNJU2Of1HhhjBUC7Ht24JewmHZRZV2md
```

The redirect response body contained carlos's full account page content, confirming the lab was solved.

## Why it works
The application generates the full account page content for the requested `id` before deciding that the request should actually be redirected (likely due to the same missing ownership check as the earlier labs). The redirect is sent to the browser as a 302 with a `Location` header, but the server has already included the sensitive, generated page content in the response body. A normal browser immediately follows the redirect and never shows this body to the user, hiding the leak completely in normal use. Intercepting the raw response, instead of letting the browser auto-follow the redirect, revealed the data that was never meant to be reachable.

## Impact
Sensitive data for other users is exposed in a part of the HTTP response (the redirect body) that is invisible in ordinary browser use but fully accessible to anyone intercepting the raw traffic, such as with a proxy. This can leak data undetected even when the application appears to correctly block access on the surface.

## Remediation
- Perform all authorization checks before generating any response content, so that no sensitive data is ever written into a response body that will later be discarded by a redirect.
- Ensure redirect responses contain minimal content (ideally just the redirect, with an empty or generic body) and never include data intended only for an authorized user.
- Review how the application constructs its responses when access is denied, to confirm no output occurs before the authorization decision is enforced.

## Takeaways
- Always inspect the full raw HTTP response in a proxy, including the body of redirect (3xx) responses, since browsers hide this content by auto-following redirects.
- An access control bypass does not have to return a visible "success" page; sensitive data can leak through parts of a response that are normally invisible.
