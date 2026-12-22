# SQL injection UNION attack, determining the number of columns returned by the query

**OWASP 2025 category:** A05 Injection
**Tools:** Burp Suite (Repeater)

## Goal
Determine the number of columns returned by the original SQL query, as the first step toward building a working UNION attack.

## Vulnerable endpoint
```
GET /filter?category=<value>
```

## Steps
1. Captured the category filter request and sent it to Repeater.
2. Tried `Gifts' UNION SELECT NULL--`, which errored (query mismatch — too few columns).
3. Tried `Gifts' UNION SELECT NULL,NULL--`, which also errored.
4. Tried `Gifts' UNION SELECT NULL,NULL,NULL--`, which succeeded, confirming the original query returns exactly 3 columns.

## Payload
```
GET /filter?category=Gifts' UNION SELECT NULL,NULL,NULL--
```

## Result
The request returned a normal page (no error), with an additional blank row appended to the results, confirming the UNION succeeded with 3 columns and the lab was solved.

## Why it works
A `UNION SELECT` must return exactly the same number of columns as the original query, or the database rejects it with an error. By incrementing the number of `NULL` values in the injected `SELECT` one at a time, starting from 1, the exact point where the query stops erroring and starts succeeding reveals the original query's column count. `NULL` is used because it is compatible with virtually any data type, so this step can isolate the column *count* without needing to know each column's data type yet.

## Impact
Knowing the exact column count is a necessary first step before a UNION attack can be used to extract real data from other tables, since any mismatch in column count causes the entire injected query to fail.

## Remediation
- Use parameterized queries (prepared statements) so that injected SQL syntax like `UNION SELECT` is never interpreted as part of the query structure.

## Takeaways
- `UNION SELECT NULL`, incrementing the number of NULLs, is a reliable way to find a query's column count from the "finds where it succeeds" direction.
- The alternative `ORDER BY` incrementing technique finds the same answer from the opposite direction, by finding where it starts failing instead.
