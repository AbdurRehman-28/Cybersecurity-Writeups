# User ID controlled by request parameter with password disclosure

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater), browser

## Goal
Retrieve the administrator's existing password and use it to log in and delete the user "carlos".

## Vulnerable endpoint
```
GET /my-account?id=<username>
```

## Steps
1. Logged in with the given credentials (`wiener:peter`).
2. Captured the account page request, `GET /my-account?id=wiener`, and changed the `id` parameter to `administrator`.
3. The administrator's account page loaded, showing a masked password field prefilled with the current password.
4. Captured the "update password" form request, which revealed the real, unmasked password value in the request body.
5. Logged out and logged back in using the administrator's username and the retrieved password.
6. Used the admin panel to delete the user "carlos".

## Payload
```
GET /my-account?id=administrator HTTP/2
Host: <lab-host>
Cookie: session=...
```

## Result
The account page for the administrator disclosed their real password, which was successfully used to log in as admin and delete carlos, confirming the lab was solved.

## Why it works
The same horizontal access control flaw as previous labs applies: the `id` parameter is trusted without checking that it matches the logged-in user. On top of that, this application makes the problem worse by prefilling the account's actual current password into an "update password" field. Although the field is masked in the rendered page, the real password value is sent to the client in the underlying HTML/request, so intercepting the traffic reveals it in plain text. A masked input only hides data visually; it does not mean the value wasn't sent to the browser.

## Impact
Horizontal privilege escalation here leads directly to full account takeover and credential theft, since the sensitive password field is exposed as part of the leaked account data, not just account details like API keys in previous labs.

## Remediation
- Fix the underlying IDOR: verify server-side that the requested `id` matches the authenticated user before returning any account data.
- Never prefill or transmit a user's actual current password to the client, masked or not; password fields should be left blank, and checking the "current password" should be done via a separate server-side comparison, not by sending the existing value to the browser.

## Takeaways
- A masked (`type="password"`) input field only hides the value visually in the browser; the actual value can still be present in the HTML or request and is fully visible to anyone intercepting traffic with a proxy.
- The same IDOR vulnerability can have a range of impacts depending on what data the account page exposes; always check what fields are prefilled.
