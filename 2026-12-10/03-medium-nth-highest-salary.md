# Nth Highest Salary

| Field      | Value |
|------------|-------|
| Date       | 2026-12-10 |
| Difficulty | Medium |
| Link       | [LeetCode](https://leetcode.com/problems/nth-highest-salary/) |
| Dialect    | MySQL |
| Status     | Failed |

## Problem

Table: `Employee(id, salary)`. Write a function `getNthHighestSalary(N)` that returns the Nth highest distinct salary. If there is no Nth highest salary, return `NULL`.

## Intuition

Give every distinct salary a rank from the top: highest = 1, next = 2, and so on. Equal salaries must share a rank and must not leave gaps, which is what `DENSE_RANK()` does. Then the answer is simply the salary whose rank is `N`.

If no salary has rank `N` (N is too big, zero or negative), the scalar subquery finds nothing and the function returns `NULL`, which is what the question wants.

## Solution walkthrough

1. Inner query: `DENSE_RANK() OVER (ORDER BY salary DESC)` ranks each salary, ties sharing a rank.
2. Outer query: keep the row(s) where `rnk = N`.
3. `DISTINCT` collapses ties into one value, so the `RETURN` gets a single number.
4. No match means `NULL`.

## SQL (corrected solution)

```sql
CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
BEGIN
  RETURN (
      SELECT DISTINCT salary
      FROM (
          SELECT 
              salary,
              DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
          FROM Employee
      ) ranked
      WHERE rnk = N
  );
END
```

## Notes

> **Correction:** the first attempt below did not pass. Status stays **Failed** to keep an honest record of the attempt.

First attempt:

```sql
CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
BEGIN
  SET N = N - 1;
  RETURN (
      SELECT DISTINCT salary
      FROM Employee
      ORDER BY salary DESC
      LIMIT 1 OFFSET N
  );
END
```

**Why it can fail:** the logic is right for normal values of N. The weak spot is `OFFSET N`. If the grader calls the function with `N = 0` (or a negative N), then after `SET N = N - 1` the offset is negative, and MySQL throws an error instead of returning `NULL`. The `DENSE_RANK` version never uses `OFFSET`, so a bad N just matches no rank and returns `NULL`. Also check the language dropdown is set to **MySQL**: this function syntax is MySQL-only.

- `LIMIT` and `OFFSET` in MySQL only take numbers or variables, not expressions like `N - 1`. That is why the first attempt needed `SET N = N - 1` first.
- Same `DENSE_RANK` pattern as Top Three Salaries (Day 16 / Day 20).
