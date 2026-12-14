# LeetCode 584 – Find Customer Referee

## Metadata

- **LeetCode No.:** 584
- **Problem:** Find Customer Referee
- **Difficulty:** Easy
- **Topics:** Database, SQL, Filtering, NULL Handling
- **Pattern:** Filter with `NULL`-aware condition
- **Key Pattern:** Keep customers whose `referee_id` is not 2, including those with `NULL`, using `referee_id <> 2 OR referee_id IS NULL`
- **Key Template:** `SELECT col FROM t WHERE col2 <> X OR col2 IS NULL`
- **Key Technique:** Explicit `NULL` handling, since `NULL <> 2` evaluates to unknown, not true
- **Optimal Complexity:** O(N) time, O(1) extra space

---

## Problem Summary

- Table: `Customer(id, name, referee_id)`; `referee_id` may be `NULL`.
- Return the `name` of every customer who was **not referred by the customer with id = 2**.
- Customers with no referee (`NULL`) must be included.
- Result may be returned in any order.

---

## Approaches

1. `NOT IN` Subquery
2. `COALESCE` / `IFNULL` Substitution
3. `OR ... IS NULL` Direct Filter (Optimal)

---

## Approach 1: NOT IN Subquery

### Idea

Find the customers referred by id 2, then exclude them from the full list.

### Dry Run

```text
Customer:
id  name   referee_id
1   Will   NULL
2   Jane   NULL
3   Alex   2
4   Bill   NULL
5   Zack   1
6   Mark   2

Referred by 2 = ids {3, 6}

Will (1): not in {3, 6} -> keep
Jane (2): not in {3, 6} -> keep
Alex (3): in {3, 6}     -> skip
Bill (4): not in {3, 6} -> keep
Zack (5): not in {3, 6} -> keep
Mark (6): in {3, 6}     -> skip

Result: Will, Jane, Bill, Zack
```

### Algorithm

1. Build a subquery returning `id` where `referee_id = 2`.
2. Select customers whose `id` is not in that subquery.
3. Return `name`.

### Complexity

- **Time:** O(N)
- **Space:** O(K) for the excluded id set (K = rows referred by 2)

### Notes

- `id` is a primary key and never `NULL`, so `NOT IN` is safe here.
- Adds an unnecessary subquery for a row-level condition.

### Code

```sql
SELECT name
FROM Customer
WHERE id NOT IN (
    SELECT id
    FROM Customer
    WHERE referee_id = 2
);
```

---

## Approach 2: COALESCE / IFNULL Substitution

### Idea

Replace `NULL` referee ids with a value that is never 2 (such as 0), then apply a normal inequality.

### Dry Run

```text
COALESCE(referee_id, 0):

Will: NULL -> 0, 0 <> 2 -> keep
Jane: NULL -> 0, 0 <> 2 -> keep
Alex: 2    -> 2, 2 <> 2 false -> skip
Zack: 1    -> 1, 1 <> 2 -> keep
```

### Algorithm

1. Compute `COALESCE(referee_id, 0)` for each row.
2. Keep rows where the result is not equal to 2.
3. Return `name`.

### Complexity

- **Time:** O(N)
- **Space:** O(1)

### Notes

- The substitute value must not collide with a real referee id (0 is safe if ids start at 1).
- Wrapping the column in a function can prevent index use on `referee_id`.

### Code

```sql
SELECT name
FROM Customer
WHERE COALESCE(referee_id, 0) <> 2;
```

---

## Approach 3: OR ... IS NULL Direct Filter (Optimal)

### Idea

Keep rows where `referee_id` differs from 2, and explicitly keep rows where it is `NULL`, because comparisons with `NULL` never evaluate to true.

### Dry Run

```text
Will: referee_id NULL -> NULL <> 2 unknown, IS NULL true -> keep
Jane: referee_id NULL -> IS NULL true                    -> keep
Alex: referee_id 2    -> 2 <> 2 false, IS NULL false     -> skip
Bill: referee_id NULL -> IS NULL true                    -> keep
Zack: referee_id 1    -> 1 <> 2 true                     -> keep
Mark: referee_id 2    -> false, false                    -> skip

Result: Will, Jane, Bill, Zack
```

### Algorithm

1. Scan `Customer`.
2. Keep rows where `referee_id <> 2 OR referee_id IS NULL`.
3. Return `name`.

### Complexity

- **Time:** O(N)
- **Space:** O(1) extra (O(K) for output)

### Notes

- Using only `referee_id <> 2` silently drops every `NULL` row, which is the main pitfall of this problem.
- `NULL`-safe equality alternative (MySQL): `NOT (referee_id <=> 2)`.
- `<>` and `!=` are equivalent.

### Tips

- Whenever a column can be `NULL`, check whether the problem intends `NULL` rows to be included.

### Code

```sql
SELECT name
FROM Customer
WHERE referee_id <> 2
   OR referee_id IS NULL;
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. NOT IN | Exclude ids referred by 2 | O(N) | O(K) | Works, extra subquery |
| 2. COALESCE | Replace `NULL` with a safe value | O(N) | O(1) | Compact, may block indexes |
| 3. OR IS NULL | Explicit `NULL` check | O(N) | O(1) | Optimal, clearest |

---

## Pattern Recognition

- "Not equal to X" on a nullable column -> add `OR col IS NULL`.
- `NULL` comparisons (`=`, `<>`, `<`, `>`) evaluate to unknown and are filtered out by `WHERE`.
- `NULL`-safe comparison -> `<=>` (MySQL) or `IS DISTINCT FROM` (standard SQL / PostgreSQL).
- Related: 577 (Employee Bonus), 183 (Customers Who Never Order), 595 (Big Countries), 620 (Not Boring Movies).

---

## Key Template

```sql
SELECT col
FROM table_name
WHERE nullable_col <> value
   OR nullable_col IS NULL;
```