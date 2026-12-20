# SSRF (Server-Side Request Forgery)

SSRF lets an attacker make the server itself send a request to a destination the attacker chooses, rather than one the application intended. Unlike CSRF (which abuses the victim's browser), SSRF abuses the server's own ability to make outbound requests, often letting the attacker reach internal systems that aren't normally accessible from outside the network.

**OWASP 2025 category:** A01 Broken Access Control

## How it works

1. An application feature takes a user-supplied URL or hostname and has the server fetch it (e.g., "preview this link," "check stock at this URL," "import this file from a URL").
2. Instead of supplying an external URL, the attacker supplies an internal address (e.g., `http://localhost/admin`, `http://169.254.169.254/` for cloud metadata, or an internal-only hostname/IP).
3. The server, trusting the input, makes the request on the attacker's behalf, since the request genuinely originates from inside the trusted network.
4. The response (or its effects) may be returned to the attacker, or the request itself may trigger an action (e.g., hitting an internal, unauthenticated admin API).

## Two core attack scenarios

- **Connecting to internal-only services:** the attacker points the vulnerable feature at an internal address (an admin panel, an internal API, a cloud metadata endpoint). These systems are normally unreachable from outside the network, so they often have weak or no authentication, assuming only trusted internal traffic can reach them.
- **Connecting to an arbitrary external, attacker-controlled system:** the attacker points the vulnerable feature at their own server instead. If the application's HTTP client automatically attaches sensitive headers (e.g., internal API keys, authorization tokens) to its outbound requests regardless of destination, those credentials get sent straight to the attacker's server and can be captured there.

## Impact

- Unauthorized access to internal data or functionality (the most common Academy lab scenario).
- Leaking sensitive credentials when the server is redirected to an attacker-controlled external destination.
- In some situations, arbitrary command execution, but only as a consequence of SSRF reaching a separately vulnerable internal service (e.g., an unauthenticated internal panel, or an internal service vulnerable to deserialization/command injection); SSRF itself does not cause code execution directly.
- Onward attacks against third-party systems, with the vulnerable organization's server IP as the apparent source, which can mislead attribution or damage that organization's reputation/IP standing.

## Common defenses and how they can fail

- **Blocklisting** (blocking known-bad hosts like `localhost`, `127.0.0.1`, internal IP ranges): can often be bypassed with alternative representations of the same address (e.g., `0.0.0.0`, decimal/octal IP encoding, DNS rebinding, redirects).
- **Allowlisting** (only permitting specific expected domains): can fail if the parsing of the URL is naive and can be tricked (e.g., via open redirects, or malformed URLs that are interpreted differently by the validator vs. the actual request library).

## Labs

| # | Lab | Write-up |
|---|-----|----------|
| 1 | Basic SSRF against the local server | [Write-up](./Basic-SSRF-Local-Server.md) |
| 2 | Basic SSRF against another back-end system | [Write-up](./Basic-SSRF-Backend-System.md) |
| 3 | SSRF with blacklist-based input filter | [Write-up](./Blacklist-Based-Filter-Bypass.md) |
| 4 | SSRF with filter bypass via open redirection vulnerability | [Write-up](./Open-Redirect-Filter-Bypass.md) |
| 5 | Blind SSRF with out-of-band detection | Coming soon |
| 6 | SSRF with whitelist-based input filter | [Write-up](./Whitelist-Based-Filter-Bypass.md) |
