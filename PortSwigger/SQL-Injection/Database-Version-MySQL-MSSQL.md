# SQL injection attack, querying the database type and version on MySQL and Microsoft

**OWASP 2025 category:** A05 Injection
**Tools:** Burp Suite (Repeater)

## Goal
Display the database version string, confirming the backend is MySQL (or Microsoft SQL Server, which shares the same `@@version` syntax).

## Vulnerable endpoint
```
GET /filter?category=<value>
```

## Steps
1. Captured the category filter request.
2. Confirmed the column count and text compatibility for this lab instance using `Gifts' UNION SELECT 'qwe','dfg'#`, which succeeded with 2 columns, both accepting text.
3. Used `#` instead of `--` as the comment marker, since MySQL's `--` requires a trailing space to be recognized as a comment, while `#` works unconditionally; this choice itself was a soft signal pointing toward MySQL.
4. Queried `@@version`, a built-in variable shared by both MySQL and Microsoft SQL Server that returns the database engine's version string, placing it in position 2 alongside `NULL` in position 1.

## Payload
```
GET /filter?category=Gifts' UNION SELECT NULL,@@version#
```

## Result
The response displayed the version string:
```
8.0.42-0ubuntu0.20.04.1
```
Confirming the lab was solved and the backend is MySQL 8.0.42.

## Why it works
MySQL and Microsoft SQL Server both expose a built-in system variable, `@@version`, that returns the database engine's version string. Since the injection point allows an arbitrary `UNION SELECT`, it can retrieve this variable directly, revealing the exact database type and version. Unlike Oracle's `v$version` (a system view requiring a `FROM` clause), `@@version` is referenced directly as a variable, no `FROM dual`-style table needed, which is itself a syntax difference that can help distinguish MySQL/MSSQL from Oracle during testing.

## Impact
Knowing the exact database type and version helps an attacker tailor further attacks and confirms assumptions needed for subsequent injection techniques, such as which comment syntax and functions will be available.

## Remediation
- Use parameterized queries so that injected SQL (including access to system variables like `@@version`) is never possible.
- Restrict the database account used by the application from having unnecessary permissions.

## Takeaways
- `@@version` is the standard way to fingerprint MySQL and Microsoft SQL Server; distinguishing between the two specifically usually requires a different technique (such as a database-specific function only one of them supports), since both return a version string via the same syntax.
- The required comment syntax (`#` vs `-- ` with a space vs `--` with no space) can itself be a useful, quick signal about which database is in use, before even querying version info directly.
