# Supercloud Customer

| Field      | Value |
|------------|-------|
| Date       | 2026-12-16 |
| Difficulty | Medium |
| Link       | [DataLemur](https://datalemur.com/questions/supercloud-customer) |
| Dialect    | PostgreSQL |
| Status     | Passed |

## Problem

Tables: `customer_contracts(customer_id, product_id, amount)` and `products(product_id, product_category, product_name)`. A "supercloud customer" has bought at least one product from every product category. Return the `customer_id` of those customers.

## Intuition

"Bought from every category" is a relational division problem. Rather than checking each category one by one, count how many distinct categories each customer has bought from, then compare that with the total number of categories in `products`. If the two counts are equal, the customer covers every category.

## Solution walkthrough

1. `JOIN products` on `product_id` attaches a `product_category` to each contract row.
2. `GROUP BY cc.customer_id` puts each customer's contracts together.
3. `COUNT(DISTINCT p.product_category)` counts the categories that customer has bought from. `DISTINCT` stops several products in the same category from being counted more than once.
4. The subquery `SELECT COUNT(DISTINCT product_category) FROM products` gives the total number of categories.
5. `HAVING ... = (subquery)` keeps only customers whose category count equals that total.

## SQL

```sql
SELECT 
    cc.customer_id
FROM customer_contracts AS cc
JOIN products AS p 
    ON cc.product_id = p.product_id
GROUP BY 
    cc.customer_id
HAVING 
    COUNT(DISTINCT p.product_category) = (
        SELECT COUNT(DISTINCT product_category) 
        FROM products
    );
```
