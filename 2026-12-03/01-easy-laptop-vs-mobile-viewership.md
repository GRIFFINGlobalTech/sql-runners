# Laptop vs. Mobile Viewership

| Field      | Value |
|------------|-------|
| Date       | 2026-12-03 |
| Difficulty | Easy |
| Link       | [DataLemur](https://datalemur.com/questions/laptop-mobile-viewership) |
| Dialect    | PostgreSQL |
| Status     | Passed |

## Problem

Table: `viewership(user_id, device_type, view_time)`. `device_type` is `'laptop'`, `'tablet'` or `'phone'`. Count the total views on laptops and the total views on mobile, where mobile means tablet and phone together. Return both totals in one row.

## Intuition

Both totals come from the same table but need different filters. A `WHERE` can only apply one filter to the whole query, so each total gets its own condition inside a `CASE`. Every row becomes a 1 or a 0, and adding them up gives the count.

## Solution walkthrough

1. First `CASE`: give a row 1 if `device_type` is `'laptop'`, otherwise 0. `SUM` adds the 1s, which is the laptop count.
2. Second `CASE`: give a row 1 if `device_type` is `'tablet'` or `'phone'`, otherwise 0. `SUM` gives the mobile count.
3. No `GROUP BY`, so the whole table collapses into one row with two columns.

## SQL

```sql
SELECT
  SUM(CASE WHEN device_type = 'laptop' THEN 1 ELSE 0 END) AS laptop_reviews,
  SUM(CASE WHEN device_type IN ('tablet', 'phone') THEN 1 ELSE 0 END) AS mobile_views
FROM viewership;
```

## Notes

- `GROUP BY device_type` would give one row per device instead of two columns, and tablet and phone would still be separate.
- PostgreSQL also has `COUNT(*) FILTER (WHERE device_type = 'laptop')`, which does the same thing.
- With `COUNT` instead of `SUM`, leave out the `ELSE 0`. `COUNT` counts every non-NULL value, so the 0s would be counted too.
