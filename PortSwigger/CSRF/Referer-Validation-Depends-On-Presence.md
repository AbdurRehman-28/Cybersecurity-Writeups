# CSRF where Referer validation depends on header being present

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite, PortSwigger exploit server

## Goal
Bypass Referer-based CSRF validation by making the victim's browser omit the Referer header entirely.

## Vulnerable endpoint
```
POST /my-account/change-email
```

## Steps
1. Logged in and captured the change-email request. Confirmed there was no CSRF token present, only Referer-based validation.
2. Sent the request to Repeater and removed the `Referer` header entirely before sending. The request succeeded, and the email was genuinely changed, confirming the server only validates the Referer when it is present.
3. Built an exploit page using the `<meta name="referrer" content="no-referrer">` tag, which instructs the browser not to send a Referer header for any requests triggered from that page.
4. Hosted the exploit on the exploit server and delivered it to the victim.

## Payload
```html
<meta name="referrer" content="no-referrer">
<form method="POST" action="https://<lab-host>/my-account/change-email">
    <input type="hidden" name="email" value="attacker@evil.com">
</form>
<script>
    document.forms[0].submit();
</script>
```

## Result
When the victim's browser loaded the exploit page, the form submitted with no Referer header attached, and the server processed the request without any validation check, changing the victim's email and confirming the lab was solved.

## Why it works
The server's Referer validation logic only runs its check if a Referer header is present in the request; if the header is missing entirely, the check is skipped and the request is processed as if no validation existed at all. This is the same "fail open" implementation mistake seen in an earlier CSRF lab with token presence: the developer only coded the case "if present, validate," and never added the equally necessary "if missing, reject." The `no-referrer` meta tag is a standard, intentional browser feature (for privacy purposes) that lets any page instruct the browser to omit the Referer header on outgoing requests, which an attacker can repurpose here to bypass the validation.

## Impact
An attacker can fully bypass Referer-based CSRF protection simply by adding one meta tag to their exploit page, achieving the same impact as if no CSRF defense existed at all.

## Remediation
- Reject any protected request that is missing the Referer header entirely, rather than only validating it when present.
- Prefer CSRF tokens as the primary defense, since Referer validation is inherently weaker and depends on a header that is not guaranteed to always be sent (for legitimate privacy reasons, not just attacker manipulation).

## Takeaways
- Any "if present, then validate" security check should be tested by omitting the field/header entirely, not just supplying an invalid value. This "fail open" pattern recurs across different mechanisms (tokens, headers, cookies).
- The `no-referrer` meta tag is a simple, standard, one-line technique to strip the Referer header from an exploit page's requests.
