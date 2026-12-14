# LeetCode 511 – Game Play Analysis I

## Metadata

- **LeetCode No.:** 511
- **Problem:** Game Play Analysis I
- **Difficulty:** Easy
- **Topics:** Database, SQL, Aggregation, GROUP BY, Window Functions
- **Pattern:** Earliest record per group
- **Key Pattern:** Group by player and take the minimum `event_date` as the first login
- **Key Template:** `SELECT group_col, MIN(date_col) FROM t GROUP BY group_col`
- **Key Technique:** `MIN` aggregation per group (no join or ranking needed)
- **Optimal Complexity:** O(N) time with hash aggregation (O(N log N) if sort-based), O(P) space (P = number of players)

---

## Problem Summary

- Table: `Activity(player_id, device_id, event_date, games_played)`; primary key is `(player_id, event_date)`.
- Return the **first login date** of each player as `first_login`.
- Result may be returned in any order.

---

## Approaches

1. Correlated Subquery with `NOT EXISTS`
2. `ROW_NUMBER()` Window Function
3. `GROUP BY` + `MIN` (Optimal)

---

## Approach 1: Correlated Subquery with NOT EXISTS

### Idea

A row is a player's first login if no other row of the same player has an earlier date. Keep only those rows.

### Dry Run

```text
Activity:
player_id  event_date
1          2016-03-01
1          2016-05-02
2          2017-06-25
3          2016-03-02
3          2018-07-03

Player 1, 2016-03-01: no earlier row   -> keep
Player 1, 2016-05-02: 2016-03-01 exists -> skip
Player 2, 2017-06-25: no earlier row   -> keep
Player 3, 2016-03-02: no earlier row   -> keep
Player 3, 2018-07-03: 2016-03-02 exists -> skip
```

### Algorithm

1. For each row `a1`, check whether a row `a2` exists with the same `player_id` and an earlier `event_date`.
2. Keep `a1` when no such row exists.
3. Return `player_id` and `event_date AS first_login`.

### Complexity

- **Time:** O(N^2) worst case (O(N log N) with an index on `(player_id, event_date)`)
- **Space:** O(1)

### Notes

- Correct because `(player_id, event_date)` is unique, so each player has exactly one earliest row.
- Far more work than needed for a simple minimum.

### Code

```sql
SELECT a1.player_id,
       a1.event_date AS first_login
FROM Activity a1
WHERE NOT EXISTS (
    SELECT 1
    FROM Activity a2
    WHERE a2.player_id = a1.player_id
      AND a2.event_date < a1.event_date
);
```

---

## Approach 2: ROW_NUMBER() Window Function

### Idea

Number each player's rows in ascending date order and keep row number 1.

### Dry Run

```text
player_id  event_date   rn
1          2016-03-01   1   <- keep
1          2016-05-02   2
2          2017-06-25   1   <- keep
3          2016-03-02   1   <- keep
3          2018-07-03   2

Result: (1, 2016-03-01), (2, 2017-06-25), (3, 2016-03-02)
```

### Algorithm

1. Compute `ROW_NUMBER() OVER (PARTITION BY player_id ORDER BY event_date)`.
2. Filter `rn = 1`.
3. Return `player_id` and `event_date AS first_login`.

### Complexity

- **Time:** O(N log N)
- **Space:** O(N)

### Notes

- Window functions cannot be used in `WHERE`; wrap in a subquery or CTE.
- Useful when other columns of the first row (e.g. `device_id`) are also needed, as in the follow-up problem 512.

### Code

```sql
SELECT player_id,
       event_date AS first_login
FROM (
    SELECT player_id,
           event_date,
           ROW_NUMBER() OVER (
               PARTITION BY player_id
               ORDER BY event_date
           ) AS rn
    FROM Activity
) t
WHERE rn = 1;
```

---

## Approach 3: GROUP BY + MIN (Optimal)

### Idea

The first login of a player is the smallest `event_date` among that player's rows, so group by `player_id` and apply `MIN`.

### Dry Run

```text
GROUP BY player_id:

player 1 -> dates {2016-03-01, 2016-05-02} -> MIN = 2016-03-01
player 2 -> dates {2017-06-25}             -> MIN = 2017-06-25
player 3 -> dates {2016-03-02, 2018-07-03} -> MIN = 2016-03-02
```

### Algorithm

1. Group rows by `player_id`.
2. Compute `MIN(event_date)` for each group.
3. Return `player_id` and the minimum as `first_login`.

### Complexity

- **Time:** O(N) with hash aggregation (O(N log N) if sort-based)
- **Space:** O(P)

### Notes

- Single pass, no join, no window function.
- Only returns columns that are grouped or aggregated; fetching other columns of the first row needs Approach 2.

### Tips

- Default pattern for "first / earliest / latest per group" when only the date itself is required.

### Code

```sql
SELECT player_id,
       MIN(event_date) AS first_login
FROM Activity
GROUP BY player_id;
```

---

## Approach Comparison

| Approach | Idea | Time | Space | Verdict |
|---|---|---|---|---|
| 1. NOT EXISTS | Keep row with no earlier date | O(N^2) | O(1) | Unnecessarily heavy |
| 2. ROW_NUMBER() | Rank dates per player, keep 1 | O(N log N) | O(N) | Best when other columns needed |
| 3. GROUP BY + MIN | Minimum date per player | O(N) | O(P) | Optimal, simplest |

---

## Pattern Recognition

- "First / earliest per group" -> `GROUP BY` + `MIN`.
- "Latest per group" -> `GROUP BY` + `MAX`.
- "Full row of the first/latest record per group" -> `ROW_NUMBER()` with `PARTITION BY`.
- Related: 512 (Game Play Analysis II), 534 (Game Play Analysis III), 550 (Game Play Analysis IV), 197 (Rising Temperature).

---

## Key Template

```sql
SELECT group_col,
       MIN(date_col) AS first_date
FROM table_name
GROUP BY group_col;
```