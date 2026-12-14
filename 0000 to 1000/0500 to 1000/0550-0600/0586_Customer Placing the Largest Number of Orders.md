# LeetCode 586 – Customer Placing the Largest Number of Orders

## Metadata

- **LeetCode No.:** 586
- **Problem:** Customer Placing the Largest Number of Orders
- **Difficulty:** Easy
- **Topics:** Database, SQL, Aggregation, GROUP BY, Window Functions
- **Pattern:** Group by + top-1 by count
- **Key Pattern:** Count orders per customer, then pick the customer with the highest count using `ORDER BY COUNT(*) DESC LIMIT 1`
- **Key Template:** `SELECT col FROM t GROUP BY col ORDER BY COUNT(*) DESC LIMIT 1`
- **Key Technique:** Aggregate then sort on the aggregate; use `ALL` / `RANK` when ties must be preserved
- **Optimal Complexity:** O(N log N) time (O(N) with a max-count subquery), O(C) space (C = distinct customers)

---

## Problem Summary

- Table: `Orders(order_number, customer_number)`; `order_number` is the primary key.
- Return the `customer_number` of the customer who placed the **largest number of orders**.
- The tests guarantee that exactly one customer has the largest count.

---

## Approaches

1. `GROUP BY` + `ORDER BY COUNT(*) DESC LIMIT 1`
2. `HAVING COUNT(*) >= ALL (...)`
3. `RANK()` Window Function (Optimal for ties)

---

## Approach 1: GROUP BY + ORDER BY + LIMIT

### Idea

Group orders by customer, sort the groups by their order count in descending order, and take the first row.

### Dry Run

```text
Orders: (1, 1), (2, 2), (3, 3), (4, 3)

GROUP BY customer_number:
customer 1 -> 1 order
customer 2 -> 1 order
customer 3 -> 2 orders

ORDER BY count DESC -> 3 (2), 1 (1), 2 (1)
LIMIT 1 -> 3
```

### Algorithm

1. Group rows by `customer_number`.
2. Order the groups by `COUNT(*)` descending.
3. Return the first row with `LIMIT 1`.

### Complexity

- **Time:** O(N + C log C) (aggregation plus sorting the groups)
- **Space:** O(C)

### Notes

- Valid only because the problem guarantees a single winner.
- With ties, `LIMIT 1` returns an arbitrary one of the tied customers.

### Code

```sql
SELECT customer_number
FROM Orders
GROUP BY customer_number
ORDER BY COUNT(*) DESC
LIMIT 1;
```

---

## Approach 2: HAVING COUNT(*) >= ALL

### Idea

Keep customers whose order count is greater than or equal to the count of every customer. This also returns all tied customers.

### Dry Run

```text
Counts: customer 1 -> 1, customer 2 -> 1, customer 3 -> 2

customer 1: 1 >= ALL (1, 1, 2)? No
customer 2: 1 >= ALL (1, 1, 2)? No
customer 3: 2 >= ALL (1, 1, 2)? Yes -> keep

Result: 3
```

### Algorithm

1. Group by `customer_number` and compute `COUNT(*)`.
2. Keep groups where the count is `>= ALL` counts from a subquery grouped the same way.
3. Return `customer_number`.

### Complexity

- **Time:** O(N + C^2) naive (the `ALL` comparison scans every group per group), O(N + C) when optimized
- **Space:** O(C)

### Notes

- Handles ties without a limit clause.
- `ALL` syntax is supported in MySQL and PostgreSQL but not in every SQL dialect.

### Code

```sql
SELECT customer_number
FROM Orders
GROUP BY customer_number
HAVING COUNT(*) >= ALL (
    SELECT COUNT(*)
    FROM Orders
    GROUP BY customer_number
);
```

---

## Approach 3: RANK() Window Function (Optimal for ties)

### Idea

Compute each customer's order count, rank the counts in descending order with `RANK()`, and keep rank 1. Ties share rank 1, so every top customer is returned.

### Dry Run

```text
customer  cnt  rnk
3         2    1   <- keep
1         1    2
2         1    2

Result: 3
```

### Algorithm

1. Aggregate `COUNT(*)` per `customer_number` in a subquery.
2. Compute `RANK() OVER (ORDER BY cnt DESC)`.
3. Filter `rnk = 1` and return `customer_number`.

### Complexity

- **Time:** O(N + C log C)
- **Space:** O(C)

### Notes

- Window functions cannot be used in `WHERE`; wrap in a subquery or CTE.
- Preferred when the follow-up asks for all customers tied for the largest count.
- `RANK` and `DENSE_RANK` behave identically for rank 1.

### Code

```sql
SELECT customer_number
FROM (
    SELECT customer_number,
           RANK() OVER (ORDER BY COUNT(*) DESC) AS rnk
    FROM Orders
    GROUP BY customer_number
) t
WHERE rnk = 1;
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. GROUP BY + LIMIT 1 | Sort counts, take top row | O(N + C log C) | O(C) | Simplest, single winner only |
| 2. HAVING >= ALL | Count at least every other count | O(N + C^2) naive | O(C) | Handles ties, dialect-dependent |
| 3. RANK() | Rank counts, keep rank 1 | O(N + C log C) | O(C) | Optimal for ties |

---

## Pattern Recognition

- "Most / largest number of X per entity" -> `GROUP BY` + `COUNT(*)` + `ORDER BY ... DESC LIMIT 1`.
- "Include all ties for the top count" -> `RANK()` or `HAVING COUNT(*) >= ALL (...)`.
- "Aggregate, then filter on the aggregate" -> `HAVING`, not `WHERE`.
- Related: 619 (Biggest Single Number), 182 (Duplicate Emails), 185 (Department Top Three Salaries), 596 (Classes More Than 5 Students).

---

## Key Template

```sql
SELECT group_col
FROM table_name
GROUP BY group_col
ORDER BY COUNT(*) DESC
LIMIT 1;
```