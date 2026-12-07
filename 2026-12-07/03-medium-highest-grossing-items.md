# Highest-Grossing Items

| Field      | Value |
|------------|-------|
| Date       | 2026-12-07 |
| Difficulty | Medium |
| Link       | [DataLemur](https://datalemur.com/questions/sql-highest-grossing) |
| Dialect    | PostgreSQL |
| Status     | Failed |

## Problem

Table: `product_spend(category, product, user_id, spend, transaction_date)`. For 2022, find the top two highest-grossing products in each category. Output `category`, `product` and `total_spend`.

## Intuition

This is "top N per group" again, but the value to rank is a total, not a single row. First add up the spend for each product with `GROUP BY category, product`, then rank those totals within each category. A window function can rank an aggregate directly: `RANK() OVER (PARTITION BY category ORDER BY SUM(spend) DESC)`. This works because window functions run after `GROUP BY`.

## Solution walkthrough

1. `WHERE EXTRACT(YEAR FROM transaction_date) = 2022` keeps only 2022 transactions.
2. `GROUP BY category, product` with `SUM(spend)` gives each product's total spend.
3. `RANK() OVER (PARTITION BY category ORDER BY SUM(spend) DESC)` ranks those totals within each category, highest = 1.
4. Do all of this in a CTE, then keep `ranking <= 2` in the outer query.
5. Sort by category, then rank.

## SQL (corrected solution)

```sql
WITH ranked_spending AS (
  SELECT 
    category,
    product,
    SUM(spend) AS total_spend,
    RANK() OVER (
      PARTITION BY category 
      ORDER BY SUM(spend) DESC
    ) AS ranking
  FROM product_spend
  WHERE EXTRACT(YEAR FROM transaction_date) = 2022
  GROUP BY category, product
)
SELECT 
  category,
  product,
  total_spend
FROM ranked_spending
WHERE ranking <= 2
ORDER BY category, ranking;
```

## Notes

> **Correction:** the first attempt did not pass. The query above passed on the second attempt. Status stays **Failed** to keep an honest record of the attempt.

**Why it works:** SQL runs `WHERE`, then `GROUP BY`, then window functions. So by the time `RANK()` runs, `SUM(spend)` already exists for each product and can go in the window's `ORDER BY`. The rank still can't be filtered in the same query, which is why the `ranking <= 2` filter goes in the outer query.

- `RANK` vs `DENSE_RANK` only matters if two products tie on total spend. Here the totals are unique, so either one works.
- Same CTE-then-filter pattern as Top Three Salaries (02) and the Day 13 Histogram of Tweets fix.
