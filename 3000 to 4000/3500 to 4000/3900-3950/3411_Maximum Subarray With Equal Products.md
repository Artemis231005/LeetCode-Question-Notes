# LeetCode 3411 — Maximum Subarray With Equal Products

## Metadata

* **LeetCode:** 3411
* **Problem:** Maximum Subarray With Equal Products
* **Difficulty:** Easy
* **Topics:** Array, Math, Number Theory, Sliding Window
* **Pattern:** Reduce the Algebraic Condition to a Simple Window Invariant
* **Key Technique:** `prod == lcm * gcd` holds for every subarray of length 2, and for length `>= 3` it holds exactly when the elements are pairwise coprime, so a sliding window over the primes `2, 3, 5, 7` solves it
* **Optimal Complexity:** `O(n)` Time, `O(1)` Space

---

## Problem Statement

Given an array of positive integers `nums`, an array `arr` is product equivalent if `prod(arr) == lcm(arr) * gcd(arr)`. Return the length of the longest product equivalent subarray of `nums`.

Constraints: `2 <= n <= 100`, `1 <= nums[i] <= 10`.

---

## Key observations:

* Looking at one prime `p` with exponents `e_1, ..., e_m` across the `m` elements, `prod` contributes `sum(e_i)`, while `lcm * gcd` contributes `max(e_i) + min(e_i)`. The condition needs `sum(e_i) = max + min` for every prime.
* For `m = 2` this is always true, so every subarray of length 2 is valid.
* For `m >= 3` it forces all middle exponents (and hence the minimum) to be `0`. Each prime divides at most one element, which means the elements are pairwise coprime.
* For `m = 1` it holds only when the element is `1` (`x = x * x`), which is already covered by any length-2 subarray.
* Pairwise coprime implies `gcd = 1` and `lcm = prod`, so the condition holds. The converse was shown above.
* Since `nums[i] <= 10`, the only primes that matter are `2, 3, 5, 7`.
* Bound for brute force: `lcm <= 2520` and `gcd <= 10`, so `lcm * gcd <= 25200`. Because every element is `>= 1`, `prod` never decreases as a subarray grows, so once `prod > 25200` no longer subarray from that start can qualify. This also prevents overflow, since the raw product can reach `10^100`.

---

## Approaches

1. **Brute Force — Recompute prod, gcd, lcm for Every Subarray**
2. **Better — Incremental prod / gcd / lcm with Early Break**
3. **Optimal — Sliding Window on Pairwise Coprime Elements**

---

# Approach 1 — Brute Force / Recompute prod, gcd, lcm for Every Subarray

## Idea

Enumerate every subarray `[i..j]`, compute its product, gcd and lcm from scratch, and keep the longest one where `prod == lcm * gcd`.

## Dry Run

```text
nums = [2, 3, 4, 5, 6]
```

```text
[2,3]       -> prod = 6,   gcd = 1, lcm = 6   -> 6 == 6   -> valid (len 2)
[3,4,5]     -> prod = 60,  gcd = 1, lcm = 60  -> 60 == 60 -> valid (len 3)
[3,4,5,6]   -> prod = 360, gcd = 1, lcm = 60  -> 360 != 60 -> invalid
[2,3,4,5,6] -> prod = 720, gcd = 1, lcm = 60  -> invalid
```

Longest valid length is `3`.

## Algorithm

1. For every `i` and `j >= i`, set `prod = 1`, `g = 0`, `l = 1`.
2. For `k` from `i` to `j`: multiply `prod` by `nums[k]`, update `g = gcd(g, nums[k])` and `l = lcm(l, nums[k])`. If `prod > 25200`, mark the subarray invalid and stop.
3. If the subarray is not invalid and `prod == l * g`, update `ans = max(ans, j - i + 1)`.
4. Return `ans`.

## Complexity

* **Time:** `O(n³ log V)`

  * Two nested loops pick the subarray and an inner loop recomputes the three values, each gcd/lcm step costing `O(log V)` with `V = 10`.
* **Space:** `O(1)`

  * Only running variables.

## Notes / Tips

* The `25200` cap is required for correctness, not just speed, because the unbounded product overflows `long long`.
* Fine for `n <= 100`, but it recomputes everything from scratch for each `j`, even though the subarray `[i..j]` extends `[i..j-1]` by a single element.

## Code

```cpp
class Solution {
public:
    int maxLength(vector<int>& nums) {
        const long long LIMIT = 25200;
        int n = nums.size();
        int ans = 0;

        for (int i = 0; i < n; i++) {
            for (int j = i; j < n; j++) {
                long long prod = 1, g = 0, l = 1;
                bool over = false;

                for (int k = i; k <= j; k++) {
                    prod *= nums[k];
                    if (prod > LIMIT) {
                        over = true;
                        break;
                    }
                    g = gcd(g, (long long)nums[k]);
                    l = lcm(l, (long long)nums[k]);
                }

                if (!over && prod == l * g) {
                    ans = max(ans, j - i + 1);
                }
            }
        }

        return ans;
    }
};
```

---

# Approach 2 — Better / Incremental prod, gcd, lcm with Early Break

## Idea

Fix the start `i` and extend `j` one element at a time, updating `prod`, `gcd` and `lcm` in `O(log V)` instead of recomputing. Stop extending as soon as `prod` exceeds `25200`, since it can never come back down.

## Dry Run

```text
nums = [2, 3, 4, 5, 6], i = 1
```

```text
j=1: prod = 3,   g = 3, l = 3   -> 3 != 9
j=2: prod = 12,  g = 1, l = 12  -> 12 == 12 -> ans = 2
j=3: prod = 60,  g = 1, l = 60  -> 60 == 60 -> ans = 3
j=4: prod = 360, g = 1, l = 60  -> 360 != 60
```

Other starts give at most length `2`, so the answer is `3`.

## Algorithm

1. For each `i` from `0` to `n-1`, set `prod = 1`, `g = 0`, `l = 1`.
2. For `j` from `i` to `n-1`:

   * `prod *= nums[j]`; if `prod > 25200`, break.
   * `g = gcd(g, nums[j])`, `l = lcm(l, nums[j])`.
   * If `prod == g * l`, update `ans = max(ans, j - i + 1)`.
3. Return `ans`.

## Complexity

* **Time:** `O(n² log V)`

  * Each start extends at most `n` elements with an `O(log V)` update; elements `>= 2` double the product, so the loop breaks quickly unless the array is mostly `1`s.
* **Space:** `O(1)`

  * Only running variables.

## Notes / Tips

* Running values are the natural incremental form: `gcd(g, x)` and `lcm(l, x)` fold in one element at a time.
* The cap check must come before the equality check, otherwise `prod` can overflow on later iterations.
* Still treats the problem as a pure number computation and never uses the structure of the condition.

## Code

```cpp
class Solution {
public:
    int maxLength(vector<int>& nums) {
        const long long LIMIT = 25200;
        int n = nums.size();
        int ans = 0;

        for (int i = 0; i < n; i++) {
            long long prod = 1, g = 0, l = 1;

            for (int j = i; j < n; j++) {
                prod *= nums[j];
                if (prod > LIMIT) {
                    break;
                }
                g = gcd(g, (long long)nums[j]);
                l = lcm(l, (long long)nums[j]);

                if (prod == g * l) {
                    ans = max(ans, j - i + 1);
                }
            }
        }

        return ans;
    }
};
```

---

# Approach 3 — Optimal / Sliding Window on Pairwise Coprime Elements

## Idea

Every subarray of length `2` is valid, and every longer valid subarray is pairwise coprime. So the answer is `max(2, longest pairwise coprime window)`. Keep a window and, for each of the primes `2, 3, 5, 7`, a count of how many window elements are divisible by it. A new element conflicts with the window if it shares a prime that already has a positive count.

## Dry Run

```text
nums = [1, 2, 3, 1, 4, 5, 1]
```

```text
r=0: add 1                      -> window [1]                 len 1
r=1: add 2                      -> window [1,2]               len 2
r=2: add 3                      -> window [1,2,3]             len 3
r=3: add 1                      -> window [1,2,3,1]           len 4
r=4: 4 shares 2 with 2          -> remove 1, remove 2
                                -> window [3,1], add 4        -> [3,1,4]
r=5: add 5                      -> window [3,1,4,5]           len 4
r=6: add 1                      -> window [3,1,4,5,1]         len 5
```

Return `max(2, 5) = 5`.

## Algorithm

1. Keep `cnt[p]` for `p` in `{2, 3, 5, 7}` and a left pointer `l = 0`; start with `ans = 2`.
2. For each right index `r`:

   * While `nums[r]` is divisible by some prime `p` with `cnt[p] > 0`, remove `nums[l]` (decrement the counts of its primes) and advance `l`.
   * Add `nums[r]` (increment the counts of its primes).
   * Update `ans = max(ans, r - l + 1)`.
3. Return `ans`.

## Complexity

* **Time:** `O(n)`

  * Each index enters and leaves the window once, and each step touches only 4 primes.
* **Space:** `O(1)`

  * Four counters.

## Notes / Tips

* `ans` starts at `2` because `n >= 2` and every pair of adjacent elements is valid, even when they share factors (for example `[2, 4]`: `8 = 4 * 2`).
* `1` has no prime factors, so it never conflicts, and repeated `1`s are allowed in a window.
* Counts per prime (not a boolean mask) are needed, because removing one element must not clear a prime that another window element still carries.
* This relies on `nums[i] <= 10`, so only four primes exist. For larger values, use a prime factorization or a gcd check against the window instead.

## Code

```cpp
class Solution {
public:
    int maxLength(vector<int>& nums) {
        int n = nums.size();
        int primes[4] = {2, 3, 5, 7};
        int cnt[4] = {0, 0, 0, 0};

        auto conflict = [&](int x) {
            for (int p = 0; p < 4; p++) {
                if (x % primes[p] == 0 && cnt[p] > 0) {
                    return true;
                }
            }
            return false;
        };

        auto update = [&](int x, int delta) {
            for (int p = 0; p < 4; p++) {
                if (x % primes[p] == 0) {
                    cnt[p] += delta;
                }
            }
        };

        int ans = 2;
        int l = 0;

        for (int r = 0; r < n; r++) {
            while (conflict(nums[r])) {
                update(nums[l], -1);
                l++;
            }
            update(nums[r], 1);
            ans = max(ans, r - l + 1);
        }

        return ans;
    }
};
```

---

## Key Template

```text
Condition: prod(arr) == lcm(arr) * gcd(arr)
    length 2  -> always true
    length >= 3 -> true iff elements are pairwise coprime
    length 1  -> true iff element == 1 (covered by length 2)

Brute force bound: lcm <= 2520, gcd <= 10 -> prod must stay <= 25200 (break otherwise)

Sliding window over primes {2, 3, 5, 7}:
cnt[p] = number of window elements divisible by p
ans = 2, l = 0
for r from 0 to n-1:
    while any prime p divides nums[r] with cnt[p] > 0:
        remove nums[l] from cnt
        l++
    add nums[r] to cnt
    ans = max(ans, r - l + 1)
return ans
```