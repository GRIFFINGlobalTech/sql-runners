# Card Launch Success

| Field      | Value |
|------------|-------|
| Date       | 2026-12-17 |
| Difficulty | Medium |
| Link       | [DataLemur](https://datalemur.com/questions/card-launch-success) |
| Dialect    | PostgreSQL |
| Status     | Failed |

## Problem

Table: `monthly_cards_issued(issue_month, issue_year, card_name, issued_amount)`. For each credit card, report how many cards were issued in its launch month, which is the earliest month and year that card appears. Output `card_name` and `issued_amount`, ordered by `issued_amount` descending.

## Intuition

"First row per group" is a ranking window function: number each card's rows from earliest to latest with `ROW_NUMBER() OVER (PARTITION BY card_name ORDER BY issue_year, issue_month)`, then keep rank 1. Year must come before month in the sort, otherwise December 2020 would look earlier than January 2021.

## Solution walkthrough

1. `PARTITION BY card_name` restarts the numbering for every card.
2. `ORDER BY issue_year ASC, issue_month ASC` puts the launch month first.
3. A CTE (`ranked_launches`) holds the numbered rows, because a window function cannot be filtered in the same query's `WHERE`.
4. `WHERE month_rank = 1` keeps only the launch month of each card.
5. `ORDER BY issued_amount DESC` for the requested output order.

## SQL

```sql
WITH ranked_launches AS (
  SELECT 
    card_name,
    issued_amount,
    ROW_NUMBER() OVER (
      PARTITION BY card_name 
      ORDER BY issue_year ASC, issue_month ASC
    ) AS month_rank
  FROM monthly_cards_issued
)
SELECT 
  card_name,
  issued_amount
FROM ranked_launches
WHERE month_rank = 1
ORDER BY issued_amount DESC;
```

## Notes

> **Correction needed:** this query was marked wrong by the DataLemur grader on the first submission. The grader output was not recorded, so the exact reason is still open and the fix is not filed yet. Status stays Failed under the repo rule; when the cause is found, the heading becomes `## SQL (corrected solution)` and this note gets the real explanation.

- The logic (launch month = earliest year, then month) matches the problem, so the next step is to compare the grader's expected output against this query's output row by row.
