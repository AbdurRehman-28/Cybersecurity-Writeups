# User role can be modified in user profile

**OWASP 2025 category:** A01 Broken Access Control
**Tools:** Burp Suite (Proxy, Repeater)

## Goal
Gain admin privileges by modifying a role field in the user profile update request.

## Vulnerable endpoint
The "update email" feature on the user profile page sends a JSON request that includes the user's full profile data, including a `roleid` field.

## Steps
1. Logged in with the given low-privilege credentials.
2. Changed the account email on the profile page, intercepting the request with Burp.
3. Sent the request to Repeater and inspected the JSON body. Found `"roleid": 1`.
4. Changed the value to `"roleid": 2` and sent the request.
5. The server accepted the change and granted administrator privileges.
6. Accessed the admin panel and deleted the target user.

## Payload
```json
{
  "email": "updated@example.com",
  "roleid": 2
}
```

## Result
The server accepted the modified `roleid` and upgraded the account to administrator, confirming the lab was solved.

## Why it works
The server has no check on which fields a user is allowed to modify in this request, and no check on whether the user is authorized to change their own role. It trusts the entire JSON body sent by the client, including a sensitive field (`roleid`) that should only ever be set by an authorized admin action, not by the user themself.

## Impact
Any user can escalate their own account to administrator by adding or modifying one field in a request they already have access to, with no additional technique required.

## Remediation
- Never trust user input for sensitive or privileged fields like role or permission level.
- User roles should only be changed server-side, through a dedicated, properly authorized action (e.g., an admin-only endpoint), never accepted as part of a general profile update request.
- Validate and allowlist which fields a given endpoint is permitted to update, rejecting or ignoring any unexpected fields like `roleid` in a profile-update request.

## Takeaways
- Always inspect the full request body, including JSON, for fields beyond what the UI form visibly shows, since extra fields may still be processed by the server.
- A field name resembling a permission or role is worth testing even when the UI gives no way to set it directly.
