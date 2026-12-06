# Aggregations

Core functions: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `COUNT(DISTINCT x)`.

```sql
-- Monthly revenue and order counts
SELECT
  DATE_TRUNC('month', order_date) AS month,
  COUNT(*)                        AS order_count,
  COUNT(DISTINCT customer_id)     AS unique_customers,
  SUM(total_amount)               AS revenue
FROM orders
GROUP BY 1
HAVING COUNT(*) > 10
ORDER BY 1;
```

## Remember
- Every non-aggregated column in SELECT must appear in GROUP BY (`GROUP BY 1` = first column).
- `COUNT(*)` counts rows; `COUNT(col)` skips NULLs.
- `HAVING` filters after aggregation; `WHERE` filters before.
- `DATE_TRUNC` is the go-to for time series.
