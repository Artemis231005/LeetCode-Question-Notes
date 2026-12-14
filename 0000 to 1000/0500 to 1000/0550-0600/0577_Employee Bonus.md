# LeetCode 577 – Employee Bonus

## Metadata

- **LeetCode No.:** 577
- **Problem:** Employee Bonus
- **Difficulty:** Easy
- **Topics:** Database, SQL, Joins, LEFT JOIN, NULL Handling
- **Pattern:** LEFT JOIN with `NULL` handling
- **Key Pattern:** Left join `Employee` to `Bonus`, then keep rows where `bonus < 1000` or the bonus is missing (`IS NULL`)
- **Key Template:** `SELECT ... FROM A LEFT JOIN B ON A.id = B.id WHERE B.val < X OR B.val IS NULL`
- **Key Technique:** Preserve unmatched rows with `LEFT JOIN` and handle `NULL` explicitly, since `NULL < 1000` is not true
- **Optimal Complexity:** O(N + M) time with hash join, O(N + M) space (N = employees, M = bonus rows)

---

## Problem Summary

- Tables: `Employee(empId, name, supervisor, salary)` and `Bonus(empId, bonus)`.
- Return the `name` and `bonus` of every employee whose bonus is **less than 1000**.
- Employees **without a bonus record** must also be included (their bonus shows as `NULL`).
- Result may be returned in any order.

---

## Approaches

1. `UNION` of Bonus-Below-1000 and No-Bonus Employees
2. `NOT IN` Subquery (exclude bonus >= 1000)
3. `LEFT JOIN` + `WHERE bonus < 1000 OR bonus IS NULL` (Optimal)

---

## Approach 1: UNION of Two Cases

### Idea

Split the answer into two disjoint groups: employees with a bonus below 1000, and employees with no bonus row. Combine them.

### Dry Run

```text
Employee: (3, Brad), (1, John), (2, Dan), (4, Thomas)
Bonus:    (2, 500), (4, 2000)

Case A (INNER JOIN, bonus < 1000):   Dan 500
Case B (no row in Bonus):            Brad NULL, John NULL

UNION ALL -> Dan 500, Brad NULL, John NULL
```

### Algorithm

1. Inner join `Employee` and `Bonus`, keep `bonus < 1000`.
2. Select employees with no matching `Bonus` row, returning `NULL` as `bonus`.
3. Combine both results with `UNION ALL`.

### Complexity

- **Time:** O(N + M) (two passes)
- **Space:** O(N + M)

### Notes

- The two cases never overlap, so `UNION ALL` is safe and avoids deduplication cost.
- Works, but is verbose compared to a single join.

### Code

```sql
SELECT e.name, b.bonus
FROM Employee e
JOIN Bonus b
  ON e.empId = b.empId
WHERE b.bonus < 1000

UNION ALL

SELECT e.name, NULL AS bonus
FROM Employee e
WHERE NOT EXISTS (
    SELECT 1
    FROM Bonus b
    WHERE b.empId = e.empId
);
```

---

## Approach 2: NOT IN Subquery

### Idea

Employees to exclude are exactly those with a bonus of 1000 or more. Keep every other employee and attach their bonus with a left join.

### Dry Run

```text
Employees with bonus >= 1000 = {4}   (Thomas: 2000)

Brad  (3): not excluded -> keep, bonus NULL
John  (1): not excluded -> keep, bonus NULL
Dan   (2): not excluded -> keep, bonus 500
Thomas(4): excluded
```

### Algorithm

1. Build a subquery of `empId` where `bonus >= 1000`.
2. Left join `Employee` with `Bonus`.
3. Keep rows where `e.empId NOT IN (subquery)`.

### Complexity

- **Time:** O(N + M)
- **Space:** O(N + M)

### Notes

- `NOT IN` is safe here because `Bonus.empId` is the primary key and never `NULL`.
- Still requires the left join to expose the bonus value, so it is no simpler than Approach 3.

### Code

```sql
SELECT e.name, b.bonus
FROM Employee e
LEFT JOIN Bonus b
  ON e.empId = b.empId
WHERE e.empId NOT IN (
    SELECT empId
    FROM Bonus
    WHERE bonus >= 1000
);
```

---

## Approach 3: LEFT JOIN + WHERE with IS NULL (Optimal)

### Idea

Left join keeps every employee, filling `bonus` with `NULL` when no bonus row exists. Filter for bonuses below 1000, and explicitly keep `NULL` bonuses, because a comparison with `NULL` is never true.

### Dry Run

```text
Employee LEFT JOIN Bonus ON empId:

name    bonus   condition                              result
Brad    NULL    NULL < 1000 unknown, IS NULL true      keep
John    NULL    NULL < 1000 unknown, IS NULL true      keep
Dan     500     500 < 1000 true                        keep
Thomas  2000    2000 < 1000 false, IS NULL false       skip

Result: Brad NULL, John NULL, Dan 500
```

### Algorithm

1. Left join `Employee e` with `Bonus b` on `e.empId = b.empId`.
2. Filter `b.bonus < 1000 OR b.bonus IS NULL`.
3. Select `e.name` and `b.bonus`.

### Complexity

- **Time:** O(N + M)
- **Space:** O(N + M)

### Notes

- Without `OR b.bonus IS NULL`, employees with no bonus would be dropped.
- Equivalent form: `WHERE COALESCE(b.bonus, 0) < 1000` (the output column still shows `NULL` when `b.bonus` is selected directly).
- Use `LEFT JOIN`, not `INNER JOIN`, to keep employees absent from `Bonus`.

### Tips

- Any time the result must include rows with no match, start with `LEFT JOIN`.
- Wrap the `OR` condition correctly if more `AND` filters are added.

### Code

```sql
SELECT e.name, b.bonus
FROM Employee e
LEFT JOIN Bonus b
  ON e.empId = b.empId
WHERE b.bonus < 1000
   OR b.bonus IS NULL;
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. UNION ALL | Bonus < 1000 plus employees with no bonus | O(N + M) | O(N + M) | Verbose |
| 2. NOT IN | Exclude employees with bonus >= 1000 | O(N + M) | O(N + M) | Works, extra subquery |
| 3. LEFT JOIN + IS NULL | Keep unmatched and low bonuses | O(N + M) | O(N + M) | Optimal, simplest |

---

## Pattern Recognition

- "Include rows even if no matching record" -> `LEFT JOIN`.
- Filtering a nullable column from a left join -> add `OR col IS NULL`.
- `NULL` comparisons (`<`, `>`, `=`) evaluate to unknown, not true or false.
- Related: 183 (Customers Who Never Order), 584 (Find Customer Referee), 1378 (Replace Employee ID With The Unique Identifier), 1068 (Product Sales Analysis I).

---

## Key Template

```sql
SELECT a.col, b.col
FROM table_a a
LEFT JOIN table_b b
  ON a.id = b.id
WHERE b.val < threshold
   OR b.val IS NULL;
```