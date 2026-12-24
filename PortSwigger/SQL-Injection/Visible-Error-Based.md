# Visible error-based SQL injection

**OWASP 2025 category:** A05 Injection
**Tools:** Burp Suite (Repeater)

## Goal
Leak the administrator's password directly through a database error message's text, using a type-conversion error.

## Vulnerable endpoint
```
Cookie: TrackingId=<value>
```

## Steps
1. Injected a single quote `' ` into `TrackingId`; the response disclosed the full underlying SQL query, including the cookie value, confirming verbose errors are shown.
2. Tested `AND CAST((SELECT 1) AS int)--`, getting a different error ("AND condition must be a boolean expression"), confirming the cast syntax itself is valid but needs a comparison.
3. Tested `AND 1=CAST((SELECT 1) AS int)--`, which produced no error, confirming the query is valid again with this structure.
4. Attempted to cast a real column (`SELECT username FROM users`) to an integer; this caused a different error: "query returned more than one row," since the subquery wasn't limited to a single row.
5. Added `LIMIT 1` to the subquery, producing the real payoff: the error message itself leaked the actual data, since attempting to cast a non-numeric string to an integer causes the database to include that string's value directly in the error text:
   ```
   ERROR: invalid input syntax for type integer: "administrator"
   ```
6. Repeated the same technique against the `password` column to leak the administrator's actual password.

## Payload
```
Cookie: TrackingId=xyz' AND 1=CAST((SELECT password FROM users LIMIT 1) AS int)--
```

## Result
The error message directly contained the administrator's password in plain text (e.g., `ERROR: invalid input syntax for type integer: "<password>"`), extracted in a single request, with no character-by-character guessing needed. Logging in with the leaked credentials solved the lab.

## Why it works
Attempting to `CAST` a non-numeric string value to an integer type causes a type-conversion error, and the database includes the actual offending value directly in its error message to help developers debug the failure. Since the application displays this verbose, unfiltered database error directly in its response, any data selected inside the `CAST` expression gets printed as plain text in the error, regardless of whether the application ever intended to show query results at all. This is dramatically faster than conditional blind techniques (conditional responses, conditional errors, time delays), since the full value is extracted in one request instead of being inferred one character at a time.

## Impact
Verbose, unfiltered database error messages can leak any data an attacker can reach via a subquery, in a single request per value, making this one of the fastest and most severe forms of SQL injection when present, since extraction speed is not limited by needing to test individual characters.

## Remediation
- Use parameterized queries so injected SQL (including type-casting expressions) is never possible.
- Never display raw, verbose database error messages to end users in production; log detailed errors server-side only, and show generic error messages to the client.

## Takeaways
- A type-conversion error (casting a string to an incompatible type like `int`) is a reliable, cross-database technique for forcing the database to embed real data directly into an error message.
- This technique is dramatically faster than any blind extraction method, since it leaks the full value in one request rather than requiring per-character inference.
- Building up the payload incrementally (confirm cast syntax → confirm boolean comparison → handle "multiple rows" error → finally leak data) is a reliable, methodical way to develop an error-based payload when the exact syntax isn't known upfront.
