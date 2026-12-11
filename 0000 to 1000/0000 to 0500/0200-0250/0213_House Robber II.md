# LeetCode 213 — House Robber II

## Metadata

* **LeetCode:** 213
* **Problem:** House Robber II
* **Difficulty:** Medium
* **Topics:** Array, Dynamic Programming
* **Pattern:** 1D Dynamic Programming on a Circular Array
* **Key Pattern:** Break the circle into two linear House Robber problems: exclude the first house, or exclude the last house
* **Key Template:** Two Linear Passes with Rolling DP
* **Key Technique:** `answer = max(robRange(0, n-2), robRange(1, n-1))`
* **Optimal Complexity:** `O(n)` time, `O(1)` space

---

# Problem Summary

Given an array `nums` where `nums[i]` is the money in house `i`, the houses are arranged in a **circle**. The first and last houses are adjacent. Return the maximum amount that can be robbed without robbing two adjacent houses.

### Examples

```text
nums = [2,3,2]   → 3   (houses 0 and 2 are adjacent, so rob only house 1)
nums = [1,2,3,1] → 4   (rob house 0 and house 2: 1 + 3)
nums = [1,2,3]   → 3
```

---

# Approaches

1. **Brute Force — Recursion on Two Ranges**
2. **Better — Memoization on Two Ranges**
3. **Better — Tabulation on Two Ranges**
4. **Optimal — Space-Optimized Two Passes**

---

# Key Observation

Because house `0` and house `n - 1` are adjacent, they can never both be robbed.

So the answer is the better of two cases:

```text
Case A: houses 0 .. n-2   (last house excluded)
Case B: houses 1 .. n-1   (first house excluded)
```

Each case is a normal linear House Robber problem. Every valid circular selection fits into at least one of the two cases.

```text
answer = max(robRange(0, n - 2), robRange(1, n - 1))
```

Special case:

```text
n = 1 → nums[0]
```

---

# Approach 1 — Brute Force / Recursion on Two Ranges

## Idea

For each of the two ranges, use the take-or-skip recursion from House Robber:

```text
rob(i) = max(rob(i + 1), nums[i] + rob(i + 2))
```

Base case:

```text
i > end → 0
```

## Dry Run

```text
nums = [1,2,3,1]
```

Case A: range `0..2` → `[1,2,3]`

```text
rob(3) = 0
rob(2) = max(rob(3), 3 + rob(4)) = max(0, 3) = 3
rob(1) = max(rob(2), 2 + rob(3)) = max(3, 2) = 3
rob(0) = max(rob(1), 1 + rob(2)) = max(3, 4) = 4
```

Case B: range `1..3` → `[2,3,1]`

```text
rob(4) = 0
rob(3) = max(rob(4), 1 + rob(5)) = 1
rob(2) = max(rob(3), 3 + rob(4)) = 3
rob(1) = max(rob(2), 2 + rob(3)) = max(3, 3) = 3
```

Therefore:

```text
max(4, 3) = 4
```

## Algorithm

1. If `n == 1`, return `nums[0]`.
2. Run the recursion on range `0 .. n-2`.
3. Run the recursion on range `1 .. n-1`.
4. Return the maximum of the two results.

## Complexity

* **Time:** `O(2^n)` — every call branches into two calls
* **Space:** `O(n)` recursion stack

## Notes / Tips

* Splitting the circle into two ranges is the only new idea compared to House Robber.
* The recursion recomputes the same subproblems, which motivates memoization.

## Code

```cpp
class Solution {
public:
    int solve(int i, int end, vector<int>& nums) {
        if (i > end) {
            return 0;
        }

        int take = nums[i] + solve(i + 2, end, nums);
        int skip = solve(i + 1, end, nums);

        return max(take, skip);
    }

    int rob(vector<int>& nums) {
        int n = nums.size();

        if (n == 1) {
            return nums[0];
        }

        return max(solve(0, n - 2, nums), solve(1, n - 1, nums));
    }
};
```

---

# Approach 2 — Better / Memoization on Two Ranges

## Idea

Cache `solve(i)` for each range so every index is computed once. The memo must be **reset for each range**, because the answer for an index depends on where the range ends.

## Dry Run

```text
nums = [2,3,2]
```

Case A: range `0..1` → `[2,3]`

```text
memo[1] = max(solve(2), 3 + solve(3)) = max(0, 3) = 3
memo[0] = max(memo[1], 2 + solve(2)) = max(3, 2) = 3
```

Case B: range `1..2` → `[3,2]`

```text
memo[2] = max(solve(3), 2 + solve(4)) = 2
memo[1] = max(memo[2], 3 + solve(3)) = max(2, 3) = 3
```

Therefore:

```text
max(3, 3) = 3
```

## Algorithm

1. If `n == 1`, return `nums[0]`.
2. Create a fresh `memo` filled with `-1` for range `0 .. n-2` and solve it.
3. Create a fresh `memo` filled with `-1` for range `1 .. n-1` and solve it.
4. Return the maximum.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(n)` for memo plus `O(n)` recursion stack

## Notes / Tips

* Reusing the same memo across the two cases gives wrong answers, because the end boundary differs.
* Use `-1` as the "not computed" marker because a valid answer can be `0`.

## Code

```cpp
class Solution {
public:
    int solve(int i, int end, vector<int>& nums, vector<int>& memo) {
        if (i > end) {
            return 0;
        }

        if (memo[i] != -1) {
            return memo[i];
        }

        int take = nums[i] + solve(i + 2, end, nums, memo);
        int skip = solve(i + 1, end, nums, memo);

        return memo[i] = max(take, skip);
    }

    int rob(vector<int>& nums) {
        int n = nums.size();

        if (n == 1) {
            return nums[0];
        }

        vector<int> memoA(n, -1);
        vector<int> memoB(n, -1);

        return max(solve(0, n - 2, nums, memoA), solve(1, n - 1, nums, memoB));
    }
};
```

---

# Approach 3 — Better / Tabulation on Two Ranges

## Idea

For a range `l .. r`, let `dp[i]` be the best total using the first `i + 1` houses of that range.

```text
dp[i] = max(dp[i - 1], dp[i - 2] + nums[l + i])
```

Base cases:

```text
dp[0] = nums[l]
dp[1] = max(nums[l], nums[l + 1])
```

## Dry Run

```text
nums = [1,2,3,1]
```

Case A: range `0..2` → `[1,2,3]`

```text
dp[0] = 1
dp[1] = max(1, 2)     = 2
dp[2] = max(2, 1 + 3) = 4
```

Case B: range `1..3` → `[2,3,1]`

```text
dp[0] = 2
dp[1] = max(2, 3)     = 3
dp[2] = max(3, 2 + 1) = 3
```

Therefore:

```text
max(4, 3) = 4
```

## Algorithm

1. If `n == 1`, return `nums[0]`.
2. Define a helper `robRange(l, r)` that builds `dp` over the range and returns its last value.
3. Return `max(robRange(0, n - 2), robRange(1, n - 1))`.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(n)`

## Notes / Tips

* A range of length 1 needs its own base case, otherwise `dp[1]` reads out of bounds. This happens for `n = 2`.
* `dp[i]` depends only on the last two values, so the array can be removed.

## Code

```cpp
class Solution {
public:
    int robRange(vector<int>& nums, int l, int r) {
        int m = r - l + 1;

        if (m == 1) {
            return nums[l];
        }

        vector<int> dp(m);
        dp[0] = nums[l];
        dp[1] = max(nums[l], nums[l + 1]);

        for (int i = 2; i < m; i++) {
            dp[i] = max(dp[i - 1], dp[i - 2] + nums[l + i]);
        }

        return dp[m - 1];
    }

    int rob(vector<int>& nums) {
        int n = nums.size();

        if (n == 1) {
            return nums[0];
        }

        return max(robRange(nums, 0, n - 2), robRange(nums, 1, n - 1));
    }
};
```

---

# Approach 4 — Optimal / Space-Optimized Two Passes

## Idea

Run the rolling two-variable DP from House Robber on each range.

```text
prev1 → best up to the previous house
prev2 → best up to two houses back
```

For each house:

```text
cur = max(prev1, prev2 + nums[i])
prev2 = prev1
prev1 = cur
```

## Dry Run

```text
nums = [1,2,3,1]
```

Case A: range `0..2`

```text
prev2 = 0, prev1 = 0
x = 1 → cur = max(0, 0 + 1) = 1   → prev2 = 0, prev1 = 1
x = 2 → cur = max(1, 0 + 2) = 2   → prev2 = 1, prev1 = 2
x = 3 → cur = max(2, 1 + 3) = 4   → prev2 = 2, prev1 = 4
```

Case B: range `1..3`

```text
prev2 = 0, prev1 = 0
x = 2 → cur = max(0, 0 + 2) = 2   → prev2 = 0, prev1 = 2
x = 3 → cur = max(2, 0 + 3) = 3   → prev2 = 2, prev1 = 3
x = 1 → cur = max(3, 2 + 1) = 3   → prev2 = 3, prev1 = 3
```

Therefore:

```text
max(4, 3) = 4
```

## Algorithm

1. If `n == 1`, return `nums[0]`.
2. Define `robRange(l, r)` using `prev1` and `prev2` initialised to `0`.
3. Return `max(robRange(0, n - 2), robRange(1, n - 1))`.

## Complexity

* **Time:** `O(n)` — two passes over at most `n - 1` houses
* **Space:** `O(1)`

## Notes / Tips

* This is the preferred solution.
* The `n == 1` check is required, because both ranges would be empty and return `0`.
* For `n = 2`, each range has one house, so the answer is `max(nums[0], nums[1])`.
* The same circular-to-linear reduction applies to other circular array problems, such as Gas Station style and circular subarray problems.

## Code

```cpp
class Solution {
public:
    int robRange(vector<int>& nums, int l, int r) {
        int prev1 = 0;
        int prev2 = 0;

        for (int i = l; i <= r; i++) {
            int cur = max(prev1, prev2 + nums[i]);
            prev2 = prev1;
            prev1 = cur;
        }

        return prev1;
    }

    int rob(vector<int>& nums) {
        int n = nums.size();

        if (n == 1) {
            return nums[0];
        }

        return max(robRange(nums, 0, n - 2), robRange(nums, 1, n - 1));
    }
};
```

---

# Approach Comparison

| Approach                       | Time     | Space  | Status      |
| ------------------------------ | -------: | -----: | ----------- |
| Recursion on Two Ranges        | `O(2^n)` | `O(n)` | Brute       |
| Memoization on Two Ranges      |   `O(n)` | `O(n)` | Better      |
| Tabulation on Two Ranges       |   `O(n)` | `O(n)` | Better      |
| Space-Optimized Two Passes     |   `O(n)` | `O(1)` | **Optimal** |

---

# Common Mistakes

* Forgetting the `n == 1` case, which returns `0` instead of `nums[0]`.
* Running a single linear pass over the whole array and ignoring that the first and last houses are adjacent.
* Reusing one memo array across both ranges.
* Using `dp[1] = nums[1]` instead of `max(nums[l], nums[l + 1])`.

---

# Key Template

### Circular to Linear Reduction

```cpp
if (n == 1) {
    return nums[0];
}

return max(robRange(nums, 0, n - 2), robRange(nums, 1, n - 1));
```

### Rolling Two-Variable DP over a Range

```cpp
int prev1 = 0;
int prev2 = 0;

for (int i = l; i <= r; i++) {
    int cur = max(prev1, prev2 + nums[i]);
    prev2 = prev1;
    prev1 = cur;
}

return prev1;
```

## Pattern Recognition

When you see:

```text
Circular array
+
Cannot pick adjacent elements
+
Maximize the total
```

Think:

```text
Recursion on the circle is awkward
        ↓
Better: split into two linear cases and solve each with DP
        ↓
Optimal: two rolling-variable passes
```

The key observation is:

> **The first and last houses cannot both be robbed, so the circular problem is the better of two linear House Robber problems: skip the first house or skip the last house.**