# Basics: SELECT, WHERE, ORDER BY, LIMIT

Order as written: SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT.
Order the database runs it: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.

```sql
SELECT order_id, customer_id, order_date, total_amount
FROM orders
WHERE order_date >= '2026-01-01'
  AND total_amount > 0
ORDER BY total_amount DESC
LIMIT 100;
```

## Remember
- `WHERE` filters rows, `HAVING` filters groups.
- `IN (...)`, `BETWEEN a AND b` (inclusive), `LIKE 'abc%'` for patterns.
- Avoid `SELECT *` on large tables; pick the columns you need.
- Use aliases (`AS`) for readability.
