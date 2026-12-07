# Top Three Salaries

| Field      | Value |
|------------|-------|
| Date       | 2026-12-07 |
| Difficulty | Medium |
| Link       | [DataLemur](https://datalemur.com/questions/sql-top-three-salaries) |
| Dialect    | PostgreSQL |
| Status     | Passed |

> Repeat: first solved on [Day 16 (2026-11-16)](../2026-11-16/04-medium-top-three-salaries.md). Solved again today.

## Problem

Tables: `employee(employee_id, name, salary, department_id, manager_id)` and `department(department_id, department_name)`. Find the employees with the top three salaries in each department. Employees who share a salary count as the same level, so a department can return more than three people. Output `department_name`, `name` and `salary`, sorted by department name, then salary descending, then name.

## Intuition

To get the top N in each group, use a ranking window function partitioned by the group. Ties must share a level and the next level must not be skipped, so `DENSE_RANK` is the one to use.

## Solution walkthrough

1. Join `employee` to `department` to get each employee's department name.
2. `DENSE_RANK() OVER (PARTITION BY e.department_id ORDER BY e.salary DESC)` ranks salaries within each department (1, 2, 2, 3 when there is a tie).
3. Compute the rank in a CTE, because a `WHERE` clause can't filter on a window function in the same query.
4. Keep rows with `salary_rank <= 3` and sort them.

## SQL

```sql
WITH ranked_employees AS (
  SELECT 
    d.department_name,
    e.name,
    e.salary,
    DENSE_RANK() OVER (
      PARTITION BY e.department_id 
      ORDER BY e.salary DESC
    ) AS salary_rank
  FROM employee e
  INNER JOIN department d 
    ON e.department_id = d.department_id
)
SELECT 
  department_name,
  name,
  salary
FROM ranked_employees
WHERE salary_rank <= 3
ORDER BY 
  department_name ASC, 
  salary DESC, 
  name ASC;
```

## Notes

- Same query as Day 16.
- Second Highest Salary (01 today) is the company-wide, N = 2 version of this problem. With `DENSE_RANK`, it would be `WHERE salary_rank = 2` and no `PARTITION BY`.
