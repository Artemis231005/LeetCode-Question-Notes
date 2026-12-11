# LeetCode 322 — Coin Change

## Metadata

* **LeetCode:** 322
* **Problem:** Coin Change
* **Difficulty:** Medium
* **Topics:** Array, Dynamic Programming, Breadth-First Search, Knapsack Problem, Complete Knapsack
* **Pattern:** Unbounded Knapsack (Minimum Items to Reach a Target)
* **Key Technique:** `dp[x]` is the fewest coins to make amount `x`, built from `dp[x - coin] + 1` over all coins, with `dp[0] = 0`
* **Optimal Complexity:** `O(amount * n)` Time, `O(amount)` Space

---

## Problem Statement

Given an integer array `coins` of denominations and an integer `amount`, return the fewest number of coins needed to make up `amount`. If it cannot be made up by any combination of the coins, return `-1`. Each coin denomination can be used any number of times.

Constraints: `1 <= coins.length <= 12`, `1 <= coins[i] <= 2^31 - 1`, `0 <= amount <= 10^4`.

Key observations:

* Greedy (always take the largest coin) is wrong. For `coins = [1, 3, 4]` and `amount = 6`, greedy gives `4 + 1 + 1` (3 coins), but the best is `3 + 3` (2 coins).
* The problem has optimal substructure: the best way to make `x` ends with some coin `c`, and the rest must be the best way to make `x - c`.
* Recurrence: `f(x) = 1 + min(f(x - c))` over all coins `c <= x`, with `f(0) = 0`, and `f(x) = infinity` when no coin works.
* Many different coin sequences reach the same remaining amount, so subproblems overlap heavily and memoization or tabulation is needed.
* A coin can be larger than `amount` (up to `2^31 - 1`), so always compare `coin <= x` before subtracting.
* `amount = 0` needs `0` coins.

---

## Approaches

1. **Brute Force — Plain Recursion Over All Coin Choices**
2. **Better — Top-Down DP (Memoization)**
3. **Optimal — Bottom-Up DP (Tabulation)**

---

# Approach 1 — Brute Force / Plain Recursion Over All Coin Choices

## Idea

Define `solve(rem)` as the fewest coins to make `rem`. Try every coin as the next one, recurse on the remaining amount, and take the minimum.

## Dry Run

```text
coins = [1, 2, 5], amount = 3
```

```text
solve(3) = 1 + min(solve(2), solve(1), solve(-2))
solve(2) = 1 + min(solve(1), solve(0), solve(-3))
solve(1) = 1 + min(solve(0), solve(-1), solve(-4))
solve(0) = 0
solve(-k) = INF

solve(1) = 1 + 0 = 1
solve(2) = 1 + min(1, 0) = 1
solve(3) = 1 + min(1, 1) = 2
```

`solve(1)` is computed several times, which is the overlap that makes this approach slow.

## Algorithm

1. If `rem == 0`, return `0`. If `rem < 0`, return `INF`.
2. For each coin `c`, compute `1 + solve(rem - c)` and keep the minimum.
3. At the top level, return `-1` if the result is `INF`, otherwise return the result.

## Complexity

* **Time:** `O(n^amount)` in the worst case

  * Each call branches into up to `n` calls, and the recursion depth can reach `amount` (when the coin `1` is used repeatedly).
* **Space:** `O(amount)`

  * Recursion stack depth.

## Notes / Tips

* Correct but exponential, so it times out on larger inputs.
* The same remaining amount is reached through many different coin orders, which is what the next approach caches.

## Code

```cpp
class Solution {
    const int INF = 1e9;

    int solve(vector<int>& coins, int rem) {
        if (rem == 0) return 0;
        if (rem < 0) return INF;

        int best = INF;
        for (int c : coins) {
            best = min(best, 1 + solve(coins, rem - c));
        }
        return best;
    }

public:
    int coinChange(vector<int>& coins, int amount) {
        int ans = solve(coins, amount);
        return ans >= INF ? -1 : ans;
    }
};
```

---

# Approach 2 — Better / Top-Down DP (Memoization)

## Idea

Keep the same recursion but store `solve(rem)` the first time it is computed, so each remaining amount is solved once.

## Dry Run

```text
coins = [1, 2, 5], amount = 3, memo initially empty
```

```text
solve(3): needs solve(2), solve(1)
  solve(2): needs solve(1), solve(0)
    solve(1): needs solve(0) = 0 -> memo[1] = 1
    solve(0) = 0
    memo[2] = 1 + min(memo[1], 0) = 1
  solve(1): already in memo -> 1
  memo[3] = 1 + min(memo[2], memo[1]) = 2
```

Return `2`.

## Algorithm

1. Create `memo[0..amount]`, initialized to "not computed".
2. `solve(rem)`:

   * If `rem < 0`, return `INF`. If `rem == 0`, return `0`.
   * If `memo[rem]` is computed, return it.
   * Compute `best = min(1 + solve(rem - c))` over all coins and store it in `memo[rem]`.
3. Return `-1` if `solve(amount)` is `INF`, otherwise return it.

## Complexity

* **Time:** `O(amount * n)`

  * There are `amount + 1` distinct states, each trying `n` coins once.
* **Space:** `O(amount)`

  * Memo table plus recursion stack of depth up to `amount`.

## Notes / Tips

* Use a sentinel like `-2` for "not computed", because `INF` is a legitimate cached answer for unreachable amounts.
* Cache unreachable results too, otherwise those states are recomputed repeatedly.
* Recursion depth can reach `10^4` when coin `1` exists, which is usually fine but is the reason to prefer tabulation.

## Code

```cpp
class Solution {
    const int INF = 1e9;
    vector<int> memo;

    int solve(vector<int>& coins, int rem) {
        if (rem < 0) return INF;
        if (rem == 0) return 0;
        if (memo[rem] != -2) return memo[rem];

        int best = INF;
        for (int c : coins) {
            best = min(best, 1 + solve(coins, rem - c));
        }
        return memo[rem] = best;
    }

public:
    int coinChange(vector<int>& coins, int amount) {
        memo.assign(amount + 1, -2);
        int ans = solve(coins, amount);
        return ans >= INF ? -1 : ans;
    }
};
```

---

# Approach 3 — Optimal / Bottom-Up DP (Tabulation)

## Idea

Fill `dp[0..amount]` in increasing order of amount, where `dp[x]` is the fewest coins to make `x`. Every `dp[x - coin]` needed for `dp[x]` is already final when `x` is processed.

## Dry Run

```text
coins = [1, 2, 5], amount = 11, INF = amount + 1 = 12
```

```text
dp[0]  = 0
dp[1]  = dp[0] + 1 = 1
dp[2]  = min(dp[1] + 1, dp[0] + 1) = 1
dp[3]  = min(dp[2] + 1, dp[1] + 1) = 2
dp[4]  = min(dp[3] + 1, dp[2] + 1) = 2
dp[5]  = min(dp[4] + 1, dp[3] + 1, dp[0] + 1) = 1
dp[6]  = min(dp[5] + 1, dp[4] + 1, dp[1] + 1) = 2
dp[7]  = min(dp[6] + 1, dp[5] + 1, dp[2] + 1) = 2
dp[8]  = min(dp[7] + 1, dp[6] + 1, dp[3] + 1) = 3
dp[9]  = min(dp[8] + 1, dp[7] + 1, dp[4] + 1) = 3
dp[10] = min(dp[9] + 1, dp[8] + 1, dp[5] + 1) = 2
dp[11] = min(dp[10] + 1, dp[9] + 1, dp[6] + 1) = 3
```

Return `3` (`5 + 5 + 1`).

```text
coins = [2], amount = 3
dp[0] = 0, dp[1] = INF, dp[2] = 1, dp[3] = INF -> return -1
```

## Algorithm

1. Create `dp` of size `amount + 1`, filled with `amount + 1` (acts as infinity), and set `dp[0] = 0`.
2. For `x` from `1` to `amount`:

   * For each coin `c` with `c <= x`, set `dp[x] = min(dp[x], dp[x - c] + 1)`.
3. If `dp[amount] > amount`, return `-1`; otherwise return `dp[amount]`.

## Complexity

* **Time:** `O(amount * n)`

  * Two nested loops: `amount` states times `n` coins.
* **Space:** `O(amount)`

  * One DP array.

## Notes / Tips

* `amount + 1` works as infinity because no valid answer can exceed `amount` coins (each coin is worth at least `1`). This avoids `INT_MAX` overflow when adding `1`.
* The check `c <= x` must come first, since coins can be as large as `2^31 - 1`, and it also prevents a negative index.
* Equivalent loop order: iterate coins in the outer loop and amounts in the inner loop. Both work for the minimum-coins version, because order of coins does not matter here (unlike counting combinations versus permutations).
* BFS also works: treat amounts as nodes and each coin as an edge, and the first time `amount` is reached gives the fewest coins. It has the same worst-case complexity.
* This is the standard unbounded knapsack template: the same pattern solves "minimum number of items to hit an exact target".

## Code

```cpp
class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {
        vector<int> dp(amount + 1, amount + 1);
        dp[0] = 0;

        for (int x = 1; x <= amount; x++) {
            for (int c : coins) {
                if (c <= x) {
                    dp[x] = min(dp[x], dp[x - c] + 1);
                }
            }
        }

        return dp[amount] > amount ? -1 : dp[amount];
    }
};
```

---

## Key Template

```text
dp[0] = 0
dp[x] = INF for x in 1..amount        (INF = amount + 1)

for x from 1 to amount:
    for each coin c:
        if c <= x:
            dp[x] = min(dp[x], dp[x - c] + 1)

return dp[amount] > amount ? -1 : dp[amount]
```