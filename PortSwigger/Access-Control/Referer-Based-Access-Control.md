# Referer-based access control

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater)

## Goal
Promote the normal user "wiener" to administrator by exploiting access control based on the `Referer` header.

## Vulnerable endpoint
```
GET /admin-roles?username=<user>&action=upgrade
```

## Steps
1. Logged in as admin (`administrator:admin`) to observe the role-upgrade flow and note that the admin panel's main page enforces proper access control, but sub-actions behave differently.
2. Logged in as the normal user (`wiener:peter`).
3. Sent a request to upgrade "wiener" to admin, including a `Referer` header pointing to `/admin`:
   ```
   GET /admin-roles?username=wiener&action=upgrade HTTP/2
   Referer: https://<lab-host>/admin
   ```
4. The request succeeded with `302 Found`.
5. To confirm the Referer header specifically was responsible, resent the identical request with the `Referer` header removed. This time the server responded `401 Unauthorized`, proving the check depends on the Referer header's value.

## Payload
```
GET /admin-roles?username=wiener&action=upgrade HTTP/2
Host: <lab-host>
Cookie: session=<wiener's session>
Referer: https://<lab-host>/admin
```

## Result
With the forged `Referer` header present, the request succeeded and wiener's account was promoted to administrator. Without it, the same request returned `401 Unauthorized`, confirming the access control was based entirely on this header.

## Why it works
The application checks whether the `Referer` header contains `/admin` before allowing this sensitive action, instead of properly verifying the user's role server-side. The `Referer` header is sent by the browser but is fully controlled by the client making the request; it can be freely set to any value in a tool like Burp. Since an attacker can simply supply the expected value, this header provides no real security and was never a valid way to prove where a request originated.

## Impact
Any authenticated user can perform privileged actions, including self-promotion to administrator, simply by setting a `Referer` header to the expected value, with no need to possess any special permission or follow the legitimate flow.

## Remediation
- Never base access control decisions on the `Referer` header, or any other client-supplied header, since all of them can be freely set or omitted by the client.
- Enforce authorization server-side based on the authenticated user's actual role, verified independently of any request header.

## Takeaways
- The `Referer` header is attacker-controlled and must never be trusted as a security control, no matter how reasonable it seems to use it to detect "where a request came from."
- Confirm a suspected mechanism by testing both with and without the suspected control (here, with and without the header) to get clear proof, rather than assuming based on a single successful request.
