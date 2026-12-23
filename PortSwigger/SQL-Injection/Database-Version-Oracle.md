# SQL injection attack, querying the database type and version on Oracle

**OWASP 2025 category:** A05 Injection
**Tools:** Burp Suite (Repeater)

## Goal
Display the database version string, confirming the backend is Oracle.

## Vulnerable endpoint
```
GET /filter?category=<value>
```

## Steps
1. Captured the category filter request.
2. Confirmed the column count for this lab instance using `' UNION SELECT 'abc','def' FROM dual--`, which succeeded, confirming 2 columns. (Oracle requires a `FROM` clause even for literal-only selects, hence `FROM dual`, a built-in one-row dummy table Oracle provides for exactly this purpose.)
3. Queried Oracle's built-in `v$version` system view, which exposes the database's version information, placing the `banner` column (the human-readable version string) in position 1, and `NULL` as a required placeholder in position 2 to satisfy the column count.

## Payload
```
GET /filter?category=Gifts' UNION SELECT banner,NULL FROM v$version--
```

## Result
The response displayed multiple rows of version information:
```
NLSRTL Version 11.2.0.2.0 - Production
Oracle Database 11g Express Edition Release 11.2.0.2.0 - 64bit Production
PL/SQL Release 11.2.0.2.0 - Production
```
Confirming the lab was solved and the backend is Oracle Database 11g Express Edition.

## Why it works
Oracle provides a built-in system view, `v$version`, containing metadata about the database software itself, independent of any application-specific tables. Since the injection point allows an arbitrary `UNION SELECT`, it can query this internal system view instead of application data, revealing the exact database type and version. The `NULL` in the second position is purely structural padding, required because the UNION must return the same number of columns as the original query, even though no real data is needed there.

## Impact
Knowing the exact database type and version helps an attacker tailor further attacks (known vulnerabilities specific to that version, database-specific syntax for subsequent injection techniques), and confirms assumptions needed for techniques like the concatenation operator used in earlier labs.

## Remediation
- Use parameterized queries so that injected SQL (including access to system views like `v$version`) is never possible.
- Restrict the database account used by the application from having permission to query system/metadata views it doesn't need for its normal function.

## Takeaways
- Every major database has its own built-in system view/table for version info (`v$version` on Oracle, `@@version` on MySQL/MSSQL, `version()` on PostgreSQL); querying these is the standard way to fingerprint the database once a UNION point is confirmed.
- Oracle's requirement for a `FROM` clause even on literal-only selects (hence `FROM dual`) is itself a useful fingerprinting signal; other databases (MySQL, PostgreSQL) don't require this.
- `v$version` returning multiple rows (not just one) is normal, Oracle's version info is spread across several component rows (core database, PL/SQL engine, NLSRTL), not a single line.
