# Joins

| Join | Keeps |
|---|---|
| INNER JOIN | only rows matching in both tables |
| LEFT JOIN | all left rows, NULL where no match on the right |
| RIGHT JOIN | mirror of LEFT (usually just swap table order) |
| FULL OUTER JOIN | all rows from both sides |

```sql
-- Orders with customer names
SELECT o.order_id, o.order_date, c.customer_name
FROM orders o
LEFT JOIN customers c
  ON o.customer_id = c.customer_id;

-- Customers who never ordered
SELECT c.customer_id, c.customer_name
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

## Remember
- Check the grain: if the right table has several rows per key, the join multiplies rows and inflates SUMs.
- Compare `COUNT(*)` before and after a join.
- On a LEFT JOIN, put right-table filters in `ON`, not `WHERE`, or it turns into an INNER JOIN.
