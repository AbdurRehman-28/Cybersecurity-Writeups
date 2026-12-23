# SQL injection UNION attack, retrieving multiple values in a single column

**OWASP 2025 category:** A05 Injection
**Tools:** Burp Suite (Repeater)

## Goal
Retrieve both usernames and passwords from the `users` table despite having only one column position available for displaying text, by concatenating both values into a single string.

## Vulnerable endpoint
```
GET /filter?category=<value>
```

## Steps
1. Captured the category filter request.
2. Confirmed via `Gifts' UNION SELECT NULL,'abc'--` that the query returns 2 columns, with column 2 being the text-compatible, displayed one.
3. Since only one of the two columns could usefully display text, concatenated `username` and `password` together into a single string, separated by `~`, and placed that combined value into column 2.
4. Confirmed the database used Oracle-style syntax (the `||` concatenation operator), based on it succeeding.

## Payload
```
GET /filter?category=Gifts' UNION SELECT NULL,username || '~' || password FROM users--
```

## Result
The response included rows like `administrator~erwnv7yj9nz8kfkhc7m9` and `wiener~mur1n5hnao6lhajfjg1w`, each a single concatenated string combining a username and its password. Splitting at the `~` separator revealed the administrator's credentials, which were used to log in and solve the lab.

## Why it works
Even with only one usable text column, multiple values can still be extracted together by concatenating them into a single string before they're selected. The database's string concatenation operator (`||` on Oracle/PostgreSQL, `CONCAT()` on MySQL, `+` on Microsoft SQL Server) combines two column values into one, with a chosen separator character marking where one value ends and the next begins. Since the database treats this as a single computed string value, it fits into exactly one display column, bypassing the column-count limitation entirely.

## Impact
A single-column limitation does not meaningfully restrict a UNION attack; any number of values can still be extracted by concatenating them, so even highly limited, single-text-column applications are not protected from a full data dump via SQL injection.

## Remediation
- Use parameterized queries so that injected SQL (including UNION clauses and concatenation operators) is never interpreted as part of the query structure.

## Takeaways
- A single usable text column is not a meaningful obstacle to a UNION attack, since multiple fields can be concatenated into one string with a separator and later split apart.
- Database-specific concatenation syntax (`||`, `CONCAT()`, `+`) needs to be tried/identified when the exact database engine isn't already known.
