# SQL injection UNION attack, finding a column containing text

**OWASP 2025 category:** A05 Injection
**Tools:** Burp Suite (Repeater)

## Goal
Perform a UNION attack that returns an additional row containing a lab-provided random value, to identify which column is compatible with string data.

## Vulnerable endpoint
```
GET /filter?category=<value>
```

## Steps
1. Captured the category filter request (`category=Gifts`) and sent it to Repeater.
2. Tried the random value in each position with 4 columns assumed (`'X68gSX',NULL,NULL,NULL` and each other position) — all failed, since this lab instance's query has fewer columns than 4.
3. Tried with 3 columns instead, testing each position one at a time:
   - `NULL,NULL,NULL--` style tests with the value in positions 1 and 3 failed (wrong data type for those columns).
   - `Gifts' UNION SELECT NULL,'X68gSX',NULL--` succeeded, with the value appearing visibly in the response.

## Payload
```
GET /filter?category=Gifts' UNION SELECT NULL,'X68gSX',NULL--
```

## Result
The response included an additional row displaying the random value `X68gSX`, confirming both the column count (3) and that column 2 is compatible with string data and is rendered in the application's output. Lab marked as solved.

## Why it works
A UNION attack requires both the column count to match and each position's data type to be compatible with the value supplied. By systematically testing each column count and then each column position with a literal string value, the position where the string is accepted (no error) and visibly displayed in the response reveals exactly which column can be used to extract and display arbitrary string data in later stages of a UNION attack.

## Impact
Identifying a text-compatible, displayed column is a necessary step before a UNION attack can be used to extract real data (such as usernames and passwords) from other tables, since the extracted data must be placed into a column position that both accepts strings and is actually rendered on the page.

## Remediation
- Use parameterized queries so that injected SQL (including UNION clauses) is never interpreted as part of the query structure.

## Takeaways
- Testing each column position individually with a short, distinctive string value is the standard way to find which columns support and display string data.
- Different lab instances (or applications) can have different column counts; never assume a count carries over from a previous test.
