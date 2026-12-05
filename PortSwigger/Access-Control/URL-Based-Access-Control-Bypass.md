# URL-based access control can be circumvented

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater)

## Goal
Access `/admin` and delete the user "carlos", even though the front-end system blocks direct access to `/admin`.

## Vulnerable mechanism
Access control is enforced at the platform/front-end layer, by blocking the literal URL path `/admin`. The back-end application framework separately supports a non-standard header, `X-Original-URL`, which it uses to determine the actual URL to process, overriding the path in the request line.

## Steps
1. Requested `/admin` directly and got blocked, with a plain response suggesting a front-end system was intercepting it (not the back-end application).
2. Sent a request to Repeater, changed the request line to `GET / HTTP/2` (an unblocked path), and added the header `X-Original-URL: /abc123`. The app returned a "not found" response, confirming the back-end was processing the path from the header.
3. Changed the header value to `X-Original-URL: /admin`. The admin page loaded successfully.
4. To delete the target user, changed the request to `GET /?username=carlos HTTP/2` with the header `X-Original-URL: /admin/delete`.

## Payload
```
GET /?username=carlos HTTP/2
Host: <lab-host>
Cookie: session=...
X-Original-URL: /admin/delete
```

## Result
The server responded with `200 OK` and deleted the user "carlos", confirming the lab was solved.

## Why it works
The front-end system only blocks the literal path in the request line, `/admin`, and has no visibility into the `X-Original-URL` header. The back-end application framework, however, supports this header and uses its value as the real URL to process, overriding whatever path was in the request line. By sending an allowed path (`/`) on the surface while specifying the restricted path (`/admin/delete`) in the header, the front-end's check is satisfied on a path it never actually blocks, while the back-end acts on the path the attacker actually wants.

## Impact
An attacker can bypass front-end, platform-level access control entirely for any restricted admin or sensitive endpoint, as long as the back-end framework honors URL-override headers like `X-Original-URL` or `X-Rewrite-URL`.

## Remediation
- Do not rely on a separate front-end layer as the only access control mechanism; enforce authorization checks within the application itself, on the final, fully-resolved request.
- If URL-override headers are not required for legitimate functionality, disable support for them at the framework level.
- Ensure any system making access control decisions (front-end or back-end) is using the same, final, resolved URL that will actually be processed.

## Takeaways
- Mismatched layers (a front-end gatekeeper and a back-end that doesn't fully agree on what the "real" URL is) are a common source of access control bypasses.
- Non-standard but framework-supported headers (`X-Original-URL`, `X-Rewrite-URL`) are worth testing whenever a path appears to be blocked only at a network/platform level rather than inside the application logic.
