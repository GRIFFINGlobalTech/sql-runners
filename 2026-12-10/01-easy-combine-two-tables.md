# Combine Two Tables

| Field      | Value |
|------------|-------|
| Date       | 2026-12-10 |
| Difficulty | Easy |
| Link       | [LeetCode](https://leetcode.com/problems/combine-two-tables/) |
| Dialect    | MySQL |
| Status     | Passed |

## Problem

Tables: `Person(personId, lastName, firstName)` and `Address(addressId, personId, city, state)`. Report the first name, last name, city and state of every person. If a person has no address, city and state should be `NULL`.

## Intuition

"Every person, even without an address" means the `Person` table must keep all its rows. That is exactly what a `LEFT JOIN` does: every row from the left table stays, and the right side's columns are `NULL` when there is no match. An `INNER JOIN` would drop people with no address.

## Solution walkthrough

1. `FROM Person p` makes `Person` the left table, so every person is kept.
2. `LEFT JOIN Address a ON p.personId = a.personId` attaches the address when one exists.
3. People with no address get `NULL` for `a.city` and `a.state`.
4. Select the four columns asked for.

## SQL

```sql
SELECT 
    p.firstName,
    p.lastName,
    a.city,
    a.state
FROM Person p
LEFT JOIN Address a 
    ON p.personId = a.personId;
```

## Notes

- Same "keep the zero/missing rows" idea as the DataLemur IBM histogram (Day 17) and Signup Activation Rate (Day 18).
