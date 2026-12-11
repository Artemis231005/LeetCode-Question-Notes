# LeetCode 70 — Climbing Stairs

## Metadata

* **LeetCode:** 70
* **Problem:** Climbing Stairs
* **Difficulty:** Easy
* **Topics:** Math, Dynamic Programming, Memoization
* **Pattern:** 1D Dynamic Programming (Fibonacci Recurrence)
* **Key Pattern:** The ways to reach step `i` equal the ways to reach step `i - 1` plus the ways to reach step `i - 2`
* **Key Template:** Rolling Two-Variable DP
* **Key Technique:** `ways[i] = ways[i-1] + ways[i-2]`, keeping only the last two values
* **Optimal Complexity:** `O(n)` time, `O(1)` space

---

# Problem Summary

You are climbing a staircase with `n` steps. Each move climbs either `1` or `2` steps. Return the number of distinct ways to reach the top.

```

### Examples

```text
n = 2 → 2    (1+1, 2)
n = 3 → 3    (1+1+1, 1+2, 2+1)
n = 5 → 8
```

---

# Approaches

1. **Brute Force — Recursion**
2. **Better — Recursion with Memoization**
3. **Better — Bottom-Up Tabulation**
4. **Optimal — Space-Optimized DP**

---

# Key Observation

The last move into step `n` is either:

```text
a 1-step move from step n - 1
a 2-step move from step n - 2
```

So:

```text
ways(n) = ways(n - 1) + ways(n - 2)
```

Base cases:

```text
ways(1) = 1
ways(2) = 2
```

This is the Fibonacci sequence shifted by one position:

```text
n:       1  2  3  4  5  6  7
ways(n): 1  2  3  5  8  13 21
```

---

# Approach 1 — Brute Force / Recursion

## Idea

Directly implement the recurrence:

```text
ways(n) = ways(n - 1) + ways(n - 2)
```

with base cases `ways(1) = 1` and `ways(2) = 2`.

## Dry Run

```text
n = 4
```

```text
ways(4) = ways(3) + ways(2)
ways(3) = ways(2) + ways(1) = 2 + 1 = 3
ways(2) = 2
```

```text
ways(4) = 3 + 2 = 5
```

Therefore:

```text
5
```

## Algorithm

1. If `n <= 2`, return `n`.
2. Return `ways(n - 1) + ways(n - 2)`.

## Complexity

* **Time:** `O(2^n)` — every call branches into two calls
* **Space:** `O(n)` recursion stack

## Notes / Tips

* The same subproblems are recomputed many times. For example, `ways(2)` is reached from both `ways(4)` and `ways(3)`.
* This repetition is the signal to use memoization.
* Fails with time limit exceeded around `n = 40`.

## Code

```cpp
class Solution {
public:
    int climbStairs(int n) {
        if (n <= 2) {
            return n;
        }

        return climbStairs(n - 1) + climbStairs(n - 2);
    }
};
```

---

# Approach 2 — Better / Recursion with Memoization

## Idea

Cache the result of each `ways(i)` the first time it is computed, so every step is solved only once.

## Dry Run

```text
n = 5
```

```text
ways(5) = ways(4) + ways(3)
ways(4) = ways(3) + ways(2)
ways(3) = ways(2) + ways(1) = 2 + 1 = 3   → memo[3] = 3
ways(4) = 3 + 2 = 5                        → memo[4] = 5
ways(5) = 5 + memo[3] = 5 + 3 = 8          → memo[5] = 8
```

Therefore:

```text
8
```

## Algorithm

1. Create `memo` of size `n + 1`, filled with `-1`.
2. If `n <= 2`, return `n`.
3. If `memo[n] != -1`, return it.
4. Compute `ways(n - 1) + ways(n - 2)`, store it in `memo[n]` and return it.

## Complexity

* **Time:** `O(n)` — each step is computed once
* **Space:** `O(n)` for memo plus `O(n)` recursion stack

## Notes / Tips

* The simplest fix once overlapping subproblems are noticed.
* The result for `n = 45` is `1836311903`, which fits in `int`.

## Code

```cpp
class Solution {
public:
    int solve(int n, vector<int>& memo) {
        if (n <= 2) {
            return n;
        }

        if (memo[n] != -1) {
            return memo[n];
        }

        return memo[n] = solve(n - 1, memo) + solve(n - 2, memo);
    }

    int climbStairs(int n) {
        vector<int> memo(n + 1, -1);
        return solve(n, memo);
    }
};
```

---

# Approach 3 — Better / Bottom-Up Tabulation

## Idea

Let `dp[i]` be the number of ways to reach step `i`. Fill the table from small steps to large steps.

```text
dp[i] = dp[i - 1] + dp[i - 2]
```

Base cases:

```text
dp[1] = 1
dp[2] = 2
```

## Dry Run

```text
n = 5
```

```text
dp[1] = 1
dp[2] = 2
dp[3] = dp[2] + dp[1] = 3
dp[4] = dp[3] + dp[2] = 5
dp[5] = dp[4] + dp[3] = 8
```

Therefore:

```text
8
```

## Algorithm

1. If `n <= 2`, return `n`.
2. Set `dp[1] = 1` and `dp[2] = 2`.
3. For `i` from `3` to `n`:

   ```text
   dp[i] = dp[i - 1] + dp[i - 2]
   ```
4. Return `dp[n]`.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(n)`

## Notes / Tips

* No recursion, so there is no stack overflow risk.
* `dp[i]` depends only on `dp[i - 1]` and `dp[i - 2]`, so the array is not needed.

## Code

```cpp
class Solution {
public:
    int climbStairs(int n) {
        if (n <= 2) {
            return n;
        }

        vector<int> dp(n + 1);
        dp[1] = 1;
        dp[2] = 2;

        for (int i = 3; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }

        return dp[n];
    }
};
```

---

# Approach 4 — Optimal / Space-Optimized DP

## Idea

Only the last two values are ever used, so keep them in two variables.

```text
prev2 → ways(i - 2)
prev1 → ways(i - 1)
```

For each step:

```text
cur = prev1 + prev2
prev2 = prev1
prev1 = cur
```

## Dry Run

```text
n = 5
prev2 = 1, prev1 = 2     (ways for steps 1 and 2)
```

```text
i = 3 → cur = 2 + 1 = 3   → prev2 = 2, prev1 = 3
i = 4 → cur = 3 + 2 = 5   → prev2 = 3, prev1 = 5
i = 5 → cur = 5 + 3 = 8   → prev2 = 5, prev1 = 8
```

Therefore:

```text
8
```

## Algorithm

1. If `n <= 2`, return `n`.
2. Initialize `prev2 = 1` and `prev1 = 2`.
3. For `i` from `3` to `n`:

   * `cur = prev1 + prev2`
   * `prev2 = prev1`
   * `prev1 = cur`
4. Return `prev1`.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(1)`

## Notes / Tips

* This is the preferred solution.
* Update `prev2` before `prev1`, otherwise the old `prev1` is lost.
* The same rolling pattern applies to House Robber, Min Cost Climbing Stairs and Fibonacci Number.
* A matrix exponentiation or fast doubling approach reaches `O(log n)` time, but it is unnecessary for `n <= 45`.

## Code

```cpp
class Solution {
public:
    int climbStairs(int n) {
        if (n <= 2) {
            return n;
        }

        int prev2 = 1;
        int prev1 = 2;

        for (int i = 3; i <= n; i++) {
            int cur = prev1 + prev2;
            prev2 = prev1;
            prev1 = cur;
        }

        return prev1;
    }
};
```

---

# Approach Comparison

| Approach              | Time     | Space  | Status      |
| --------------------- | -------: | -----: | ----------- |
| Plain Recursion       | `O(2^n)` | `O(n)` | Brute       |
| Memoization           |   `O(n)` | `O(n)` | Better      |
| Tabulation            |   `O(n)` | `O(n)` | Better      |
| Space-Optimized DP    |   `O(n)` | `O(1)` | **Optimal** |

---

# Common Mistakes

* Using `ways(1) = 1` and `ways(2) = 1` (the standard Fibonacci base), which shifts every answer by one position.
* Skipping the `n <= 2` check, which causes out-of-bounds access on `dp[2]` when `n = 1`.
* Updating `prev1` before `prev2` in the rolling version.
* Running plain recursion for large `n`, which times out.

---

# Key Template

### Rolling Two-Variable DP

```cpp
int prev2 = 1;
int prev1 = 2;

for (int i = 3; i <= n; i++) {
    int cur = prev1 + prev2;
    prev2 = prev1;
    prev1 = cur;
}

return prev1;
```

### Tabulation Recurrence

```cpp
dp[i] = dp[i - 1] + dp[i - 2];
```

## Pattern Recognition

When you see:

```text
Count the number of ways
+
Moves of size 1 or 2
+
Reach step n
```

Think:

```text
Recursion: ways(n) = ways(n - 1) + ways(n - 2)
        ↓
Better: memoize or tabulate dp[i]
        ↓
Optimal: keep only the last two dp values
```

The key observation is:

> **The final move into step `n` comes from step `n - 1` or step `n - 2`, so the number of ways is the sum of the two previous counts, which is the Fibonacci recurrence.**