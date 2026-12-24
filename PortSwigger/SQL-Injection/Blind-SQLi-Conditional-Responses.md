# Blind SQL injection with conditional responses

**OWASP 2025 category:** A05 Injection
**Tools:** Burp Suite (Repeater, Intruder)

## Goal
Determine the administrator's password through blind SQL injection, where the application gives no direct data back, only a behavioral difference ("Welcome back" message present or absent) depending on whether an injected condition is true or false.

## Vulnerable endpoint
```
Cookie: TrackingId=<value>
```

## Steps
1. Confirmed the injection point: `' AND '1'='2` (false) removed the "Welcome back" message, while the baseline/true condition kept it, confirming the app's behavior visibly differs based on query truth.
2. Confirmed the `users` table exists: `' AND (SELECT 'a' FROM users LIMIT 1)='a` returned "Welcome back," confirming at least one row.
3. Confirmed an `administrator` user exists: `' AND (SELECT 'a' FROM users WHERE username='administrator')='a` returned "Welcome back."
4. Determined the password length using a binary-style length check: `LENGTH(password)>20` returned false (no "Welcome back"), while testing around that boundary confirmed the password is exactly 20 characters.
5. Built a character-extraction payload using `SUBSTRING`, testing one character at a time:
   ```
   ' AND (SELECT SUBSTRING(password,1,1) FROM users WHERE username='administrator')='a
   ```
6. Sent this to Burp Intruder, marking the final character (`a`) as the payload position, using a "Simple list" payload of `a-z` and `0-9`, with a Grep Match filter for "Welcome" to clearly identify which character produced the true condition.
7. Repeated this process for each position (1 through 20), changing `SUBSTRING(password,N,1)` each time and re-running the Intruder sweep, recording the matching character at each step.
8. Reconstructed the full password from all 20 extracted characters: `3ltzukxs2b8rmff7ppy4`.

## Payload
```
Cookie: TrackingId=xyz' AND (SELECT SUBSTRING(password,20,1) FROM users WHERE username='administrator')='a
```
(repeated with positions 1 through 20, and each letter/digit in the final position, using Intruder to automate the sweep)

## Result
Extracted the administrator's full password, `3ltzukxs2b8rmff7ppy4`, character by character, purely from the presence or absence of the "Welcome back" message, with no data ever directly returned by the application. Logged in as administrator to solve the lab.

## Why it works
The application's behavior (whether the "Welcome back" element appears) depends on the truth of a condition embedded in the SQL query behind the `TrackingId` cookie, even though no query results are ever displayed. By wrapping a single-character extraction (`SUBSTRING(password, N, 1)`) inside an equality comparison, each test becomes a yes/no question: "is this specific character at this specific position equal to X?" Repeating this for every character in the charset at every position systematically reconstructs the entire password, using only the binary true/false signal the application leaks through its conditional rendering.

## Impact
Even with zero visible data returned by the application, an attacker can fully extract sensitive data (passwords, or any other column value) one character at a time, given enough requests; this is slower than a UNION attack but equally complete in outcome, full account takeover.

## Remediation
- Use parameterized queries so that injected SQL conditions can never alter the query's logic.
- Avoid letting any application behavior (visible or structural) depend on untrusted, unvalidated input being used directly in a SQL condition.

## Takeaways
- Blind SQLi extraction follows a clear workflow: confirm the injection point → confirm the table/row exists → determine data length → extract character by character.
- Burp Intruder with a "Simple list" payload (charset) and a Grep Match filter is the practical way to automate the character-by-character sweep, rather than testing each character manually.
- Binary-style length/range checks (`>`, `<`) narrow down numeric values (like password length) far faster than testing exact values one at a time.
