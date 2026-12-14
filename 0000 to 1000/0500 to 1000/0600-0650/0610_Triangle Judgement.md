# LeetCode 610 – Triangle Judgement

## Metadata

- **LeetCode No.:** 610
- **Problem:** Triangle Judgement
- **Difficulty:** Easy
- **Topics:** Database, SQL, Conditional Logic, CASE, Filtering
- **Pattern:** Row-level conditional flag
- **Key Pattern:** Apply the triangle inequality (`x + y > z`, `x + z > y`, `y + z > x`) per row and map the result to `'Yes'` / `'No'` with `CASE` or `IF`
- **Key Template:** `SELECT *, CASE WHEN cond THEN 'Yes' ELSE 'No' END AS flag FROM t`
- **Key Technique:** All three inequality checks are required; the sum of any two sides must exceed the third
- **Optimal Complexity:** O(N) time, O(1) extra space

---

## Problem Summary

- Table: `Triangle(x, y, z)`; primary key is `(x, y, z)`.
- For each row, report whether the three lengths can form a triangle.
- Return `x`, `y`, `z`, and a `triangle` column with `'Yes'` or `'No'`.
- Result may be returned in any order.

---

## Approaches

1. `UNION ALL` of Valid and Invalid Rows
2. `IF()` Function
3. `CASE WHEN` (Optimal)

---

## Approach 1: UNION ALL of Valid and Invalid Rows

### Idea

Select valid triangles and label them `'Yes'`, select the remaining rows and label them `'No'`, then combine both results.

### Dry Run

```text
Triangle:
x   y   z
13  15  30
10  20  15

(13, 15, 30): 13 + 15 = 28 > 30? No  -> 'No'
(10, 20, 15): 10 + 20 > 15, 10 + 15 > 20, 20 + 15 > 10 -> all true -> 'Yes'

UNION ALL -> (10, 20, 15, Yes), (13, 15, 30, No)
```

### Algorithm

1. Select rows satisfying all three inequalities with `'Yes'` as `triangle`.
2. Select rows that fail at least one inequality with `'No'` as `triangle`.
3. Combine both results with `UNION ALL`.

### Complexity

- **Time:** O(N) (two scans)
- **Space:** O(N)

### Notes

- The two sets are disjoint, so `UNION ALL` is correct and avoids deduplication.
- Scans the table twice and repeats the condition, which makes it verbose.

### Code

```sql
SELECT x, y, z, 'Yes' AS triangle
FROM Triangle
WHERE x + y > z
  AND x + z > y
  AND y + z > x

UNION ALL

SELECT x, y, z, 'No' AS triangle
FROM Triangle
WHERE NOT (x + y > z AND x + z > y AND y + z > x);
```

---

## Approach 2: IF() Function

### Idea

Evaluate the combined condition once per row and use MySQL's `IF(condition, 'Yes', 'No')` to produce the label.

### Dry Run

```text
(13, 15, 30): condition false -> IF returns 'No'
(10, 20, 15): condition true  -> IF returns 'Yes'
```

### Algorithm

1. Combine the three inequalities with `AND`.
2. Wrap the condition in `IF(condition, 'Yes', 'No')`.
3. Select `x`, `y`, `z`, and the label as `triangle`.

### Complexity

- **Time:** O(N)
- **Space:** O(1)

### Notes

- `IF()` is MySQL-specific; other databases require `CASE`.
- Equivalent in behavior to the `CASE` version.

### Code

```sql
SELECT x, y, z,
       IF(x + y > z AND x + z > y AND y + z > x, 'Yes', 'No') AS triangle
FROM Triangle;
```

---

## Approach 3: CASE WHEN (Optimal)

### Idea

Use a single `CASE WHEN` expression to check the triangle inequality once per row and return the label. It is standard SQL and portable across databases.

### Dry Run

```text
(13, 15, 30):
  13 + 15 = 28 > 30 -> false -> 'No'

(10, 20, 15):
  10 + 20 = 30 > 15 -> true
  10 + 15 = 25 > 20 -> true
  20 + 15 = 35 > 10 -> true  -> 'Yes'
```

### Algorithm

1. For each row, evaluate `x + y > z AND x + z > y AND y + z > x`.
2. Return `'Yes'` when true, otherwise `'No'`, using `CASE WHEN`.
3. Select `x`, `y`, `z`, and the label as `triangle`.

### Complexity

- **Time:** O(N)
- **Space:** O(1)

### Notes

- Checking only one inequality (e.g. `x + y > z`) is a common mistake; all three are required.
- Equal sums such as `x + y = z` form a degenerate triangle and must return `'No'`, so use strict `>`.
- Single pass over the table with no joins or unions.

### Tips

- Equivalent shortcut: compare the sum of the two smaller sides with the largest side, but the three-check form is clearer in SQL.

### Code

```sql
SELECT x, y, z,
       CASE
           WHEN x + y > z
            AND x + z > y
            AND y + z > x
           THEN 'Yes'
           ELSE 'No'
       END AS triangle
FROM Triangle;
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. UNION ALL | Separate valid and invalid rows | O(N) | O(N) | Verbose, two scans |
| 2. IF() | Inline conditional flag | O(N) | O(1) | Concise, MySQL-only |
| 3. CASE WHEN | Standard conditional expression | O(N) | O(1) | Optimal, portable |

---

## Pattern Recognition

- "Label each row Yes / No based on a condition" -> `CASE WHEN ... THEN ... ELSE ... END`.
- Triangle validity -> all three pairwise sums must strictly exceed the remaining side.
- Row-level logic only -> no `GROUP BY`, join, or window function is needed.
- Related: 1795 (Rearrange Products Table), 1393 (Capital Gain/Loss), 627 (Swap Salary), 620 (Not Boring Movies).

---

## Key Template

```sql
SELECT col1, col2, col3,
       CASE
           WHEN condition
           THEN 'Yes'
           ELSE 'No'
       END AS flag
FROM table_name;
```