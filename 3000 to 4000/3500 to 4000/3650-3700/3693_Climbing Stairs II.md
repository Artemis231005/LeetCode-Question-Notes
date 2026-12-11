# LeetCode 3693 — Climbing Stairs II

## Metadata

* **LeetCode:** 3693
* **Problem:** Climbing Stairs II
* **Difficulty:** Medium
* **Topics:** Array, Dynamic Programming
* **Pattern:** 1D Dynamic Programming with a Fixed Jump Window
* **Key Pattern:** The minimum cost to reach step `i` is the best of the three previous steps plus the cost of landing on `i` and the squared jump length
* **Key Template:** Rolling Three-Variable DP
* **Key Technique:** `dp[i] = costs[i] + min(dp[i-1] + 1, dp[i-2] + 4, dp[i-3] + 9)`, keeping only the last three values
* **Optimal Complexity:** `O(n)` time, `O(1)` space

---

# Problem Summary

A staircase has `n + 1` steps, numbered `0` to `n`. The array `costs` is 1-indexed, where `costs[i]` is the cost of step `i`.

From step `i`, a jump lands on step `i + 1`, `i + 2` or `i + 3`.

```text
cost of jumping from step i to step j = costs[j] + (j - i)^2
```

Start at step `0` with cost `0`. Return the minimum total cost to reach step `n`.

```

### Examples

```text
n = 4, costs = [1,2,3,4] → 13   (0 → 1 → 2 → 4: 2 + 3 + 8)
n = 4, costs = [5,2,6,2] → 11   (0 → 2 → 4: 5 + 6)
n = 3, costs = [9,8,3]   → 12   (0 → 3: 3 + 9)
```

The second example uses `costs = [5,1,6,2]` in the problem statement:

```text
n = 4, costs = [5,1,6,2] → 11
```

### Indexing Note

The statement is 1-indexed, but the array in code is 0-indexed:

```text
costs[j] in the statement = costs[j - 1] in code
```

---

# Approaches

1. **Brute Force — Recursion**
2. **Better — Recursion with Memoization**
3. **Better — Bottom-Up Tabulation**
4. **Optimal — Space-Optimized DP**

---

# Key Observation

The last jump into step `i` starts from step `i - 1`, `i - 2` or `i - 3`.

```text
jump length 1 → penalty 1^2 = 1
jump length 2 → penalty 2^2 = 4
jump length 3 → penalty 3^2 = 9
```

So:

```text
dp[i] = costs[i] + min(dp[i - 1] + 1, dp[i - 2] + 4, dp[i - 3] + 9)
```

Terms with a negative index are ignored. Base case:

```text
dp[0] = 0
```

The answer is `dp[n]`.

---

# Approach 1 — Brute Force / Recursion

## Idea

Define `f(i)` as the minimum cost to reach step `n` starting from step `i`. Try all three jumps.

```text
f(n) = 0
f(i) = min over j in {i+1, i+2, i+3}, j <= n of ( costs[j] + (j - i)^2 + f(j) )
```

The answer is `f(0)`.

## Dry Run

```text
n = 4, costs = [1,2,3,4]
```

```text
f(4) = 0
f(3) = costs[4] + 1 + f(4) = 4 + 1 + 0 = 5
f(2) = min(costs[3] + 1 + f(3), costs[4] + 4 + f(4))
     = min(3 + 1 + 5, 4 + 4 + 0) = min(9, 8) = 8
f(1) = min(costs[2] + 1 + f(2), costs[3] + 4 + f(3), costs[4] + 9 + f(4))
     = min(2 + 1 + 8, 3 + 4 + 5, 4 + 9 + 0) = min(11, 12, 13) = 11
f(0) = min(costs[1] + 1 + f(1), costs[2] + 4 + f(2), costs[3] + 9 + f(3))
     = min(1 + 1 + 11, 2 + 4 + 8, 3 + 9 + 5) = min(13, 14, 17) = 13
```

Therefore:

```text
13
```

## Algorithm

1. If `i == n`, return `0`.
2. For each `j` from `i + 1` to `min(i + 3, n)`:

   * Compute `costs[j] + (j - i)^2 + f(j)`.
3. Return the minimum over those values.
4. Start with `f(0)`.

## Complexity

* **Time:** `O(3^n)` — every call branches into up to three calls
* **Space:** `O(n)` recursion stack

## Notes / Tips

* The same subproblems repeat, for example `f(3)` is reached from `f(0)`, `f(1)` and `f(2)`.
* Fails with time limit exceeded for large `n`.
* The recursion depth can reach `10^5`, which risks stack overflow.

## Code

```cpp
class Solution {
public:
    int solve(int i, int n, vector<int>& costs) {
        if (i == n) {
            return 0;
        }

        int best = INT_MAX;

        for (int j = i + 1; j <= min(i + 3, n); j++) {
            int cur = costs[j - 1] + (j - i) * (j - i) + solve(j, n, costs);
            best = min(best, cur);
        }

        return best;
    }

    int climbStairs(int n, vector<int>& costs) {
        return solve(0, n, costs);
    }
};
```

---

# Approach 2 — Better / Recursion with Memoization

## Idea

Cache `f(i)` the first time it is computed, so every step is solved only once.

## Dry Run

```text
n = 3, costs = [9,8,3]
```

```text
f(3) = 0
f(2) = costs[3] + 1 + f(3) = 3 + 1 + 0 = 4      → memo[2] = 4
f(1) = min(costs[2] + 1 + f(2), costs[3] + 4 + f(3))
     = min(8 + 1 + 4, 3 + 4 + 0) = min(13, 7) = 7   → memo[1] = 7
f(0) = min(costs[1] + 1 + f(1), costs[2] + 4 + f(2), costs[3] + 9 + f(3))
     = min(9 + 1 + 7, 8 + 4 + 4, 3 + 9 + 0) = min(17, 16, 12) = 12
```

Therefore:

```text
12
```

## Algorithm

1. Create `memo` of size `n + 1`, filled with `-1`.
2. If `i == n`, return `0`.
3. If `memo[i] != -1`, return it.
4. Compute the minimum over the three jumps and store it in `memo[i]`.
5. Return `memo[0]` result.

## Complexity

* **Time:** `O(n)` — each step is computed once with 3 transitions
* **Space:** `O(n)` for memo plus `O(n)` recursion stack

## Notes / Tips

* Use `-1` as the "not computed" marker because every real answer is positive.
* The recursion stack is still `O(n)`, which can be deep for `n = 10^5`.

## Code

```cpp
class Solution {
public:
    int solve(int i, int n, vector<int>& costs, vector<int>& memo) {
        if (i == n) {
            return 0;
        }

        if (memo[i] != -1) {
            return memo[i];
        }

        int best = INT_MAX;

        for (int j = i + 1; j <= min(i + 3, n); j++) {
            int cur = costs[j - 1] + (j - i) * (j - i) + solve(j, n, costs, memo);
            best = min(best, cur);
        }

        return memo[i] = best;
    }

    int climbStairs(int n, vector<int>& costs) {
        vector<int> memo(n + 1, -1);
        return solve(0, n, costs, memo);
    }
};
```

---

# Approach 3 — Better / Bottom-Up Tabulation

## Idea

Let `dp[i]` be the minimum cost to reach step `i` from step `0`. Fill the table from small steps to large steps.

```text
dp[0] = 0
dp[i] = min over k in {1, 2, 3}, i - k >= 0 of ( dp[i - k] + costs[i] + k^2 )
```

## Dry Run

```text
n = 4, costs = [1,2,3,4]
```

```text
dp[0] = 0
dp[1] = dp[0] + 1 + 1 = 2
dp[2] = min(dp[1] + 2 + 1, dp[0] + 2 + 4) = min(5, 6) = 5
dp[3] = min(dp[2] + 3 + 1, dp[1] + 3 + 4, dp[0] + 3 + 9) = min(9, 9, 12) = 9
dp[4] = min(dp[3] + 4 + 1, dp[2] + 4 + 4, dp[1] + 4 + 9) = min(14, 13, 15) = 13
```

Therefore:

```text
13
```

## Algorithm

1. Create `dp` of size `n + 1` and set `dp[0] = 0`.
2. For `i` from `1` to `n`:

   * Set `dp[i] = INT_MAX`.
   * For `k` from `1` to `3`, if `i - k >= 0`:

     ```text
     dp[i] = min(dp[i], dp[i - k] + costs[i - 1] + k * k)
     ```
3. Return `dp[n]`.

## Complexity

* **Time:** `O(n)` — 3 transitions per step
* **Space:** `O(n)`

## Notes / Tips

* No recursion, so there is no stack overflow risk.
* `dp[i]` depends only on `dp[i - 1]`, `dp[i - 2]` and `dp[i - 3]`, so the array is not needed.
* The maximum answer is about `10^5 × (10^4 + 1)`, roughly `10^9`, which fits in `int`.

## Code

```cpp
class Solution {
public:
    int climbStairs(int n, vector<int>& costs) {
        vector<int> dp(n + 1, INT_MAX);
        dp[0] = 0;

        for (int i = 1; i <= n; i++) {
            for (int k = 1; k <= 3; k++) {
                if (i - k >= 0) {
                    dp[i] = min(dp[i], dp[i - k] + costs[i - 1] + k * k);
                }
            }
        }

        return dp[n];
    }
};
```

---

# Approach 4 — Optimal / Space-Optimized DP

## Idea

Only the last three `dp` values are ever used, so keep them in three variables.

```text
a → dp[i - 3]
b → dp[i - 2]
c → dp[i - 1]
```

For each step:

```text
cur = costs[i] + min(c + 1, b + 4, a + 9)
a = b
b = c
c = cur
```

Starting `a = b = c = 0` treats the nonexistent steps with negative indices as cost `0`. These fake states carry larger jump penalties than the real step `0`, so they are never chosen, and no special branches are needed.

## Dry Run

```text
n = 4, costs = [1,2,3,4]
a = 0, b = 0, c = 0
```

```text
i = 0 (step 1, cost 1) → cur = 1 + min(0 + 1, 0 + 4, 0 + 9) = 2
                         a = 0, b = 0, c = 2
i = 1 (step 2, cost 2) → cur = 2 + min(2 + 1, 0 + 4, 0 + 9) = 5
                         a = 0, b = 2, c = 5
i = 2 (step 3, cost 3) → cur = 3 + min(5 + 1, 2 + 4, 0 + 9) = 9
                         a = 2, b = 5, c = 9
i = 3 (step 4, cost 4) → cur = 4 + min(9 + 1, 5 + 4, 2 + 9) = 13
                         a = 5, b = 9, c = 13
```

Therefore:

```text
13
```

## Algorithm

1. Initialize `a = 0`, `b = 0`, `c = 0`.
2. For `i` from `0` to `n - 1`:

   * `cur = costs[i] + min({c + 1, b + 4, a + 9})`
   * `a = b`
   * `b = c`
   * `c = cur`
3. Return `c`.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(1)`

## Notes / Tips

* This is the preferred solution.
* The shift must run in the order `a = b`, `b = c`, `c = cur`, otherwise values are overwritten too early.
* Because the array is 0-indexed, iteration `i` computes step `i + 1`, so `costs[i]` is the cost of the step being reached.
* The same rolling pattern applies to Climbing Stairs, House Robber and Min Cost Climbing Stairs.

## Code

```cpp
class Solution {
public:
    int climbStairs(int n, vector<int>& costs) {
        int a = 0;
        int b = 0;
        int c = 0;

        for (int i = 0; i < n; i++) {
            int cur = costs[i] + min({c + 1, b + 4, a + 9});
            a = b;
            b = c;
            c = cur;
        }

        return c;
    }
};
```

---

# Approach Comparison

| Approach              | Time     | Space  | Status      |
| --------------------- | -------: | -----: | ----------- |
| Plain Recursion       | `O(3^n)` | `O(n)` | Brute       |
| Memoization           |   `O(n)` | `O(n)` | Better      |
| Tabulation            |   `O(n)` | `O(n)` | Better      |
| Space-Optimized DP    |   `O(n)` | `O(1)` | **Optimal** |

---

# Common Mistakes

* Using `costs[j]` directly in code, which is off by one because the statement is 1-indexed and the array is 0-indexed.
* Forgetting the squared jump penalty, or using `k` instead of `k * k`.
* Adding the cost of the starting step `0`. Step `0` has no cost entry, and the start cost is `0`.
* Reading `dp[i - k]` when `i - k < 0` in the tabulation version.
* Shifting `a`, `b`, `c` in the wrong order in the rolling version.

---

# Key Template

### Rolling Three-Variable DP

```cpp
int a = 0;
int b = 0;
int c = 0;

for (int i = 0; i < n; i++) {
    int cur = costs[i] + min({c + 1, b + 4, a + 9});
    a = b;
    b = c;
    c = cur;
}

return c;
```

### Tabulation Recurrence

```cpp
dp[i] = costs[i - 1] + min(dp[i - 1] + 1, dp[i - 2] + 4, dp[i - 3] + 9);
```

## Pattern Recognition

When you see:

```text
Minimum cost to reach the last step
+
Jump of at most k steps
+
Cost depends only on the landing step and the jump length
```

Think:

```text
Recursion: try every jump from each step
        ↓
Better: memoize or tabulate dp[i]
        ↓
Optimal: keep only the last k dp values
```

The key observation is:

> **The last jump into step `i` comes from step `i - 1`, `i - 2` or `i - 3`, so the minimum cost is the best of those three plus `costs[i]` and the squared jump length, and only the last three values need to be stored.**