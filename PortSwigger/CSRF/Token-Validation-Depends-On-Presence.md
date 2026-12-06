# CSRF where token validation depends on token being present

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite, PortSwigger exploit server

## Goal
Bypass CSRF token validation by omitting the token parameter entirely from the forged request.

## Vulnerable endpoint
```
POST /my-account/change-email
```

## Steps
1. Logged in and observed the legitimate "change email" request, which includes both an `email` and a `csrf` parameter:
   ```
   email=test2%40rest.com&csrf=n5CxbGk9prr7mre2qEmomxApSQjnMMcC
   ```
2. Built a forged HTML form targeting the same endpoint, but omitted the `csrf` field entirely, sending only `email`.
3. Hosted the exploit on the exploit server and delivered it to the victim.

## Payload
```html
<form method="POST" action="https://<lab-host>/my-account/change-email">
    <input type="hidden" name="email" value="test3@test.com">
</form>
<script>
    document.forms[0].submit();
</script>
```

## Result
When the victim's browser loaded the exploit page, the form submitted with no `csrf` parameter at all, and the server still processed the email change, confirming the lab was solved.

## Why it works
The server's CSRF validation logic only runs its check **if** a `csrf` parameter is present in the request. If the parameter is missing entirely, rather than present with an invalid value, the validation is skipped altogether, and the request is processed as if no protection applied. This is a classic "fail open" implementation mistake: the check should enforce "the token must be present and correct," but it actually only enforces "if present, it must be correct," leaving an attacker free to simply not send the parameter at all.

## Impact
An attacker can fully bypass CSRF protection by crafting a request that omits the token parameter, achieving the same impact as if no CSRF defense existed.

## Remediation
- Validate that the CSRF token parameter is present on every protected request, and reject the request immediately if it is missing, rather than only checking its correctness when it happens to be supplied.
- Design server-side validation logic to "fail closed" (reject by default unless proven valid) rather than "fail open" (accept by default unless proven invalid).

## Takeaways
- Whenever a protection is implemented as a conditional check ("if token present, then validate it"), test what happens when the expected field is removed entirely, not just set to an invalid value.
- This is the same "fail open" logic flaw pattern that shows up across many access control and validation bugs: a check that only runs under a certain condition is not a real guarantee.
