# Occupations

| Field      | Value |
|------------|-------|
| Date       | 2026-12-08 |
| Difficulty | Medium |
| Link       | [HackerRank](https://www.hackerrank.com/challenges/occupations/problem) |
| Dialect    | MySQL |
| Status     | Passed |

> Repeat: failed on [Day 1 (2026-10-13)](../2026-10-13/04-medium-occupations.md), retaken with user variables on [Day 9 (2026-10-26)](../2026-10-26/02-medium-occupations.md). Solved today with `ROW_NUMBER()`.

## Problem

Pivot the `Occupation` column in `OCCUPATIONS(Name, Occupation)` so that each name sits under its occupation, sorted alphabetically. Output four columns in this order: **Doctor, Professor, Singer, Actor**. Print `NULL` when an occupation has no more names.

## Intuition

To pivot, the four columns need a shared row key. The 1st doctor, 1st professor, 1st singer and 1st actor must land on the same row. `ROW_NUMBER() OVER (PARTITION BY Occupation ORDER BY Name)` numbers each name within its own occupation in alphabetical order, and that number is the row key.

## Solution walkthrough

1. The subquery gives every row `rn`: 1, 2, 3 ... restarting for each occupation, in name order.
2. The outer query groups by `rn`, so row 1 holds the first name of every occupation, row 2 the second, and so on.
3. Each `CASE` keeps the name only when it belongs to that column's occupation, otherwise `NULL`.
4. `MAX()` is there because `GROUP BY` needs an aggregate. Each (rn, occupation) cell has at most one name, so `MAX` returns that name, or `NULL` when that occupation has run out.
5. `ORDER BY rn` keeps the rows in alphabetical order.

## SQL

```sql
SELECT
    MAX(CASE WHEN Occupation = 'Doctor' THEN Name END) AS Doctor,
    MAX(CASE WHEN Occupation = 'Professor' THEN Name END) AS Professor,
    MAX(CASE WHEN Occupation = 'Singer' THEN Name END) AS Singer,
    MAX(CASE WHEN Occupation = 'Actor' THEN Name END) AS Actor
FROM (
    SELECT 
        Name, 
        Occupation, 
        ROW_NUMBER() OVER (PARTITION BY Occupation ORDER BY Name ASC) AS rn
    FROM OCCUPATIONS
) AS RankedOccupations
GROUP BY rn
ORDER BY rn;
```

## Notes

- This is the same approach as the Day 1 corrected solution, now passed on the first submit.
- Day 9 got the same result with `@` counters. `ROW_NUMBER()` is shorter and works on MySQL 8+.
