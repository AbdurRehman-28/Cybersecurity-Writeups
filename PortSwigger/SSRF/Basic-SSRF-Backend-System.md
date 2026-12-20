# Basic SSRF against another back-end system

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater, Intruder)

## Goal
Access an internal admin interface on a separate back-end system (not the local server itself) by exploiting SSRF, and use it to delete the user "carlos".

## Vulnerable endpoint
```
POST /product/stock
```

## Steps
1. Captured the stock-check request, which includes a `stockApi` parameter pointing to an internal stock service:
   ```
   stockApi=http://stock.weliketoshop.net:8080/product/stock/check?productId=3&storeId=1
   ```
2. Since the backend admin interface is on a separate internal machine (not `localhost` this time), needed to discover its private IP address within the internal network range `192.168.0.0/24`.
3. Sent the request to Intruder, marked the last octet of the IP as the payload position (`192.168.0.§1§:8080/admin`), and configured a numeric payload sweep.
4. Due to Burp Community Edition's throttling, also tested candidate IPs manually in Repeater to speed up discovery.
5. Found that `192.168.0.220:8080/admin` returned the admin interface content (distinguishable by response length/status from the other, non-existent addresses in the range).
6. Used the discovered address to perform the delete action against the target user.

## Payload
```
stockApi=http://192.168.0.220:8080/admin?username=carlos
```

## Result
The request succeeded and the admin interface accepted the delete action for "carlos", confirming the lab was solved.

## Why it works
The public-facing application server sits on the same internal network as other back-end systems, which are assigned private, non-routable IP addresses (like `192.168.0.0/24`) that are not reachable from the public internet. These back-end systems are often protected purely by network topology (the assumption that only internal traffic can ever reach them), so they frequently have weak or no authentication of their own. The stock-check feature allows a user-supplied URL to be fetched by the server with no restriction, so an attacker can direct the server to make a request to any address on its internal network, including ones the attacker could never reach directly themselves, and the application server does the reaching on the attacker's behalf.

## Impact
An attacker can access and use any unauthenticated internal admin functionality on systems that are otherwise completely unreachable from outside the network, by using the public-facing application server as a relay into that internal network.

## Remediation
- Restrict outbound requests made via user-supplied input to an allowlist of legitimate destinations the feature actually needs (e.g., only the real stock-checking service), rather than allowing arbitrary hosts/IPs.
- Apply proper authentication to internal back-end systems regardless of network position; never assume network segmentation alone is sufficient protection.
- Segment the application server's own network access so it cannot reach arbitrary internal hosts/ports unless explicitly required for its function.

## Takeaways
- SSRF can be used to scan and map an internal network from the outside, discovering internal systems that would otherwise be completely invisible to an external attacker.
- Private/internal IP ranges (e.g., `192.168.0.0/24`, `10.0.0.0/8`) are common targets to sweep once SSRF is confirmed against a known address like `localhost`.
- Burp Community Edition's Intruder throttling makes large automated sweeps slow; manually testing a handful of likely/common addresses in Repeater first can save significant time under a deadline.
