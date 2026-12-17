# SQL Injection in WHERE Clause (Hidden Data Retrieval)

## Summary
A SQL injection vulnerability exists in the `GET /filter` endpoint's `category` parameter, allowing an attacker to alter query logic and inspect returned product records.

## Target & Parameter
- **Endpoint:** `GET /filter`
- **Parameter:** `category`

## Steps to Reproduce
1. Capture a category request in Burp Suite Proxy (`GET /filter?category=Lifestyle HTTP/2`), send it to **Repeater**, and turn **Intercept** off.
2. Modify the `category` parameter value to `' OR 1=1--` and click **Send**.
3. Inspect the `200 OK` HTML response and observe product tiles returned across the query result (`<section class="container-list-tiles">`).

## Impact
Modifying query conditions in a `WHERE` clause can bypass intended filtering rules (such as category or release restrictions) and expose unauthorized database records.

## Remediation
Use **parameterized queries (prepared statements)** on the server side so user input is bound strictly as data and cannot alter the SQL query structure.
