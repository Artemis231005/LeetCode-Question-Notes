# LeetCode 596 – Classes With at Least 5 Students

## Metadata

- **LeetCode No.:** 596
- **Problem:** Classes With at Least 5 Students
- **Difficulty:** Easy
- **Topics:** Database, SQL, Aggregation, GROUP BY, HAVING
- **Pattern:** Group by + filter on aggregate
- **Key Pattern:** Group rows by class and keep groups whose student count is at least 5 using `HAVING COUNT(*) >= 5`
- **Key Template:** `SELECT group_col FROM t GROUP BY group_col HAVING COUNT(*) >= N`
- **Key Technique:** `HAVING` filters groups after aggregation (`WHERE` cannot filter on `COUNT`)
- **Optimal Complexity:** O(N) time with hash aggregation (O(N log N) if sort-based), O(C) space (C = distinct classes)

---

## Problem Summary

- Table: `Courses(student, class)`; primary key is `(student, class)`, so a student appears at most once per class.
- Return every `class` that has **at least 5 students**.
- Result may be returned in any order.

---

## Approaches

1. Window Function `COUNT() OVER (PARTITION BY class)`
2. Derived Table with `WHERE` on the Count
3. `GROUP BY` + `HAVING` (Optimal)

---

## Approach 1: Window Function COUNT() OVER

### Idea

Attach the class size to every row with a window count, keep rows where the size is at least 5, then return the distinct classes.

### Dry Run

```text
Courses:
student  class
A        Math
B        English
C        Math
D        Biology
E        Math
F        Computer
G        Math
H        Math
I        Math

Math rows get cnt = 6; every other class has cnt = 1

Filter cnt >= 5 -> all Math rows
DISTINCT class  -> Math
```

### Algorithm

1. Compute `COUNT(*) OVER (PARTITION BY class)` as `cnt` for each row.
2. Filter rows where `cnt >= 5`.
3. Return `DISTINCT class`.

### Complexity

- **Time:** O(N log N)
- **Space:** O(N)

### Notes

- Keeps every row until filtering, so it uses more memory than grouping.
- `DISTINCT` is required; otherwise each qualifying class repeats once per student.

### Code

```sql
SELECT DISTINCT class
FROM (
    SELECT class,
           COUNT(*) OVER (PARTITION BY class) AS cnt
    FROM Courses
) t
WHERE cnt >= 5;
```

---

## Approach 2: Derived Table with WHERE

### Idea

First compute the student count per class in a subquery, then filter that result with an ordinary `WHERE`.

### Dry Run

```text
Subquery (GROUP BY class):
Math      -> 6
English   -> 1
Biology   -> 1
Computer  -> 1

WHERE cnt >= 5 -> Math
```

### Algorithm

1. In a subquery, group by `class` and compute `COUNT(student)` as `cnt`.
2. In the outer query, filter `cnt >= 5`.
3. Return `class`.

### Complexity

- **Time:** O(N)
- **Space:** O(C)

### Notes

- Equivalent to `HAVING`, written in two steps.
- Derived tables must be aliased in MySQL.

### Code

```sql
SELECT class
FROM (
    SELECT class,
           COUNT(student) AS cnt
    FROM Courses
    GROUP BY class
) t
WHERE cnt >= 5;
```

---

## Approach 3: GROUP BY + HAVING (Optimal)

### Idea

Group by class and apply `HAVING` to keep only groups with at least five rows. Since `(student, class)` is unique, each row is one distinct student.

### Dry Run

```text
GROUP BY class:

Math     -> 6 students -> 6 >= 5 -> keep
English  -> 1 student  -> skip
Biology  -> 1 student  -> skip
Computer -> 1 student  -> skip

Result: Math
```

### Algorithm

1. Group rows by `class`.
2. Keep groups where `COUNT(*) >= 5` using `HAVING`.
3. Return `class`.

### Complexity

- **Time:** O(N) with hash aggregation (O(N log N) if sort-based)
- **Space:** O(C)

### Notes

- "At least 5" is inclusive, so use `>= 5`; the original problem title ("More Than 5") used `> 5`, which is a common mistake.
- `COUNT(DISTINCT student)` is unnecessary here because the primary key guarantees uniqueness, but is safe if duplicates are possible.

### Tips

- Default pattern for any "groups with at least / more than N rows" question.

### Code

```sql
SELECT class
FROM Courses
GROUP BY class
HAVING COUNT(*) >= 5;
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. Window COUNT() | Row-level class size, filter, dedupe | O(N log N) | O(N) | Heavier than needed |
| 2. Derived Table + WHERE | Count in subquery, filter outside | O(N) | O(C) | Works, more verbose |
| 3. GROUP BY + HAVING | Filter groups by count | O(N) | O(C) | Optimal, simplest |

---

## Pattern Recognition

- "Groups with at least / more than N rows" -> `GROUP BY` + `HAVING COUNT(*) >= / > N`.
- Filtering on an aggregate -> `HAVING`; filtering on raw columns -> `WHERE`.
- Possible duplicate rows per group -> use `COUNT(DISTINCT col)`.
- Related: 182 (Duplicate Emails), 619 (Biggest Single Number), 586 (Customer Placing the Largest Number of Orders), 1050 (Actors and Directors Who Cooperated At Least Three Times).

---

## Key Template

```sql
SELECT group_col
FROM table_name
GROUP BY group_col
HAVING COUNT(*) >= N;
```