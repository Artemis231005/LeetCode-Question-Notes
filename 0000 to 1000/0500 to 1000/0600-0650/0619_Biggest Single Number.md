# LeetCode 619 – Biggest Single Number

## Metadata

- **LeetCode No.:** 619
- **Problem:** Biggest Single Number
- **Difficulty:** Easy
- **Topics:** Database, SQL, Aggregation, GROUP BY, Window Functions
- **Pattern:** Filter by frequency, then aggregate
- **Key Pattern:** Keep values that appear exactly once (`HAVING COUNT(*) = 1`), then take `MAX`; an empty set yields `NULL`
- **Key Template:** `SELECT MAX(col) FROM (SELECT col FROM t GROUP BY col HAVING COUNT(*) = 1) x`
- **Key Technique:** Group by value, filter on count, and rely on `MAX` of an empty set returning `NULL`
- **Optimal Complexity:** O(N) time with hash aggregation (O(N log N) with sort-based grouping), O(N) space

---

## Problem Summary

- Table: `MyNumbers(num)`; it may contain duplicates.
- A **single number** is a number that appears **only once**.
- Return the **largest single number** as `num`.
- If no single number exists, return `NULL`.

---

## Approaches

1. `NOT IN` Subquery (exclude duplicated numbers)
2. Window Function `COUNT() OVER (PARTITION BY num)`
3. `GROUP BY` + `HAVING` + `MAX` (Optimal)

---

## Approach 1: NOT IN Subquery

### Idea

Find all numbers that occur more than once, then take the maximum among numbers that are not in that set.

### Dry Run

```text
MyNumbers: 8, 8, 3, 3, 1, 4, 5, 6

Duplicated numbers = {8, 3}
Numbers not in {8, 3} = 1, 4, 5, 6
MAX -> 6
```

### Algorithm

1. Build a subquery of numbers with `COUNT(*) > 1`.
2. Select rows where `num NOT IN (subquery)`.
3. Apply `MAX(num)`.

### Complexity

- **Time:** O(N log N) (grouping) plus the membership check per row
- **Space:** O(D) for the duplicate set (D = distinct duplicated values)

### Notes

- `NOT IN` is safe here because the subquery only returns grouped `num` values; it breaks if the subquery returns `NULL`.
- Two logical passes over the table.

### Code

```sql
SELECT MAX(num) AS num
FROM MyNumbers
WHERE num NOT IN (
    SELECT num
    FROM MyNumbers
    GROUP BY num
    HAVING COUNT(*) > 1
);
```

---

## Approach 2: Window Function COUNT() OVER

### Idea

Attach the frequency of each number to every row using a window count, keep rows where the count is 1, then take the maximum.

### Dry Run

```text
num  cnt
8    2
8    2
3    2
3    2
1    1   <- keep
4    1   <- keep
5    1   <- keep
6    1   <- keep

MAX(num) WHERE cnt = 1 -> 6
```

### Algorithm

1. Compute `COUNT(*) OVER (PARTITION BY num)` as `cnt`.
2. Filter `cnt = 1`.
3. Apply `MAX(num)`.

### Complexity

- **Time:** O(N log N)
- **Space:** O(N)

### Notes

- Keeps every row alive until filtering, so it uses more memory than grouping.
- Useful when other row-level columns are needed alongside the frequency.

### Code

```sql
SELECT MAX(num) AS num
FROM (
    SELECT num,
           COUNT(*) OVER (PARTITION BY num) AS cnt
    FROM MyNumbers
) t
WHERE cnt = 1;
```

---

## Approach 3: GROUP BY + HAVING + MAX (Optimal)

### Idea

Group by `num` and keep groups of size 1; these are exactly the single numbers. Applying `MAX` to the result returns the largest, or `NULL` if the set is empty.

### Dry Run

```text
MyNumbers: 8, 8, 3, 3, 1, 4, 5, 6

GROUP BY num -> counts: 8:2, 3:2, 1:1, 4:1, 5:1, 6:1
HAVING COUNT(*) = 1 -> {1, 4, 5, 6}
MAX -> 6

MyNumbers: 8, 8, 7, 7, 3, 3, 3
HAVING COUNT(*) = 1 -> {} -> MAX of empty set -> NULL
```

### Algorithm

1. Group rows by `num`.
2. Keep groups with `COUNT(*) = 1` using `HAVING`.
3. Apply `MAX(num)` over the remaining values.

### Complexity

- **Time:** O(N) with hash aggregation (O(N log N) if sort-based)
- **Space:** O(N) in the worst case (all values distinct)

### Notes

- `HAVING` filters groups after aggregation; `WHERE` cannot filter on `COUNT`.
- The outer `MAX` handles the `NULL` requirement; returning the grouped query directly would give no row instead of `NULL`.
- Alias the subquery (`x`), since derived tables must be named in MySQL.

### Tips

- `ORDER BY num DESC LIMIT 1` also works but needs a scalar-subquery wrapper to return `NULL` when empty; `MAX` is simpler.

### Code

```sql
SELECT MAX(num) AS num
FROM (
    SELECT num
    FROM MyNumbers
    GROUP BY num
    HAVING COUNT(*) = 1
) x;
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. NOT IN Subquery | Exclude duplicated numbers | O(N log N) | O(D) | Works, two-step logic |
| 2. Window COUNT() | Row-level frequency, filter 1 | O(N log N) | O(N) | Heavier than needed |
| 3. GROUP BY + HAVING + MAX | Groups of size 1, then max | O(N) | O(N) | Optimal, simplest |

---

## Pattern Recognition

- "Appears exactly once" -> `GROUP BY col HAVING COUNT(*) = 1`.
- "Appears more than once" -> `HAVING COUNT(*) > 1`.
- "Return `NULL` if nothing qualifies" -> wrap in an outer `MAX` / `MIN` aggregate.
- Related: 182 (Duplicate Emails), 176 (Second Highest Salary), 595 (Big Countries), 1050 (Actors and Directors Who Cooperated At Least Three Times).

---

## Key Template

```sql
SELECT MAX(col) AS result
FROM (
    SELECT col
    FROM table_name
    GROUP BY col
    HAVING COUNT(*) = 1
) x;
```