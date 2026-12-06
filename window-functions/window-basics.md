# Window functions

Syntax: `function() OVER (PARTITION BY ... ORDER BY ...)`. Unlike GROUP BY, rows are kept.

```sql
-- Running total of sales
SELECT order_date, daily_sales,
  SUM(daily_sales) OVER (ORDER BY order_date) AS running_total
FROM daily_sales;

-- Day-over-day change
SELECT order_date, daily_sales,
  daily_sales - LAG(daily_sales) OVER (ORDER BY order_date) AS change
FROM daily_sales;

-- Top 3 earners per department
SELECT * FROM (
  SELECT department, employee_name, salary,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
  FROM employees
) t
WHERE rnk <= 3;
```

## Remember
- `ROW_NUMBER` (always unique), `RANK` (ties share a rank, leaves gaps), `DENSE_RANK` (ties, no gaps).
- `LAG`/`LEAD` look at the previous/next row.
- You can't filter on a window function in the same query's `WHERE`; wrap it in a subquery or CTE.
