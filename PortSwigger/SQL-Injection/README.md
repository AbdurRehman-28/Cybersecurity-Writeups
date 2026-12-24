# SQL Injection

SQL injection (SQLi) lets an attacker interfere with the queries an application makes to its database. Because the attacker can manipulate the query itself, they may be able to read data they shouldn't have access to (other users' data, or anything else the application's database account can see), and in many cases modify or delete data outright, causing lasting damage to the application's content or behavior. In more severe cases, SQLi can be escalated to compromise the underlying server or other back-end systems, or used to cause denial of service.

**OWASP 2025 category:** A05 Injection

## Impact

A successful attack can expose highly sensitive data: passwords, payment details, personal information. SQLi has been behind many major real-world data breaches, leading to regulatory fines and reputational damage, and in some cases gives an attacker a long-term, hard-to-detect foothold in an organization's systems.

## How it works

A vulnerable query is typically built like:
```
SELECT * FROM products WHERE category = 'USER_INPUT'
```
If the application just concatenates user input into this string, an attacker can supply input that changes the query's logic, for example:
```
' OR 1=1--
```
producing:
```
SELECT * FROM products WHERE category = '' OR 1=1--'
```
`1=1` is always true, and `--` is SQL's comment marker, so everything after it is ignored, this returns all rows regardless of the intended filter.

## Where SQLi can occur

Most SQLi happens in the `WHERE` clause of a `SELECT` statement, but it isn't limited to that. Other common locations include:
- `UPDATE` statements, in the updated values or the `WHERE` clause
- `INSERT` statements, in the inserted values
- `SELECT` statements, in the table or column name itself
- `SELECT` statements, in an `ORDER BY` clause

## How to detect it manually

A systematic set of tests against every entry point, looking for errors or behavioral differences:
- A single quote `'`, watching for errors or anomalies
- SQL syntax that evaluates back to the original value vs. a different value, comparing responses
- Boolean conditions (`OR 1=1` vs `OR 1=2`), comparing responses
- Payloads designed to trigger a time delay, comparing response times
- OAST/out-of-band payloads designed to trigger a DNS or HTTP callback, monitored externally

## Common techniques

- **Retrieving hidden data:** modifying a query (e.g., commenting out a trailing condition like `AND released = 1`) to return rows the application didn't intend to show.
- **Subverting application logic:** changing a query's conditions to interfere with how the app behaves (e.g., bypassing a login check).
- **UNION attacks:** combining the results of an injected `SELECT` with the original query's results, to retrieve data from other tables.
- **Blind SQLi (boolean-based):** no data is returned directly, but the application's response differs depending on whether an injected condition is true or false, letting data be extracted one bit/character at a time.
- **Blind SQLi (time-based):** using a database function that delays the response (e.g., `SLEEP()`) when a condition is true, inferring data from response timing rather than content.
- **Out-of-band SQLi:** triggering a DNS lookup or HTTP request from the database server to exfiltrate data via a side channel, used when neither the response content nor timing reveals anything.
- **Error-based SQLi:** deliberately causing a database error that leaks information in the error message.

## Remediation

Parameterized queries (prepared statements) are the main defense, since they keep user input as pure data, never as part of the SQL command structure itself:
```
PreparedStatement statement = connection.prepareStatement("SELECT * FROM products WHERE category = ?");
statement.setString(1, input);
ResultSet resultSet = statement.executeQuery();
```
This works for untrusted input used as a *value* (in a `WHERE` clause, or values in an `INSERT`/`UPDATE`). It does **not** work for untrusted input used as a table name, column name, or in an `ORDER BY` clause, those need a different approach, such as validating the input against an allowlist of permitted values, or restructuring the logic to avoid the issue entirely.

For parameterization to actually work, the query string must always be a hard-coded constant, never built from any variable data. Deciding case-by-case which inputs are "safe enough" to concatenate directly is risky, since it's easy to misjudge where data originated, or for a later code change to introduce untrusted input into something previously assumed safe.

## Labs

| # | Lab | Write-up |
|---|-----|----------|
| 1 | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data | [Write-up](./SQL-injection-vulnerability-in-WHERE-clause.md) |
| 2 | SQL injection vulnerability allowing login bypass | [Write-up](./SQL-injection-vulnerability-allowing-login-bypass.md) |
| 3 | SQL injection UNION attack, determining the number of columns returned by the query | [Write-up](./UNION-Determine-Column-Count.md) |
| 4 | SQL injection UNION attack, finding a column containing text | [Write-up](./UNION-Finding-Text-Column.md) |
| 5 | SQL injection UNION attack, retrieving data from other tables | [Write-up](./UNION-Retrieve-Other-Tables.md) |
| 6 | SQL injection UNION attack, retrieving multiple values in a single column | [Write-up](./UNION-Multiple-Values-Single-Column.md) |
| 7 | SQL injection attack, querying the database type and version on Oracle | [Write-up](./Database-Version-Oracle.md) |
| 8 | SQL injection attack, querying the database type and version on MySQL and Microsoft | [Write-up](./Database-Version-MySQL-MSSQL.md) |
| 9 | SQL injection attack, listing the database contents on non-Oracle databases | [Write-up](./Listing-Database-Contents-Non-Oracle.md) |
| 10 | SQL injection attack, listing the database contents on Oracle | [Write-up](./Listing-Database-Contents-Oracle.md) |
| 11 | Blind SQL injection with conditional responses | [Write-up](./Blind-SQLi-Conditional-Responses.md) |
| 12 | Blind SQL injection with conditional errors | [Write-up](./Blind-SQLi-Conditional-Errors.md) |
| 13 | Visible error-based SQL injection | [Write-up](./Visible-Error-Based.md) |
| 14 | Blind SQL injection with time delays | [Write-up](./Blind-SQLi-Time-Delays-Basic.md) |
| 15 | Blind SQL injection with time delays and information retrieval | [Write-up](./Blind-SQLi-Time-Delays-Extraction.md) |
| 16 | Blind SQL injection with out-of-band interaction | Coming soon |
| 17 | Blind SQL injection with out-of-band data exfiltration | Coming soon |
| 18 | SQL injection with filter bypass via XML encoding | [Write-up](./WAF-Bypass-XML-Encoding.md) |
