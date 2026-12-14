# LeetCode 595 – Big Countries

## Metadata

- **LeetCode No.:** 595
- **Problem:** Big Countries
- **Difficulty:** Easy
- **Topics:** Database, SQL, Filtering
- **Pattern:** Filter with OR conditions
- **Key Pattern:** Select rows satisfying at least one of two thresholds (`area >= 3000000 OR population >= 25000000`)
- **Key Template:** `SELECT cols FROM t WHERE cond1 OR cond2`
- **Key Technique:** Inclusive comparisons (`>=`) and combining conditions with `OR`, or `UNION` for index-friendly splits
- **Optimal Complexity:** O(N) time, O(1) extra space

---

## Problem Summary

- Table: `World(name, continent, area, population, gdp)`.
- A country is **big** if its area is **at least 3,000,000 km2** or its population is **at least 25,000,000**.
- Return `name`, `population`, and `area` of all big countries, in any order.

---

## Approaches

1. `UNION` of two filtered queries
2. Single `WHERE` with `OR` (Optimal)

---

## Approach 1: UNION of Two Filters

### Idea

Run one query for the area condition and another for the population condition, then merge the results. `UNION` removes duplicates, so a country meeting both conditions appears once.

### Dry Run

```text
World:
name         area     population
Afghanistan  652230   25500100
Albania      28748    2831741
Algeria      2381741  37100000
Andorra      468      78115
Angola       1246700  20609294

Query 1 (area >= 3000000)        -> {}
Query 2 (population >= 25000000) -> Afghanistan, Algeria
UNION                            -> Afghanistan, Algeria
```

### Algorithm

1. Select `name, population, area` where `area >= 3000000`.
2. Select `name, population, area` where `population >= 25000000`.
3. Combine both with `UNION`.

### Complexity

- **Time:** O(N) (two scans, or two index lookups) plus the cost of deduplication
- **Space:** O(K) for the merged result (K = matching rows)

### Notes

- `UNION` deduplicates; `UNION ALL` would return countries meeting both conditions twice.
- Can be faster than `OR` when separate indexes exist on `area` and `population`, since each branch uses its own index.

### Code

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000

UNION

SELECT name, population, area
FROM World
WHERE population >= 25000000;
```

---

## Approach 2: Single WHERE with OR (Optimal)

### Idea

Both conditions depend only on the current row, so one `WHERE` clause with `OR` checks them in a single scan.

### Dry Run

```text
Afghanistan: area 652230 < 3000000, population 25500100 >= 25000000 -> keep
Albania:     area 28748 < 3000000, population 2831741 < 25000000    -> skip
Algeria:     area 2381741 < 3000000, population 37100000 >= 25000000 -> keep
Andorra:     both below thresholds                                   -> skip
Angola:      area 1246700 < 3000000, population 20609294 < 25000000  -> skip

Result: Afghanistan, Algeria
```

### Algorithm

1. Scan `World`.
2. Keep rows where `area >= 3000000 OR population >= 25000000`.
3. Select `name, population, area`.

### Complexity

- **Time:** O(N)
- **Space:** O(1) extra (O(K) for output)

### Notes

- Thresholds are inclusive, so use `>=`, not `>`.
- No duplicates are possible, so no `DISTINCT` or `UNION` is needed.

### Tips

- Prefer this form by default; switch to `UNION` only when indexes make the split faster.
- Parenthesize mixed `AND` / `OR` conditions to avoid precedence mistakes.

### Code

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000
   OR population >= 25000000;
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. UNION | Two filters merged, deduplicated | O(N) + dedup | O(K) | Useful with separate indexes |
| 2. WHERE with OR | One scan, either condition | O(N) | O(1) | Optimal, simplest |

---

## Pattern Recognition

- "At least one of several conditions" -> `OR` in a single `WHERE`.
- "All conditions must hold" -> `AND`.
- "At least" / "at most" -> inclusive `>=` / `<=`.
- Index-friendly alternative to `OR` -> `UNION` of separate filters.
- Related: 620 (Not Boring Movies), 1757 (Recyclable and Low Fat Products), 183 (Customers Who Never Order).

---

## Key Template

```sql
SELECT col1, col2, col3
FROM table_name
WHERE cond1
   OR cond2;
```