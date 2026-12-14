# LeetCode 183 – Customers Who Never Order

## Metadata

- **LeetCode No.:** 183
- **Problem:** Customers Who Never Order
- **Difficulty:** Easy
- **Topics:** Database, SQL, Joins, Subqueries, Anti-Join
- **Pattern:** Anti-join (rows in A with no match in B)
- **Key Pattern:** Keep customers that have no matching row in `Orders` using `NOT EXISTS`, `LEFT JOIN ... IS NULL`, or `NOT IN`
- **Key Template:** `SELECT * FROM A WHERE NOT EXISTS (SELECT 1 FROM B WHERE B.a_id = A.id)`
- **Key Technique:** Detect missing matches without producing duplicates or `NULL` pitfalls
- **Optimal Complexity:** O(N + M) time with hash anti-join, O(M) space (N = customers, M = orders)

---

## Problem Summary

- Tables: `Customers(id, name)` and `Orders(id, customerId)`.
- Return the `name` of every customer who has **never placed an order**, as `Customers`.
- Result may be returned in any order.

---

## Approaches

1. `NOT IN` Subquery
2. `LEFT JOIN` + `IS NULL`
3. `NOT EXISTS` (Optimal)

---

## Approach 1: NOT IN Subquery

### Idea

Collect all customer ids that appear in `Orders`, then keep customers whose id is not in that set.

### Dry Run

```text
Customers: (1, Joe), (2, Henry), (3, Sam), (4, Max)
Orders:    (1, customerId=3), (2, customerId=1)

Ordering customer ids = {3, 1}

Joe   (1): in set     -> skip
Henry (2): not in set -> keep
Sam   (3): in set     -> skip
Max   (4): not in set -> keep

Result: Henry, Max
```

### Algorithm

1. Build a subquery returning every `customerId` from `Orders`.
2. Select customers where `id NOT IN (subquery)`.
3. Return `name AS Customers`.

### Complexity

- **Time:** O(N + M)
- **Space:** O(M) for the id set

### Notes

- If the subquery returns any `NULL`, `NOT IN` yields no rows at all.
- Safe here only if `Orders.customerId` is never `NULL`.

### Code

```sql
SELECT name AS Customers
FROM Customers
WHERE id NOT IN (
    SELECT customerId
    FROM Orders
);
```

---

## Approach 2: LEFT JOIN + IS NULL

### Idea

Left join `Customers` to `Orders`. Customers without orders have `NULL` in every `Orders` column, so filtering on `NULL` keeps exactly those customers.

### Dry Run

```text
Customers LEFT JOIN Orders ON Customers.id = Orders.customerId

Customers.id  name    Orders.id
1             Joe     2
2             Henry   NULL   <- keep
3             Sam     1
4             Max     NULL   <- keep

Result: Henry, Max
```

### Algorithm

1. Left join `Customers c` with `Orders o` on `c.id = o.customerId`.
2. Filter `o.id IS NULL`.
3. Return `c.name AS Customers`.

### Complexity

- **Time:** O(N + M)
- **Space:** O(M)

### Notes

- Check `IS NULL` on a column that is never `NULL` for real orders (the `Orders` primary key `id`).
- A customer with several orders appears several times before filtering, but is removed by the filter.

### Code

```sql
SELECT c.name AS Customers
FROM Customers c
LEFT JOIN Orders o
  ON c.id = o.customerId
WHERE o.id IS NULL;
```

---

## Approach 3: NOT EXISTS (Optimal)

### Idea

For each customer, check whether any order references them. If no such order exists, the customer qualifies. The check stops at the first match.

### Dry Run

```text
Joe   (1): EXISTS order with customerId=1 -> NOT EXISTS false -> skip
Henry (2): no order with customerId=2     -> NOT EXISTS true  -> keep
Sam   (3): EXISTS order with customerId=3 -> skip
Max   (4): no order with customerId=4     -> keep

Result: Henry, Max
```

### Algorithm

1. For each customer `c`, run a correlated subquery on `Orders` matching `o.customerId = c.id`.
2. Keep `c` when the subquery returns no rows.
3. Return `c.name AS Customers`.

### Complexity

- **Time:** O(N + M) (optimizers run this as a hash anti-join)
- **Space:** O(M)

### Notes

- `NULL`-safe, unlike `NOT IN`.
- Short-circuits on the first matching order, and never creates duplicate rows.
- `SELECT 1` is conventional; the selected value is irrelevant.

### Tips

- Prefer `NOT EXISTS` as the default pattern for "no matching rows".

### Code

```sql
SELECT c.name AS Customers
FROM Customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM Orders o
    WHERE o.customerId = c.id
);
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. NOT IN | Exclude ids found in Orders | O(N + M) | O(M) | Breaks on `NULL` values |
| 2. LEFT JOIN + IS NULL | Unmatched rows have `NULL` | O(N + M) | O(M) | Common, fine |
| 3. NOT EXISTS | Correlated existence check | O(N + M) | O(M) | Optimal, `NULL`-safe |

---

## Pattern Recognition

- "Never / no matching record" -> anti-join: `NOT EXISTS`, `LEFT JOIN ... IS NULL`, or `NOT IN`.
- Nullable foreign key -> avoid `NOT IN`.
- "Has at least one" -> `EXISTS` or `INNER JOIN` with `DISTINCT`.
- Related: 584 (Find Customer Referee), 1068 (Product Sales Analysis I), 595 (Big Countries), 619 (Biggest Single Number).

---

## Key Template

```sql
SELECT a.col
FROM table_a a
WHERE NOT EXISTS (
    SELECT 1
    FROM table_b b
    WHERE b.a_id = a.id
);
```