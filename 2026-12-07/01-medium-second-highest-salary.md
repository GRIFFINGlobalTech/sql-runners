# Second Highest Salary

| Field      | Value |
|------------|-------|
| Date       | 2026-12-07 |
| Difficulty | Medium |
| Link       | [DataLemur](https://datalemur.com/questions/sql-second-highest-salary) |
| Dialect    | PostgreSQL |
| Status     | Passed |

## Problem

Table: `employee(employee_id, name, salary, department_id, manager_id)`. Find the second highest salary in the company. If several employees share the top salary, the second highest is the next different salary below it. Output `second_highest_salary`.

## Intuition

Sort the distinct salaries from high to low, skip the first one, and take the next one. `DISTINCT` matters: without it, two people on the top salary would make the "second row" the top salary again.

## Solution walkthrough

1. `SELECT DISTINCT salary` removes duplicate salaries, so each salary level appears once.
2. `ORDER BY salary DESC` puts the highest salary first.
3. `OFFSET 1` skips the highest salary.
4. `LIMIT 1` returns only the next one, which is the second highest.

## SQL

```sql
SELECT DISTINCT salary AS second_highest_salary
FROM employee
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

## Notes

- If there is only one distinct salary, this returns no rows. To return `NULL` instead, wrap it in a scalar subquery: `SELECT (SELECT DISTINCT salary FROM employee ORDER BY salary DESC LIMIT 1 OFFSET 1) AS second_highest_salary;`
- Another way: `SELECT MAX(salary) FROM employee WHERE salary < (SELECT MAX(salary) FROM employee);`
- For the Nth highest, `DENSE_RANK()` scales better (see Top Three Salaries).
