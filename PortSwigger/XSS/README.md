# Cross-Site Scripting (XSS)

XSS lets an attacker inject malicious JavaScript into a page that other users view, so the script runs in the victim's browser, in the context of the vulnerable site. Unlike SQLi (which targets the database), XSS targets the browser, letting an attacker steal cookies/session tokens, perform actions as the victim, deface the page, or redirect them elsewhere.

**OWASP 2025 category:** A05 Injection

## Types of XSS

- **Reflected XSS:** the malicious script comes from the current HTTP request (e.g., a URL parameter) and is reflected back in the immediate response, with no storage. Requires tricking a victim into clicking a crafted link.

  **Example:** a search page shows `You searched for: <search term>`. If the app builds this as:
  ~~~
  https://insecure-website.com/search?term=<script>alert(1)</script>
  ~~~
  and the response includes `You searched for: <script>alert(1)</script>` with no encoding, the script executes the moment the victim loads that URL. The attacker sends the victim this crafted link (email, chat message), and it only fires for whoever clicks it, nothing is saved on the server.

- **Stored XSS:** the malicious script is saved by the application (e.g., in a comment, profile field) and served to other users later, whenever they view the affected page. More dangerous since it doesn't require a crafted link, any visitor is affected.

  **Example:** a blog's comment box lets a user submit:
  ~~~html
  <script>alert(document.cookie)</script>
  ~~~
  If the app stores this comment as-is and later renders it on the post's page for every visitor, the script runs automatically for anyone who simply views that blog post, no link-clicking or social engineering needed at all.

- **DOM-based XSS:** the vulnerability exists entirely in client-side JavaScript; the payload never necessarily reaches the server, it's processed and inserted into the page purely by the browser's own JavaScript (e.g., reading `location.hash` and writing it to the page without sanitization).

  **Example:** a page's own JavaScript contains:
  ~~~javascript
  document.getElementById("welcome").innerHTML = "Welcome, " + location.search.split("=")[1];
  ~~~
  If the attacker sends:
  ~~~
  https://insecure-website.com/?name=<img src=x onerror=alert(1)>
  ~~~
  the browser's own script reads `location.search` and writes it directly into the page via `innerHTML`, with no server involvement at all in processing that value, the vulnerability lives entirely in the client-side code.

## Basic payload

~~~html
<script>alert(1)</script>
~~~
`alert(1)` is the standard, harmless proof-of-concept payload, confirming script execution without doing anything malicious. Real attacks would instead steal cookies, log keystrokes, or perform actions as the victim.

## Common filter bypass techniques

- Using different HTML tags/event handlers when `<script>` itself is blocked (e.g., `<img src=x onerror=alert(1)>`, `<svg onload=alert(1)>`).
- Breaking out of an existing HTML attribute or tag context before injecting a new one.
- Case variation, encoding, or malformed tags to bypass keyword-based filters.

## Remediation

- Encode/escape output based on the context it's inserted into (HTML body, HTML attribute, JavaScript, URL).
- Use a Content Security Policy (CSP) to restrict what scripts can execute.
- Validate and sanitize input, though output encoding is the primary, reliable defense.

## Labs

| # | Lab | Write-up |
|---|-----|----------|
| 1 | Reflected XSS into HTML context with nothing encoded | [Write-up](./Reflected-HTML-No-Encoding.md) |
| 2 | Stored XSS into HTML context with nothing encoded | Coming soon |
| 3 | DOM XSS in document.write sink using source location.search | Coming soon |
| 4 | DOM XSS in innerHTML sink using source location.search | Coming soon |
| 5 | DOM XSS in jQuery anchor href attribute sink using location.search source | Coming soon |
| 6 | DOM XSS in jQuery selector sink using a hashchange event | Coming soon |
| 7 | Reflected XSS into attribute with angle brackets HTML-encoded | Coming soon |
| 8 | Stored XSS into anchor href attribute with double quotes HTML-encoded | Coming soon |
| 9 | Reflected XSS into a JavaScript string with angle brackets HTML encoded | Coming soon |
| 10 | DOM XSS in document.write sink using source location.search inside a select element | Coming soon |
| 11 | Reflected XSS into HTML context with most tags and attributes blocked | Coming soon |
| 12 | Reflected XSS into HTML context with all tags blocked except custom ones | Coming soon |
| 13 | Reflected XSS with event handlers and href attributes blocked | Coming soon |
| 14 | Reflected XSS with some SVG markup allowed | Coming soon |
| 15 | Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped | Coming soon |
| 16 | Reflected XSS into a JavaScript string with single quote and backslash escaped | Coming soon |
| 17 | Stored XSS into onclick event with angle brackets, double quotes, single quotes, and backslash all HTML-encoded | Coming soon |
| 18 | Reflected XSS with AngularJS sandbox escape without strings | Coming soon |
| 19 | Reflected XSS with AngularJS sandbox escape and CSP | Coming soon |
| 20 | Reflected XSS protected by CSP with CSP bypass | Coming soon |
| 21 | Exploiting XSS to steal cookies | Coming soon |
| 22 | Exploiting XSS to capture passwords | Coming soon |
| 23 | Exploiting XSS to perform CSRF | Coming soon |
