# LeetCode 176 – Second Highest Salary

## Metadata

- **LeetCode No.:** 176
- **Problem:** Second Highest Salary
- **Difficulty:** Medium
- **Topics:** Database, SQL, Subqueries, Window Functions
- **Pattern:** Nth highest distinct value
- **Key Pattern:** Take the maximum of all salaries strictly below the overall maximum; the result is `NULL` when none exists
- **Key Template:** `SELECT MAX(col) FROM t WHERE col < (SELECT MAX(col) FROM t)`
- **Key Technique:** Distinct-value handling and `NULL` fallback when the second value does not exist
- **Optimal Complexity:** O(N) time, O(1) space

---

## Problem Summary

- Table: `Employee(id, salary)`.
- Return the **second highest distinct salary** as `SecondHighestSalary`.
- If there is no second highest salary, return `NULL`.
- Duplicate salaries count once (e.g. `100, 100` has no second highest).

---

## Approaches

1. `DISTINCT` + `ORDER BY` + `LIMIT/OFFSET` wrapped in a subquery
2. `DENSE_RANK()` Window Function
3. Nested `MAX` Subquery (Optimal)

---

## Approach 1: DISTINCT + LIMIT/OFFSET

### Idea

Sort distinct salaries in descending order and skip the first row. Wrapping the query in an outer `SELECT` forces a `NULL` row when no second value exists.

### Dry Run

```text
Salaries: 100, 200, 300, 300
DISTINCT DESC -> 300, 200, 100
OFFSET 1 LIMIT 1 -> 200

Salaries: 100
DISTINCT DESC -> 100
OFFSET 1 -> no row -> outer SELECT returns NULL
```

### Algorithm

1. Select `DISTINCT salary` ordered descending.
2. Apply `LIMIT 1 OFFSET 1`.
3. Wrap as a scalar subquery so an empty result becomes `NULL`.

### Complexity

- **Time:** O(N log N)
- **Space:** O(N)

### Notes

- Without the outer wrapper, an empty result returns no rows instead of `NULL`.
- `DISTINCT` is required so ties do not occupy the second position.

### Code

```sql
SELECT (
    SELECT DISTINCT salary
    FROM Employee
    ORDER BY salary DESC
    LIMIT 1 OFFSET 1
) AS SecondHighestSalary;
```

---

## Approach 2: DENSE_RANK()

### Idea

Rank salaries in descending order with `DENSE_RANK()` so ties share a rank, then pick rank 2. Aggregating with `MAX` produces `NULL` when no row matches.

### Dry Run

```text
Salary  Rank
300     1
300     1
200     2   <- selected
100     3

MAX(salary) WHERE rnk = 2 -> 200
```

### Algorithm

1. Compute `DENSE_RANK() OVER (ORDER BY salary DESC)`.
2. Filter `rnk = 2`.
3. Apply `MAX(salary)` to return `NULL` if empty.

### Complexity

- **Time:** O(N log N)
- **Space:** O(N)

### Notes

- `RANK` leaves gaps after ties and `ROW_NUMBER` splits ties, so `DENSE_RANK` is the right choice.
- Generalizes directly to the Nth highest salary.

### Code

```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM Employee
) t
WHERE rnk = 2;
```

---

## Approach 3: Nested MAX Subquery (Optimal)

### Idea

The second highest distinct salary is the maximum salary that is strictly less than the overall maximum. `MAX` over an empty set returns `NULL`, which handles the missing case automatically.

### Dry Run

```text
Salaries: 100, 200, 300, 300
MAX(salary) = 300
MAX(salary) WHERE salary < 300 -> 200

Salaries: 100, 100
MAX(salary) = 100
No salary < 100 -> MAX over empty set -> NULL
```

### Algorithm

1. Find the overall maximum salary with a subquery.
2. Select `MAX(salary)` among rows with `salary` below that maximum.

### Complexity

- **Time:** O(N) (two linear scans)
- **Space:** O(1)

### Notes

- No sorting, no window function, no `DISTINCT` needed.
- Strict `<` ensures duplicates of the top salary are skipped.
- Only suited for the second highest; Nth highest needs Approach 1 or 2.

### Code

```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. DISTINCT + LIMIT/OFFSET | Sort distinct, skip first | O(N log N) | O(N) | Generalizes to Nth, needs `NULL` wrapper |
| 2. DENSE_RANK() | Rank salaries, pick rank 2 | O(N log N) | O(N) | Clean and general |
| 3. Nested MAX | Max below the max | O(N) | O(1) | Optimal for 2nd highest |

---

## Pattern Recognition

- "Second highest / lowest distinct value" -> nested `MAX` / `MIN`.
- "Nth highest distinct value" -> `DENSE_RANK()` or `DISTINCT` + `LIMIT/OFFSET`.
- "Return `NULL` if missing" -> wrap in a scalar subquery or aggregate with `MAX`.
- Related: 177 (Nth Highest Salary), 178 (Rank Scores), 184 (Department Highest Salary), 185 (Department Top Three Salaries).

---

## Key Template

```sql
SELECT MAX(col) AS result
FROM table_name
WHERE col < (SELECT MAX(col) FROM table_name);
```