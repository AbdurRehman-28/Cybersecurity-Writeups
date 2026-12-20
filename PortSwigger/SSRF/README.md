# SSRF (Server-Side Request Forgery)

SSRF lets an attacker make the server itself send a request to a destination the attacker chooses, rather than one the application intended. Unlike CSRF (which abuses the victim's browser), SSRF abuses the server's own ability to make outbound requests, often letting the attacker reach internal systems that aren't normally accessible from outside the network.

**OWASP 2025 category:** A01 Broken Access Control

## How it works

1. An application feature takes a user-supplied URL or hostname and has the server fetch it (e.g., "preview this link," "check stock at this URL," "import this file from a URL").
2. Instead of supplying an external URL, the attacker supplies an internal address (e.g., `http://localhost/admin`, `http://169.254.169.254/` for cloud metadata, or an internal-only hostname/IP).
3. The server, trusting the input, makes the request on the attacker's behalf, since the request genuinely originates from inside the trusted network.
4. The response (or its effects) may be returned to the attacker, or the request itself may trigger an action (e.g., hitting an internal, unauthenticated admin API).

## Why it's dangerous

- Internal networks often have far weaker (or no) access control, assuming only trusted internal services can reach them.
- Cloud environments often expose sensitive metadata (credentials, instance information) via an internal-only URL that is normally unreachable from the public internet, but is reachable from the server itself.
- SSRF can be used to port-scan an internal network, read internal-only files/services, or chain into further attacks.

## Common defenses and how they can fail

- **Blocklisting** (blocking known-bad hosts like `localhost`, `127.0.0.1`, internal IP ranges): can often be bypassed with alternative representations of the same address (e.g., `0.0.0.0`, decimal/octal IP encoding, DNS rebinding, redirects).
- **Allowlisting** (only permitting specific expected domains): can fail if the parsing of the URL is naive and can be tricked (e.g., via open redirects, or malformed URLs that are interpreted differently by the validator vs. the actual request library).

## Labs

| # | Lab | Write-up |
|---|-----|----------|
| 1 | Basic SSRF against the local server | Coming soon |
| 2 | Basic SSRF against another back-end system | Coming soon |
| 3 | SSRF with blacklist-based input filter | Coming soon |
| 4 | SSRF with filter bypass via open redirection vulnerability | Coming soon |
| 5 | Blind SSRF with out-of-band detection | Coming soon |
| 6 | SSRF with whitelist-based input filter | Coming soon |
