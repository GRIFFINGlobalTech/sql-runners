# Duplicate Emails

| Field      | Value |
|------------|-------|
| Date       | 2026-12-15 |
| Difficulty | Easy |
| Link       | [LeetCode](https://leetcode.com/problems/duplicate-emails/) |
| Dialect    | MySQL |
| Status     | Passed |

## Problem

Table: `Person(id, email)`. Report every email that appears more than once. Return the result as a column named `Email`.

## Intuition

"Appears more than once" is a count per email. `GROUP BY email` puts all rows with the same email into one group, and `HAVING COUNT(email) > 1` keeps only the groups with more than one row. `WHERE` cannot be used here because it filters rows before grouping, and the count only exists after grouping.

## Solution walkthrough

1. `GROUP BY email` makes one group per distinct email.
2. `COUNT(email)` counts the rows in each group.
3. `HAVING COUNT(email) > 1` keeps only the duplicated emails.
4. Each group returns one row, so every duplicate email is listed once.

## SQL

```sql
SELECT 
    email AS Email
FROM 
    Person
GROUP BY 
    email
HAVING 
    COUNT(email) > 1;
```

## Notes

- `WHERE` filters rows, `HAVING` filters groups. `HAVING` is the place for any condition on `COUNT`, `SUM`, `AVG` and so on.
