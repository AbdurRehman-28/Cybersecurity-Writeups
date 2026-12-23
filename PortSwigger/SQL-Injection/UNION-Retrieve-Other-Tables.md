# SQL injection UNION attack, retrieving data from other tables

**OWASP 2025 category:** A05 Injection
**Tools:** Burp Suite (Repeater)

## Goal
Perform a UNION attack to retrieve all usernames and passwords from a separate `users` table, then use the credentials to log in as `administrator`.

## Vulnerable endpoint
```
GET /filter?category=<value>
```

## Steps
1. Captured the category filter request.
2. Combined the column-count technique (2 columns in this lab's instance) with knowledge of the target table/columns given in the lab description (`users` table, `username` and `password` columns).
3. Built a UNION attack selecting directly from `users` instead of `NULL` placeholders, since the column count and types already lined up with two text columns.
4. Sent the request and found the administrator's username and password displayed in the response.
5. Logged in using the retrieved administrator credentials.

## Payload
```
GET /filter?category=Pets' UNION SELECT username, password FROM users--
```

## Result
The response included a row showing `administrator` with its password (`ua94vqlysg31bz6w9jty`), retrieved directly from the `users` table. Logging in with these credentials solved the lab.

## Why it works
Once the column count and compatible data types for a UNION attack are known (established in the earlier labs in this topic), the injected `SELECT` can target any table the database user has access to, not just the one the application's original query was written for. Since `users` has no access restriction of its own at the database level, and the attacker already knows its table and column names (often discoverable, or given, as in this lab), the UNION directly returns every row from `users`, including the administrator's plaintext-stored password, through a query the application never intended to expose.

## Impact
A UNION attack can retrieve data from any table in the database, not limited to what the vulnerable query was originally designed to return, enabling full compromise of other users' sensitive data, including credentials, leading to account takeover.

## Remediation
- Use parameterized queries so that injected SQL (including UNION clauses) is never interpreted as part of the query structure.
- Apply least privilege to the database account used by the application, so it cannot read tables (like `users`) that aren't required for its own functionality, limiting the blast radius even if injection occurs.
- Never store passwords in plaintext; use a properly salted, slow hashing algorithm, so that even a full data exposure doesn't directly hand over usable credentials.

## Takeaways
- A UNION attack's real power comes once the column count/type groundwork is done: at that point, any table and column name can be substituted directly into the injected `SELECT`, pulling live data straight into the application's own response.
- Plaintext password storage turns a SQL injection into immediate, direct credential theft, rather than requiring a further cracking step.
