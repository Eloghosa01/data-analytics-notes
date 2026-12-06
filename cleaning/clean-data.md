# Cleaning

```sql
-- NULL handling
COALESCE(phone, 'unknown')
NULLIF(denominator, 0)           -- avoids divide-by-zero

-- Casting
CAST(price AS DECIMAL(10,2))
price::numeric                   -- Postgres shorthand

-- Strings
LOWER(TRIM(email))
SUBSTRING(name, 1, 10)
REPLACE(city, '_', ' ')

-- Dedupe: keep the latest row per customer
SELECT * FROM (
  SELECT *,
    ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY updated_at DESC) AS rn
  FROM customers_raw
) t
WHERE rn = 1;
```

## Remember
- Normalize text (`LOWER`, `TRIM`) before joining or comparing.
- `NULL = NULL` is not true; use `IS NULL`.
- Find duplicates: `GROUP BY key HAVING COUNT(*) > 1`.
