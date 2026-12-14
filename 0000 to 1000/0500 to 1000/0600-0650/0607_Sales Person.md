# LeetCode 607 – Sales Person

## Metadata

- **LeetCode No.:** 607
- **Problem:** Sales Person
- **Difficulty:** Easy
- **Topics:** Database, SQL, Joins, Subqueries, Anti-Join
- **Pattern:** Anti-join through a filtered join (salespersons with no order for a given company)
- **Key Pattern:** Find salespersons who have an order with company `'RED'`, then exclude them using `NOT IN`, `LEFT JOIN ... IS NULL`, or `NOT EXISTS`
- **Key Template:** `SELECT name FROM A WHERE NOT EXISTS (SELECT 1 FROM B JOIN C ON ... WHERE B.a_id = A.id AND C.name = 'value')`
- **Key Technique:** Build the "bad set" (salespersons linked to RED) first, then take its complement
- **Optimal Complexity:** O(N + M + C) time with hash anti-join, O(M) space (N = salespersons, M = orders, C = companies)

---

## Problem Summary

- Tables: `SalesPerson(sales_id, name, salary, commission_rate, hire_date)`, `Company(com_id, name, city)`, and `Orders(order_id, order_date, com_id, sales_id, amount)`.
- Return the `name` of every salesperson who has **no order related to the company named `'RED'`**.
- Salespersons with no orders at all must also be included.
- Result may be returned in any order.

---

## Approaches

1. `NOT IN` Subquery
2. `LEFT JOIN` on the RED-Orders Set + `IS NULL`
3. `NOT EXISTS` (Optimal)

---

## Approach 1: NOT IN Subquery

### Idea

Collect the `sales_id` of every salesperson who has an order with RED, then keep salespersons whose id is not in that set.

### Dry Run

```text
SalesPerson: (1, John), (2, Amy), (3, Mark), (4, Pam), (5, Alex)
Company:     (1, RED), (2, ORANGE), (3, YELLOW), (4, GREEN)
Orders (com_id, sales_id): (3, 4), (4, 5), (1, 1), (1, 4)

Orders with RED (com_id = 1) -> sales_id {1, 4}

John (1): in set     -> skip
Amy  (2): not in set -> keep
Mark (3): not in set -> keep
Pam  (4): in set     -> skip
Alex (5): not in set -> keep

Result: Amy, Mark, Alex
```

### Algorithm

1. Join `Orders` with `Company` on `com_id` and filter `Company.name = 'RED'`.
2. Collect the matching `sales_id` values as a subquery.
3. Select salespersons where `sales_id NOT IN (subquery)` and return `name`.

### Complexity

- **Time:** O(N + M + C)
- **Space:** O(M) for the id set

### Notes

- If the subquery returns any `NULL`, `NOT IN` returns no rows; `Orders.sales_id` is expected to be non-null here.
- The filter must be applied on the joined company name, not on `Orders` alone.

### Code

```sql
SELECT name
FROM SalesPerson
WHERE sales_id NOT IN (
    SELECT o.sales_id
    FROM Orders o
    JOIN Company c
      ON o.com_id = c.com_id
    WHERE c.name = 'RED'
);
```

---

## Approach 2: LEFT JOIN on RED Orders + IS NULL

### Idea

Left join `SalesPerson` to the set of RED orders. Salespersons without a RED order get `NULL` on the right side, so filtering on `NULL` keeps exactly those salespersons.

### Dry Run

```text
RED orders (sales_id): {1, 4}

SalesPerson LEFT JOIN red_orders ON sales_id:

John  -> matched (1)   -> skip
Amy   -> NULL          -> keep
Mark  -> NULL          -> keep
Pam   -> matched (4)   -> skip
Alex  -> NULL          -> keep

Result: Amy, Mark, Alex
```

### Algorithm

1. Build a derived table of `sales_id` from `Orders` joined with `Company` where `Company.name = 'RED'`.
2. Left join `SalesPerson s` with that table on `s.sales_id`.
3. Filter rows where the joined `sales_id IS NULL` and return `s.name`.

### Complexity

- **Time:** O(N + M + C)
- **Space:** O(M)

### Notes

- Keep the `RED` filter inside the derived table; putting `c.name = 'RED'` in the outer `WHERE` after a plain left join would remove the very rows needed for the anti-join.
- A salesperson with several RED orders matches several times, but is removed by the `IS NULL` filter anyway.

### Code

```sql
SELECT s.name
FROM SalesPerson s
LEFT JOIN (
    SELECT DISTINCT o.sales_id
    FROM Orders o
    JOIN Company c
      ON o.com_id = c.com_id
    WHERE c.name = 'RED'
) r
  ON s.sales_id = r.sales_id
WHERE r.sales_id IS NULL;
```

---

## Approach 3: NOT EXISTS (Optimal)

### Idea

For each salesperson, check whether any order links them to company RED. If no such order exists, the salesperson qualifies. The check stops at the first match.

### Dry Run

```text
John (1): EXISTS order (sales 1, com 1 = RED) -> NOT EXISTS false -> skip
Amy  (2): no order                            -> NOT EXISTS true  -> keep
Mark (3): no order                            -> NOT EXISTS true  -> keep
Pam  (4): EXISTS order (sales 4, com 1 = RED) -> skip
Alex (5): only order is com 4 (GREEN)         -> NOT EXISTS true  -> keep

Result: Amy, Mark, Alex
```

### Algorithm

1. For each salesperson `s`, run a correlated subquery joining `Orders` and `Company`.
2. Match on `o.sales_id = s.sales_id` and `c.name = 'RED'`.
3. Keep `s` when the subquery returns no rows and return `s.name`.

### Complexity

- **Time:** O(N + M + C) (optimizers run this as a hash anti-join)
- **Space:** O(M)

### Notes

- `NULL`-safe, unlike `NOT IN`.
- Short-circuits on the first matching RED order and never creates duplicate rows.
- Includes salespersons with no orders at all, since no matching row exists for them.

### Tips

- Default pattern for "has no related record satisfying a condition".

### Code

```sql
SELECT s.name
FROM SalesPerson s
WHERE NOT EXISTS (
    SELECT 1
    FROM Orders o
    JOIN Company c
      ON o.com_id = c.com_id
    WHERE o.sales_id = s.sales_id
      AND c.name = 'RED'
);
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. NOT IN | Exclude ids found in RED orders | O(N + M + C) | O(M) | Breaks on `NULL` values |
| 2. LEFT JOIN + IS NULL | Unmatched rows have `NULL` | O(N + M + C) | O(M) | Works, needs derived table |
| 3. NOT EXISTS | Correlated existence check | O(N + M + C) | O(M) | Optimal, `NULL`-safe |

---

## Pattern Recognition

- "Never / no order related to X" across three tables -> build the matching set through the join, then anti-join.
- Condition on a joined table (`Company.name = 'RED'`) -> keep it inside the subquery or derived table.
- Include entities with no records at all -> anti-join starts from the entity table, not from `Orders`.
- Related: 183 (Customers Who Never Order), 584 (Find Customer Referee), 577 (Employee Bonus), 1068 (Product Sales Analysis I).

---

## Key Template

```sql
SELECT a.col
FROM table_a a
WHERE NOT EXISTS (
    SELECT 1
    FROM table_b b
    JOIN table_c c
      ON b.c_id = c.id
    WHERE b.a_id = a.id
      AND c.name = 'value'
);
```