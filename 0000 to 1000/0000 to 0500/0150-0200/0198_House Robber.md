# LeetCode 198 — House Robber

## Metadata

* **LeetCode:** 198
* **Problem:** House Robber
* **Difficulty:** Medium
* **Topics:** Array, Dynamic Programming
* **Pattern:** 1D Dynamic Programming (Take or Skip)
* **Key Pattern:** At each house choose the better of skipping it or robbing it and adding the best result from two houses back
* **Key Template:** Rolling Two-Variable DP
* **Key Technique:** `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`, keeping only the last two values
* **Optimal Complexity:** `O(n)` time, `O(1)` space

---

# Problem Summary

Given an array `nums` where `nums[i]` is the money in house `i`, return the maximum amount that can be robbed without robbing two adjacent houses.

### Examples

```text
nums = [1,2,3,1]   → 4    (rob house 0 and house 2: 1 + 3)
nums = [2,7,9,3,1] → 12   (rob house 0, 2 and 4: 2 + 9 + 1)
```

---

# Approaches

1. **Brute Force — Recursion (Take or Skip)**
2. **Better — Recursion with Memoization**
3. **Better — Bottom-Up Tabulation**
4. **Optimal — Space-Optimized DP**

---

# Approach 1 — Brute Force / Recursion (Take or Skip)

## Idea

At every house there are two choices:

* **Rob it:** gain `nums[i]`, then the next allowed house is `i + 2`.
* **Skip it:** move to house `i + 1`.

Take the maximum of the two.

```text
rob(i) = max(rob(i + 1), nums[i] + rob(i + 2))
```

Base case:

```text
i >= n → 0
```

## Dry Run

```text
nums = [1,2,3,1]
```

```text
rob(4) = 0
rob(3) = max(rob(4), 1 + rob(5)) = max(0, 1) = 1
rob(2) = max(rob(3), 3 + rob(4)) = max(1, 3) = 3
rob(1) = max(rob(2), 2 + rob(3)) = max(3, 3) = 3
rob(0) = max(rob(1), 1 + rob(2)) = max(3, 4) = 4
```

Therefore:

```text
4
```

## Algorithm

1. If `i >= n`, return `0`.
2. Compute `take = nums[i] + rob(i + 2)`.
3. Compute `skip = rob(i + 1)`.
4. Return `max(take, skip)`.
5. Start with `rob(0)`.

## Complexity

* **Time:** `O(2^n)` — every call branches into two calls
* **Space:** `O(n)` recursion stack

## Notes / Tips

* The same subproblems are recomputed many times, for example `rob(2)` is reached from both `rob(0)` and `rob(1)`.
* This overlap is the signal to use memoization.

## Code

```cpp
class Solution {
public:
    int solve(int i, vector<int>& nums) {
        if (i >= nums.size()) {
            return 0;
        }

        int take = nums[i] + solve(i + 2, nums);
        int skip = solve(i + 1, nums);

        return max(take, skip);
    }

    int rob(vector<int>& nums) {
        return solve(0, nums);
    }
};
```

---

# Approach 2 — Better / Recursion with Memoization

## Idea

Cache the result of `rob(i)` the first time it is computed. Each index is then solved only once.

## Dry Run

```text
nums = [2,7,9,3,1]
```

Solving from the right, with memo storing the best from index `i` to the end:

```text
rob(5) = 0
rob(4) = max(rob(5), 1 + rob(6)) = max(0, 1)  = 1
rob(3) = max(rob(4), 3 + rob(5)) = max(1, 3)  = 3
rob(2) = max(rob(3), 9 + rob(4)) = max(3, 10) = 10
rob(1) = max(rob(2), 7 + rob(3)) = max(10, 10) = 10
rob(0) = max(rob(1), 2 + rob(2)) = max(10, 12) = 12
```

Therefore:

```text
12
```

## Algorithm

1. Create `memo` of size `n`, filled with `-1`.
2. If `i >= n`, return `0`.
3. If `memo[i] != -1`, return it.
4. Compute `max(nums[i] + solve(i + 2), solve(i + 1))`.
5. Store it in `memo[i]` and return.

## Complexity

* **Time:** `O(n)` — each index is computed once
* **Space:** `O(n)` for memo plus `O(n)` recursion stack

## Notes / Tips

* The simplest fix once overlapping subproblems are noticed.
* Use `-1` as the "not computed" marker because a valid answer can be `0`.

## Code

```cpp
class Solution {
public:
    int solve(int i, vector<int>& nums, vector<int>& memo) {
        if (i >= nums.size()) {
            return 0;
        }

        if (memo[i] != -1) {
            return memo[i];
        }

        int take = nums[i] + solve(i + 2, nums, memo);
        int skip = solve(i + 1, nums, memo);

        return memo[i] = max(take, skip);
    }

    int rob(vector<int>& nums) {
        vector<int> memo(nums.size(), -1);
        return solve(0, nums, memo);
    }
};
```

---

# Approach 3 — Better / Bottom-Up Tabulation

## Idea

Let `dp[i]` be the maximum money that can be robbed from houses `0..i`.

For house `i`:

```text
skip it → dp[i - 1]
rob it  → dp[i - 2] + nums[i]
```

So:

```text
dp[i] = max(dp[i - 1], dp[i - 2] + nums[i])
```

Base cases:

```text
dp[0] = nums[0]
dp[1] = max(nums[0], nums[1])
```

## Dry Run

```text
nums = [2,7,9,3,1]
```

```text
dp[0] = 2
dp[1] = max(2, 7)      = 7
dp[2] = max(7, 2 + 9)  = 11
dp[3] = max(11, 7 + 3) = 11
dp[4] = max(11, 11 + 1) = 12
```

Therefore:

```text
12
```

## Algorithm

1. If `n == 1`, return `nums[0]`.
2. Set `dp[0] = nums[0]` and `dp[1] = max(nums[0], nums[1])`.
3. For `i` from `2` to `n - 1`:

   ```text
   dp[i] = max(dp[i - 1], dp[i - 2] + nums[i])
   ```
4. Return `dp[n - 1]`.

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
    int rob(vector<int>& nums) {
        int n = nums.size();

        if (n == 1) {
            return nums[0];
        }

        vector<int> dp(n);
        dp[0] = nums[0];
        dp[1] = max(nums[0], nums[1]);

        for (int i = 2; i < n; i++) {
            dp[i] = max(dp[i - 1], dp[i - 2] + nums[i]);
        }

        return dp[n - 1];
    }
};
```

---

# Approach 4 — Optimal / Space-Optimized DP

## Idea

Only the last two `dp` values are ever used, so keep them in two variables.

```text
prev1 → best up to the previous house   (dp[i - 1])
prev2 → best up to two houses back      (dp[i - 2])
```

For each house:

```text
cur = max(prev1, prev2 + nums[i])
prev2 = prev1
prev1 = cur
```

Starting both variables at `0` also handles the first house automatically.

## Dry Run

```text
nums = [2,7,9,3,1]
prev2 = 0, prev1 = 0
```

```text
x = 2 → cur = max(0, 0 + 2)  = 2    → prev2 = 0,  prev1 = 2
x = 7 → cur = max(2, 0 + 7)  = 7    → prev2 = 2,  prev1 = 7
x = 9 → cur = max(7, 2 + 9)  = 11   → prev2 = 7,  prev1 = 11
x = 3 → cur = max(11, 7 + 3) = 11   → prev2 = 11, prev1 = 11
x = 1 → cur = max(11, 11 + 1) = 12  → prev2 = 11, prev1 = 12
```

Therefore:

```text
12
```

## Algorithm

1. Initialize `prev1 = 0` and `prev2 = 0`.
2. For each `x` in `nums`:

   * `cur = max(prev1, prev2 + x)`
   * `prev2 = prev1`
   * `prev1 = cur`
3. Return `prev1`.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(1)`

## Notes / Tips

* This is the preferred solution.
* Update `prev2` before `prev1`, otherwise the old `prev1` is lost.
* Works for `n = 1` without a special case.
* The same rolling pattern applies to House Robber II, Delete and Earn, and Climbing Stairs variants.

## Code

```cpp
class Solution {
public:
    int rob(vector<int>& nums) {
        int prev1 = 0;
        int prev2 = 0;

        for (int x : nums) {
            int cur = max(prev1, prev2 + x);
            prev2 = prev1;
            prev1 = cur;
        }

        return prev1;
    }
};
```

---

# Approach Comparison

| Approach                  | Time     | Space  | Status      |
| ------------------------- | -------: | -----: | ----------- |
| Plain Recursion           | `O(2^n)` | `O(n)` | Brute       |
| Memoization               |   `O(n)` | `O(n)` | Better      |
| Tabulation                |   `O(n)` | `O(n)` | Better      |
| Space-Optimized DP        |   `O(n)` | `O(1)` | **Optimal** |

---

# Common Mistakes

* Using a greedy choice such as "always take the larger of two neighbours", which fails on inputs like `[2,1,1,2]` where the answer is `4`.
* Writing `dp[1] = nums[1]` instead of `max(nums[0], nums[1])`.
* Forgetting the `n == 1` case in the tabulation version.
* Updating `prev1` before `prev2` in the rolling version.

---

# Key Template

### Rolling Two-Variable DP

```cpp
int prev1 = 0;
int prev2 = 0;

for (int x : nums) {
    int cur = max(prev1, prev2 + x);
    prev2 = prev1;
    prev1 = cur;
}

return prev1;
```

### Tabulation Recurrence

```cpp
dp[i] = max(dp[i - 1], dp[i - 2] + nums[i]);
```

## Pattern Recognition

When you see:

```text
Array
+
Cannot pick adjacent elements
+
Maximize the total
```

Think:

```text
Recursion: take or skip
        ↓
Better: memoize or tabulate dp[i]
        ↓
Optimal: keep only the last two dp values
```

The key observation is:

> **The best total up to house `i` is either the best up to `i - 1` (skip it) or the best up to `i - 2` plus `nums[i]` (rob it), so only two previous values are needed.**