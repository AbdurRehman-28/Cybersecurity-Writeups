# Blind SQL injection with conditional errors

**OWASP 2025 category:** A05 Injection
**Tools:** Burp Suite (Repeater, Intruder)

## Goal
Extract the administrator's password using blind SQL injection, where the application gives no visible content difference, but does return a custom error (HTTP 500) when the injected query causes a database error.

## Vulnerable endpoint
```
Cookie: TrackingId=<value>
```

## Steps
1. Confirmed the injection point: a single `'` caused an error, while `''` (escaped) resolved it.
2. Fingerprinted the database as Oracle: `'||(SELECT '' FROM dual)||'` succeeded (no error), while omitting `FROM dual` or using a fake table name errored, confirming Oracle's mandatory `FROM` clause requirement.
3. Confirmed the `users` table exists: `'||(SELECT '' FROM users WHERE ROWNUM = 1)||'` returned no error (using `ROWNUM = 1` to avoid a multi-row result breaking the concatenation).
4. Established the conditional-error mechanism using a division-by-zero trick:
   ```
   '||(SELECT CASE WHEN (1=1) THEN TO_CHAR(1/0) ELSE '' END FROM dual)||'
   ```
   True conditions triggered the error (via the division by zero); false conditions did not.
5. Confirmed the `administrator` user exists using the same technique scoped to `WHERE username='administrator'`.
6. Determined the password length using `LENGTH(password)>N`, finding it to be exactly 20 characters.
7. Built the character-extraction payload:
   ```
   '||(SELECT CASE WHEN SUBSTR(password,1,1)='a' THEN TO_CHAR(1/0) ELSE '' END FROM users WHERE username='administrator')||'
   ```
8. Sent this to Burp Intruder, marking the test character as the payload position with a "Simple list" of `a-z`/`0-9`, identifying the correct character by the HTTP **status code** column (500 = error = true condition; 200 = no error = false condition), rather than response length or content.
9. Repeated for all 20 positions, reconstructing the full password: `8d4r6bqz99fije2ycmgl`.

## Payload
```
Cookie: TrackingId=xyz'||(SELECT CASE WHEN SUBSTR(password,20,1)='a' THEN TO_CHAR(1/0) ELSE '' END FROM users WHERE username='administrator')||'
```
(repeated across positions 1-20, cycling through characters via Intruder, keyed on HTTP status code)

## Result
Extracted the administrator's full password, `8d4r6bqz99fije2ycmgl`, character by character, using only the presence or absence of an HTTP 500 error as the signal. Logged in as administrator to solve the lab.

## Why it works
A `CASE WHEN` expression evaluates one branch if a condition is true, and another if false. By making the "true" branch perform a division by zero (`TO_CHAR(1/0)`), a true condition always causes a database error, which this application surfaces as a distinct, custom error response (HTTP 500), while a false condition evaluates harmlessly and returns normally (HTTP 200). This provides a reliable true/false signal, the HTTP status code itself, even when the response body and content are otherwise identical regardless of the query's outcome.

## Impact
Even when an application gives no visible difference in response content for true vs. false conditions, a distinguishable error response (different status code, generic error page, etc.) is enough to fully extract any data reachable via a subquery, through the same character-by-character approach as other blind techniques.

## Remediation
- Use parameterized queries so injected SQL conditions can never trigger arbitrary database errors.
- Return identical, generic error responses (same status code, same content) regardless of the underlying cause of a database error, removing any distinguishable signal for conditional extraction.

## Takeaways
- Division-by-zero (`1/0`, wrapped in a type conversion like `TO_CHAR` or `CAST` where needed per database) is a standard, reliable way to force a conditional database error inside a `CASE WHEN` expression.
- HTTP status code is a useful, often-overlooked signal in Intruder results, worth checking whenever response content and length look identical across all payloads.
- This lab completes the trio of blind SQLi signal types covered in this topic: conditional response content (lab 11), conditional HTTP error/status (this lab), and response timing (labs 14-15).
