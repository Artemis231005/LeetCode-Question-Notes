# LeetCode 620 – Not Boring Movies

## Metadata

- **LeetCode No.:** 620
- **Problem:** Not Boring Movies
- **Difficulty:** Easy
- **Topics:** Database, SQL, Filtering, Sorting
- **Pattern:** Filter + Sort
- **Key Pattern:** Combine an odd-id check (`id % 2 = 1`) with a text exclusion (`description <> 'boring'`), then order by rating descending
- **Key Template:** `SELECT * FROM t WHERE id % 2 = 1 AND col <> 'value' ORDER BY col2 DESC`
- **Key Technique:** Modulo parity check and compound `WHERE` conditions
- **Optimal Complexity:** O(N + K log K) time (K = rows after filtering), O(K) space

---

## Problem Summary

- Table: `Cinema(id, movie, description, rating)`.
- Return movies that have an **odd-numbered id** and a description that is **not** `'boring'`.
- Order the result by `rating` in **descending** order.

---

## Approaches

1. Subquery with `NOT IN`
2. Direct `WHERE` Filter with Modulo (Optimal)

---

## Approach 1: Subquery with NOT IN

### Idea

First find the ids of boring movies, then keep rows with an odd id that are not in that set.

### Dry Run

```text
Cinema:
id  movie            description   rating
1   War              great 3D      8.9
2   Science          fiction       8.5
3   irish            boring        6.2
4   Ice song         Fantacy       8.6
5   House card       Interesting   9.1

Boring ids = {3}
Odd ids = 1, 3, 5
Odd and not in {3} -> 1, 5
Sort by rating DESC -> 5 (9.1), 1 (8.9)
```

### Algorithm

1. Build a subquery returning ids where `description = 'boring'`.
2. Filter rows with `id % 2 = 1` and `id NOT IN (subquery)`.
3. Order by `rating DESC`.

### Complexity

- **Time:** O(N + K log K)
- **Space:** O(B) for the boring-id set (B = boring rows)

### Notes

- Works, but adds an unnecessary subquery for a condition that can be checked per row.
- `NOT IN` returns no rows if the subquery contains `NULL`; `id` is a primary key here, so it is safe.

### Code

```sql
SELECT *
FROM Cinema
WHERE id % 2 = 1
  AND id NOT IN (
      SELECT id
      FROM Cinema
      WHERE description = 'boring'
  )
ORDER BY rating DESC;
```

---

## Approach 2: Direct WHERE Filter with Modulo (Optimal)

### Idea

Both conditions depend only on the current row, so they can be checked together in a single `WHERE` clause, followed by the sort.

### Dry Run

```text
id=1: 1 % 2 = 1, 'great 3D' <> 'boring'  -> keep
id=2: 2 % 2 = 0                           -> skip
id=3: 3 % 2 = 1, 'boring'                 -> skip
id=4: 4 % 2 = 0                           -> skip
id=5: 5 % 2 = 1, 'Interesting' <> 'boring' -> keep

Sort by rating DESC -> 5 (9.1), 1 (8.9)
```

### Algorithm

1. Filter rows with `id % 2 = 1`.
2. Filter rows with `description <> 'boring'`.
3. Order by `rating DESC`.

### Complexity

- **Time:** O(N + K log K)
- **Space:** O(K)

### Notes

- `<>` and `!=` are equivalent; `<>` is the standard SQL form.
- `MOD(id, 2) = 1` is an equivalent alternative to `id % 2 = 1`.
- Output must include all four columns, so `SELECT *` is acceptable.

### Tips

- Prefer `id % 2 = 1` over `id % 2 != 0` for clarity.
- Always add the explicit `ORDER BY`; row order is otherwise not guaranteed.

### Code

```sql
SELECT *
FROM Cinema
WHERE id % 2 = 1
  AND description <> 'boring'
ORDER BY rating DESC;
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. NOT IN Subquery | Exclude boring ids via subquery | O(N + K log K) | O(B) | Unnecessarily complex |
| 2. Direct WHERE Filter | Row-level conditions + sort | O(N + K log K) | O(K) | Optimal, simplest |

---

## Pattern Recognition

- Row-level conditions only -> combine them in one `WHERE` with `AND`.
- "Odd / even id" -> `id % 2 = 1` / `id % 2 = 0`.
- "Not equal to a text value" -> `<>` (watch out for `NULL`, which fails `<>` comparisons).
- "Highest first" -> `ORDER BY col DESC`.
- Related: 595 (Big Countries), 1757 (Recyclable and Low Fat Products), 183 (Customers Who Never Order).

---

## Key Template

```sql
SELECT *
FROM table_name
WHERE id % 2 = 1
  AND col <> 'value'
ORDER BY sort_col DESC;
```