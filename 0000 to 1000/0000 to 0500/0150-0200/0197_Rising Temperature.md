# LeetCode 197 – Rising Temperature

## Metadata

- **LeetCode No.:** 197
- **Problem:** Rising Temperature
- **Difficulty:** Easy
- **Topics:** Database, SQL, Self Join, Date Functions, Window Functions
- **Pattern:** Compare a row with its previous-day row
- **Key Pattern:** Match each date with the date exactly one day earlier (self join or `LAG`) and keep rows with a higher temperature
- **Key Template:** `JOIN t p ON DATEDIFF(t.date_col, p.date_col) = 1 WHERE t.val > p.val`
- **Key Technique:** Date-difference check, since ids and dates are not guaranteed to be consecutive
- **Optimal Complexity:** O(N log N) time, O(N) space

---

## Problem Summary

- Table: `Weather(id, recordDate, temperature)`; `recordDate` is unique.
- Return the `id` of every date whose temperature is **higher than the previous calendar day's** temperature.
- The previous day must be exactly one day earlier; missing dates mean there is no comparison.
- Result may be returned in any order.

---

## Approaches

1. Correlated Subquery
2. Self Join with `DATEDIFF`
3. `LAG()` Window Function (Optimal)

---

## Approach 1: Correlated Subquery

### Idea

For each row, look up the temperature recorded on the date one day earlier and compare it with the current temperature.

### Dry Run

```text
id  recordDate   temperature
1   2015-01-01   10
2   2015-01-02   25
3   2015-01-03   20
4   2015-01-04   30

id=2: previous day (2015-01-01) = 10, 25 > 10 -> keep
id=3: previous day (2015-01-02) = 25, 20 > 25 false -> skip
id=4: previous day (2015-01-03) = 20, 30 > 20 -> keep
id=1: no previous day -> subquery returns NULL -> skip
```

### Algorithm

1. For each row `w1`, select the temperature of the row `w2` where `w2.recordDate = w1.recordDate - 1 day`.
2. Keep `w1` if `w1.temperature` is greater than that value.
3. Return `w1.id`.

### Complexity

- **Time:** O(N log N) with an index on `recordDate` (O(N^2) without)
- **Space:** O(1)

### Notes

- A `NULL` comparison evaluates to false, so the first date is excluded automatically.
- Assumes `recordDate` is unique so the subquery returns at most one row.

### Code

```sql
SELECT w1.id
FROM Weather w1
WHERE w1.temperature > (
    SELECT w2.temperature
    FROM Weather w2
    WHERE w2.recordDate = DATE_SUB(w1.recordDate, INTERVAL 1 DAY)
);
```

---

## Approach 2: Self Join with DATEDIFF

### Idea

Join the table to itself so each row `w1` is paired with the row `w2` recorded exactly one day before, then compare temperatures.

### Dry Run

```text
Pairs where DATEDIFF(w1.recordDate, w2.recordDate) = 1:

w1 (id=2, 25) with w2 (id=1, 10) -> 25 > 10 -> keep 2
w1 (id=3, 20) with w2 (id=2, 25) -> 20 > 25 false
w1 (id=4, 30) with w2 (id=3, 20) -> 30 > 20 -> keep 4

Result: 2, 4
```

### Algorithm

1. Self join `Weather w1` with `Weather w2` on `DATEDIFF(w1.recordDate, w2.recordDate) = 1`.
2. Filter `w1.temperature > w2.temperature`.
3. Select `w1.id`.

### Complexity

- **Time:** O(N log N) with an index on `recordDate` (the join can degrade toward O(N^2) when the date expression blocks index use)
- **Space:** O(N)

### Notes

- `DATEDIFF(a, b)` returns `a - b` in days, so `= 1` means `a` is the next day after `b`.
- Comparing ids (`w1.id = w2.id + 1`) is incorrect because ids are not guaranteed to follow date order.

### Tips

- Equivalent join condition: `w1.recordDate = DATE_ADD(w2.recordDate, INTERVAL 1 DAY)`, which is often more index-friendly.

### Code

```sql
SELECT w1.id
FROM Weather w1
JOIN Weather w2
  ON DATEDIFF(w1.recordDate, w2.recordDate) = 1
WHERE w1.temperature > w2.temperature;
```

---

## Approach 3: LAG() Window Function (Optimal)

### Idea

Order rows by date and use `LAG` to fetch the previous row's date and temperature in a single pass. Keep a row only when the previous row is exactly one day earlier and its temperature is lower.

### Dry Run

```text
Ordered by recordDate:

id  date         temp  prev_date    prev_temp
1   2015-01-01   10    NULL         NULL
2   2015-01-02   25    2015-01-01   10     -> 1 day apart, 25 > 10 -> keep
3   2015-01-03   20    2015-01-02   25     -> 20 > 25 false
4   2015-01-04   30    2015-01-03   20     -> 1 day apart, 30 > 20 -> keep

Result: 2, 4
```

### Algorithm

1. Compute `LAG(recordDate)` and `LAG(temperature)` over `ORDER BY recordDate`.
2. Filter rows where `DATEDIFF(recordDate, prev_date) = 1`.
3. Filter rows where `temperature > prev_temp`.
4. Select `id`.

### Complexity

- **Time:** O(N log N) (single sort, no join)
- **Space:** O(N)

### Notes

- The date check is mandatory: with gaps in dates, the previous row is not necessarily the previous day.
- Window functions cannot be used in `WHERE`; wrap in a subquery or CTE.
- The first row has `NULL` lag values and is filtered out automatically.

### Code

```sql
SELECT id
FROM (
    SELECT id,
           recordDate,
           temperature,
           LAG(recordDate)  OVER (ORDER BY recordDate) AS prev_date,
           LAG(temperature) OVER (ORDER BY recordDate) AS prev_temp
    FROM Weather
) t
WHERE DATEDIFF(recordDate, prev_date) = 1
  AND temperature > prev_temp;
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. Correlated Subquery | Look up yesterday's temperature per row | O(N log N) with index | O(1) | Simple, per-row lookup |
| 2. Self Join + DATEDIFF | Pair each date with the previous day | O(N log N) with index | O(N) | Most common solution |
| 3. LAG() | Single ordered pass with date check | O(N log N) | O(N) | Optimal, no join |

---

## Pattern Recognition

- "Compare with previous / next row" -> self join on a date offset, or `LAG` / `LEAD`.
- "Previous day" (not just previous row) -> always validate with `DATEDIFF = 1`.
- "Consecutive" conditions -> never rely on id order unless guaranteed.
- Related: 180 (Consecutive Numbers), 603 (Consecutive Available Seats), 601 (Human Traffic of Stadium), 1107 (New Users Daily Count).

---

## Key Template

```sql
SELECT t.id
FROM table_name t
JOIN table_name p
  ON DATEDIFF(t.date_col, p.date_col) = 1
WHERE t.value_col > p.value_col;
```