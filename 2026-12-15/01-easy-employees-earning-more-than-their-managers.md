# Employees Earning More Than Their Managers

| Field      | Value |
|------------|-------|
| Date       | 2026-12-15 |
| Difficulty | Easy |
| Link       | [LeetCode](https://leetcode.com/problems/employees-earning-more-than-their-managers/) |
| Dialect    | MySQL |
| Status     | Passed |

## Problem

Table: `Employee(id, name, salary, managerId)`. `managerId` points at another row in the same table (or is `NULL`). Find the employees who earn more than their managers. Return the result as a column named `Employee`.

## Intuition

The employee and their manager live in the same table, so we need to see two rows side by side: the employee's row and the manager's row. A self join does that: join `Employee` to itself, once as the employee (`e`) and once as the manager (`m`), matching `e.managerId = m.id`. Then it is a simple comparison of the two salaries.

## Solution walkthrough

1. `FROM Employee e` is the employee side.
2. `JOIN Employee m ON e.managerId = m.id` brings in each employee's manager row.
3. An inner join drops employees with no manager (`managerId` is `NULL`), which is fine because they have no one to out-earn.
4. `WHERE e.salary > m.salary` keeps only those earning more than their manager.
5. Return `e.name` aliased as `Employee`.

## SQL

```sql
SELECT 
    e.name AS Employee
FROM 
    Employee e
JOIN 
    Employee m ON e.managerId = m.id
WHERE 
    e.salary > m.salary;
```

## Notes

- Self join, same trick as Symmetric Pairs (Day 9). The aliases are what make it work: without `e` and `m` the database cannot tell which copy of the table a column comes from.
