# Reflected XSS into HTML context with nothing encoded

**OWASP 2025 category:** A05 Injection
**Tools:** Browser, Burp Suite (Proxy)

## Goal
Inject a basic XSS payload into the search feature to trigger an `alert(1)` popup, confirming the reflected input is rendered as executable HTML with no encoding.

## Vulnerable endpoint
```
GET /?search=<value>
```

## Steps
1. Found the blog's search box and entered `<script>alert(1)</script>` directly as the search term.
2. Submitted the search, which sent the payload as a URL-encoded GET parameter.
3. The browser rendered the response, and the `alert(1)` popup appeared, confirming the script executed.

## Payload
```
GET /?search=%3Cscript%3Ealert%281%29%3C%2Fscript%3E
```

## Result
The response's HTML included the payload completely unencoded:
```html
<h1>0 search results for '<script>alert(1)</script>'</h1>
```
Since the angle brackets were never converted to their HTML-encoded equivalents (`&lt;`, `&gt;`), the browser interpreted this as a real `<script>` tag and executed it, popping up the alert and confirming the lab was solved.

## Why it works
The application takes the `search` parameter directly from the request and inserts it into the HTML response (inside an `<h1>` heading showing the search term) with absolutely no output encoding. Since special HTML characters like `<` and `>` are passed through unchanged, an injected `<script>` tag is interpreted by the browser as real markup rather than as plain text, causing the enclosed JavaScript to execute. This is the simplest possible form of reflected XSS, no filter, no encoding, no bypass technique needed.

## Impact
An attacker can execute arbitrary JavaScript in a victim's browser by sending them a crafted link containing this payload. In a real attack, this could steal session cookies, log keystrokes, or perform actions as the victim, rather than just showing a harmless `alert(1)`.

## Remediation
- HTML-encode all user-controlled output before inserting it into an HTML response (`<` becomes `&lt;`, `>` becomes `&gt;`, etc.), so injected tags render as visible text rather than executable markup.
- Use a templating engine that encodes output by default, rather than manually concatenating user input into HTML.
- Implement a Content Security Policy (CSP) as a defense-in-depth measure.

## Takeaways
- Reflected XSS is confirmed by checking whether your exact payload appears unencoded in the response (raw `<` and `>`) versus encoded (`&lt;`/`&gt;`); only the unencoded case executes as real code in the browser.
- This is the baseline, undefended case; most real-world applications will have at least partial encoding or filtering, which the later labs in this topic build up to bypassing.
