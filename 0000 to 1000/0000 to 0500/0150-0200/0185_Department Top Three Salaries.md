# LeetCode 185 – Department Top Three Salaries

## Metadata

- **LeetCode No.:** 185
- **Problem:** Department Top Three Salaries
- **Difficulty:** Hard
- **Topics:** Database, SQL, Window Functions, Joins, Subqueries
- **Pattern:** Top-N per group (with ties)
- **Key Pattern:** Rank salaries within each department using `DENSE_RANK()` and keep rank <= 3
- **Key Template:** `DENSE_RANK() OVER (PARTITION BY group_col ORDER BY value_col DESC)`
- **Key Technique:** Distinct-salary ranking per department (ties share a rank, no gaps)
- **Optimal Complexity:** O(N log N) time, O(N) space

---

## Problem Summary

- Tables: `Employee(id, name, salary, departmentId)` and `Department(id, name)`.
- A **high earner** has a salary among the **top three unique salaries** in their department.
- Return `Department`, `Employee`, `Salary`; employees with equal salaries qualify together.

---

## Approaches

1. Correlated Subquery
2. Self Join + GROUP BY / HAVING
3. `DENSE_RANK()` Window Function (Optimal)

---

## Approach 1: Correlated Subquery

### Idea

An employee qualifies if **fewer than 3 distinct salaries** in the same department are strictly greater than theirs.

### Dry Run

```text
IT salaries: 90000, 85000, 85000, 70000, 69000

Will (70000):  distinct higher = {90000, 85000} -> 2 < 3 -> included
Janet (69000): distinct higher = {90000, 85000, 70000} -> 3 < 3 false -> excluded
```

### Algorithm

1. Join `Employee` with `Department`.
2. For each employee, count distinct higher salaries in the same department.
3. Keep rows where the count is less than 3.

### Complexity

- **Time:** O(N^2)
- **Space:** O(1)

### Notes

- `COUNT(DISTINCT ...)` handles ties; strict `>` keeps equal salaries at the same position.
- Slow on large tables; an index on `(departmentId, salary)` helps.

### Code

```sql
SELECT d.name AS Department,
       e.name AS Employee,
       e.salary AS Salary
FROM Employee e
JOIN Department d
  ON e.departmentId = d.id
WHERE (
    SELECT COUNT(DISTINCT e2.salary)
    FROM Employee e2
    WHERE e2.departmentId = e.departmentId
      AND e2.salary > e.salary
) < 3;
```

---

## Approach 2: Self Join + GROUP BY / HAVING

### Idea

Join each employee `e1` with colleagues `e2` earning **greater or equal** salary, then count distinct salaries. A count <= 3 means `e1` is in the top three.

### Dry Run

```text
Will (70000):  e2 salaries >= 70000 -> {90000, 85000, 70000} -> 3 <= 3 -> included
Janet (69000): e2 salaries >= 69000 -> {90000, 85000, 70000, 69000} -> 4 > 3 -> excluded
```

### Algorithm

1. Self join on the same `departmentId` with `e2.salary >= e1.salary`.
2. Group by `e1.id`.
3. Keep groups with `COUNT(DISTINCT e2.salary) <= 3`.

### Complexity

- **Time:** O(N^2)
- **Space:** O(N^2) for the intermediate join

### Notes

- Uses `>=` (includes self), so the threshold is `<= 3`.
- Heavier than Approach 1; group by a unique key (`e1.id`).

### Code

```sql
SELECT d.name AS Department,
       e1.name AS Employee,
       e1.salary AS Salary
FROM Employee e1
JOIN Employee e2
  ON e1.departmentId = e2.departmentId
 AND e2.salary >= e1.salary
JOIN Department d
  ON e1.departmentId = d.id
GROUP BY e1.id, d.name, e1.name, e1.salary
HAVING COUNT(DISTINCT e2.salary) <= 3;
```

---

## Approach 3: DENSE_RANK() Window Function (Optimal)

### Idea

Rank salaries within each department in descending order. `DENSE_RANK()` gives ties the same rank with no gaps, so rank <= 3 is exactly the top three unique salaries.

### Dry Run

```text
IT:    Max 90000 -> 1 | Joe 85000 -> 2 | Randy 85000 -> 2 | Will 70000 -> 3 | Janet 69000 -> 4 (excluded)
Sales: Henry 80000 -> 1 | Sam 60000 -> 2
```

### Algorithm

1. Join `Employee` and `Department`.
2. Compute `DENSE_RANK() OVER (PARTITION BY departmentId ORDER BY salary DESC)`.
3. Filter rank <= 3 and select the required columns.

### Complexity

- **Time:** O(N log N)
- **Space:** O(N)

### Notes

- Window functions cannot be used in `WHERE`; wrap in a CTE or subquery.
- `RANK` leaves gaps after ties and `ROW_NUMBER` splits ties, so `DENSE_RANK` is the right choice.

### Code

```sql
WITH ranked AS (
    SELECT d.name AS Department,
           e.name AS Employee,
           e.salary AS Salary,
           DENSE_RANK() OVER (
               PARTITION BY e.departmentId
               ORDER BY e.salary DESC
           ) AS rnk
    FROM Employee e
    JOIN Department d
      ON e.departmentId = d.id
)
SELECT Department, Employee, Salary
FROM ranked
WHERE rnk <= 3;
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. Correlated Subquery | Distinct higher salaries < 3 | O(N^2) | O(1) | Simple, slow |
| 2. Self Join + HAVING | Distinct salaries >= own <= 3 | O(N^2) | O(N^2) | Heavy join |
| 3. DENSE_RANK() | Rank per department, rank <= 3 | O(N log N) | O(N) | Optimal |

---

## Pattern Recognition

- Top N per group with ties -> `DENSE_RANK()` + `PARTITION BY`.
- Top N rows ignoring ties -> `ROW_NUMBER`; ties with gaps -> `RANK`.
- Related: 176, 177, 178, 184.

---

## Key Template

```sql
WITH ranked AS (
    SELECT *,
           DENSE_RANK() OVER (
               PARTITION BY group_col
               ORDER BY value_col DESC
           ) AS rnk
    FROM table_name
)
SELECT *
FROM ranked
WHERE rnk <= N;
```