# CSRF where token is not tied to user session

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite, PortSwigger exploit server, two browser sessions

## Goal
Exploit a CSRF token that is valid but not properly tied to a specific user's session, allowing a token from one account to be reused against another.

## Vulnerable endpoint
```
POST /my-account/change-email
```

## Steps
1. Logged into one account and captured its CSRF token from the change-email form, without logging out (logging out would invalidate or regenerate the token).
2. Opened a separate browser and logged into a second account (the victim account, in this case my own second session acting as the victim).
3. Built a forged HTML form targeting the change-email endpoint, using the **first account's CSRF token** as the `csrf` value.
4. Hosted the exploit on the exploit server and delivered it to the victim session.

## Payload
```html
<form method="POST" action="https://<lab-host>/my-account/change-email">
    <input type="hidden" name="email" value="helm@gift.com">
    <input type="hidden" name="csrf" value="p6aURhKF2hVxsQv7vdNSgg8ABnUqqN3p">
</form>
<script>
    document.forms[0].submit();
</script>
```

## Result
The victim's email was changed, even though the CSRF token used belonged to a different account's session, confirming the lab was solved.

## Why it works
The server validates that the submitted CSRF token is a token it has previously issued, but it does not check that the token belongs to the specific session making the request. All valid tokens are checked against a single, shared pool rather than being tied individually to the session that was issued one. This means an attacker can obtain a valid token from any account, including their own, and reuse that same token in a forged request against a completely different victim's session, since the server only confirms "is this token valid," not "is this token valid for this user."

## Impact
This defeats the entire purpose of a CSRF token. The token must be unique per session to prevent an attacker from supplying their own, since an attacker always has the ability to generate a legitimate token for their own account and reuse it against anyone else.

## Remediation
- Generate CSRF tokens per-session, and store the association between a token and the specific session it was issued to.
- When validating a submitted token, check both that the token is valid and that it matches the token issued to the current request's session, rejecting the request if they don't match.

## Takeaways
- A CSRF token being "random" and "unpredictable" is not sufficient; it must also be bound to the specific session it was issued for.
- This is a common and realistic implementation flaw: generating tokens correctly but validating them against a global pool instead of a per-session mapping.
