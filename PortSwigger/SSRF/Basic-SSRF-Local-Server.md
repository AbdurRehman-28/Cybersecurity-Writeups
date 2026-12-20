# Basic SSRF against the local server

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater)

## Goal
Access the admin interface, which is normally only available to administrators or to requests originating from the server itself (loopback), by exploiting SSRF in the stock-check feature.

## Vulnerable endpoint
```
POST /product/stock
```

## Steps
1. Browsed a product page and captured the "check stock" request, which includes a `stockApi` parameter pointing to an internal stock-checking service:
   ```
   stockApi=http://stock.weliketoshop.net:8080/product/stock/check?productId=3&storeId=1
   ```
2. Sent the request to Repeater and changed the `stockApi` value to `http://localhost/admin`. The response initially showed: "Admin interface only available if logged in as an administrator, or if requested from loopback."
3. Resent the request with the exact same value, `stockApi=http://localhost/admin`, through Repeater (not through the browser), and this time the admin panel content was returned in the response.
4. Changed the value to `http://localhost/admin/delete?username=carlos` to perform the delete action directly through the SSRF.

## Payload
```
stockApi=http://localhost/admin/delete?username=carlos
```

## Result
The server made the request to its own loopback address on the attacker's behalf, and the admin delete action executed, confirming the lab was solved.

## Why it works
The admin interface trusts any request that appears to originate from the server's own loopback address (`localhost`/`127.0.0.1`), assuming only the server itself (or a legitimately authenticated admin) could ever reach it this way. The stock-check feature takes a user-supplied URL and has the server fetch it directly, with no restriction on what host that URL can point to. By supplying `http://localhost/admin` as the `stockApi` value, the request to the admin interface is made by the server itself, satisfying the loopback trust check, even though the actual instruction to do so came from an external, unauthenticated attacker.

Note: the admin panel appeared to vanish when testing through the browser normally, but worked when sent via Repeater. This is because the browser's own request to view the page is a separate request from the one the server makes via the SSRF; only the request made by the server (triggered via Repeater, replaying the exact stock-check request) actually originates from loopback. Viewing the response in Burp (rather than relying on the browser to render a follow-up request) is what let the admin panel content be seen correctly.

## Impact
An attacker can access and use admin-only functionality (including destructive actions like deleting a user) with no authentication at all, by abusing the server's trust in its own loopback address.

## Remediation
- Do not grant elevated trust based solely on an IP address or hostname (such as loopback) that can be spoofed or triggered via application functionality controlled by untrusted input.
- Restrict outbound requests the server makes on behalf of user input to an allowlist of legitimate, external destinations the feature actually needs, rather than allowing arbitrary URLs/hosts.
- Enforce proper authentication/authorization checks on sensitive admin functionality regardless of the apparent source of the request.

## Takeaways
- Features that take a URL and have the server fetch it (stock checkers, URL previews, webhook configuration, file imports) are prime candidates for SSRF testing; always try pointing them at `localhost`, `127.0.0.1`, and internal hostnames.
- "Trusted" based on network origin (like loopback) is a weak form of access control if any application feature can be abused to make the server issue requests to itself.
