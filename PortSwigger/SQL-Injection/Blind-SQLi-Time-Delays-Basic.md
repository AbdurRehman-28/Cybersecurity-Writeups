# Blind SQL injection with time delays

**OWASP 2025 category:** A05 Injection
**Tools:** Burp Suite (Repeater)

## Goal
Trigger a 10-second response delay via SQL injection, confirming the time-delay technique works, as the first step before full data extraction.

## Vulnerable endpoint
```
Cookie: TrackingId=<value>
```

## Steps
1. Captured the request containing the `TrackingId` cookie and sent it to Repeater.
2. Injected a payload using the `||` concatenation operator (PostgreSQL/Oracle syntax) combined with `pg_sleep(10)`, forcing the database to pause for 10 seconds while evaluating the injected expression.

## Payload
```
Cookie: TrackingId=xyz'||pg_sleep(10)--
```

## Result
The response took approximately 10 seconds to return, confirming the injected `pg_sleep(10)` executed successfully and the lab was solved.

## Why it works
The database executes the injected query synchronously as part of processing the cookie value, meaning any delay introduced by the injected SQL directly delays the application's response. `pg_sleep(10)` is a PostgreSQL function that pauses execution for the specified number of seconds; concatenating it onto the injection point using `||` causes the database to evaluate (and therefore execute) the sleep function as part of the query, with no visible data or error needed to confirm success, the delay itself is the proof.

## Impact
Confirms that time-based blind SQL injection is viable against this endpoint, serving as the foundation for full data extraction techniques (as demonstrated in the related "time delays and information retrieval" lab), where the same delay mechanism is wrapped in conditional logic to extract real data character by character.

## Remediation
- Use parameterized queries so that injected SQL (including concatenated function calls) is never possible.
- Enforce a maximum query execution timeout at the database level to limit the practicality of time-based extraction even if injection exists.

## Takeaways
- Confirming a basic, unconditional time delay first (before adding `CASE WHEN` logic) is a useful sanity check that the injection point and delay function both work, before building a more complex conditional extraction payload on top.
- `pg_sleep()` is PostgreSQL-specific; MySQL uses `SLEEP()`, and Microsoft SQL Server uses `WAITFOR DELAY '0:0:10'`, the right function depends on the fingerprinted database type.
