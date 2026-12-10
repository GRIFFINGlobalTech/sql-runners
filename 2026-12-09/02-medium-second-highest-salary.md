# Second Highest Salary

| Field      | Value |
|------------|-------|
| Date       | 2026-12-09 |
| Difficulty | Medium |
| Link       | [LeetCode](https://leetcode.com/problems/second-highest-salary/) |
| Dialect    | MySQL |
| Status     | Passed |

## Problem

Table: `Employee(id, salary)`. Find the second highest distinct salary. If there is no second highest salary, return `NULL`. Output column: `SecondHighestSalary`.

## Intuition

The second highest salary is the biggest salary that is smaller than the highest one. So find the top salary with a subquery, keep only salaries below it, and take the `MAX` of what is left.

The `NULL` rule comes for free: if everyone earns the same, no rows pass the `WHERE`, and `MAX` over zero rows returns `NULL` (one row), not an empty result.

## Solution walkthrough

1. `(SELECT MAX(salary) FROM Employee)` finds the highest salary.
2. `WHERE salary < (...)` removes every row at that top salary, so duplicates of the top salary don't matter.
3. `MAX(salary)` on what is left gives the second highest.
4. Alias it `SecondHighestSalary`.

## SQL

```sql
SELECT 
    MAX(salary) AS SecondHighestSalary
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

## Notes

- Same question as the Day 20 DataLemur one, solved there with `LIMIT 1 OFFSET 1`. The LeetCode version insists on `NULL` when there is no answer, which `LIMIT/OFFSET` alone does not give (it returns no rows). The `MAX` version handles it naturally.
- This trick only works for the 2nd highest. For the Nth, see Nth Highest Salary (03).
