# LeetCode 3934 — Smallest Unique Subarray

## Metadata

* **LeetCode:** 3934
* **Problem:** Smallest Unique Subarray
* **Difficulty:** Hard
* **Topics:** Array, Hash Table, Binary Search, Rolling Hash, Suffix Array, Hash Function
* **Pattern:** Binary Search on Answer + Window Fingerprinting
* **Key Technique:** Uniqueness is monotone in length, so binary search the length and check each length in `O(n)` with a rolling hash (or use suffix array + LCP for a deterministic solution)
* **Optimal Complexity:** `O(n log n)` Time, `O(n)` Space

---

## Problem Statement

Given an integer array `nums`, return the minimum length of a subarray that is not identical to any other subarray in `nums`. Two subarrays are identical if they have the same length and the same elements in corresponding positions. Occurrences at different positions count separately, even if they overlap.

Constraints: `1 <= n <= 10^5`, `1 <= nums[i] <= 10^5`.

Key observations:

* The whole array (length `n`) appears exactly once, so the answer always exists and is at most `n`.
* If a subarray `U` of length `L` is unique, every longer window containing `U` is unique too. If such a window `W` equaled another window `W'`, then `W'` would contain a second copy of `U` at a different position, a contradiction.
* So "a unique subarray of length L exists" is `false ... false true ... true` as `L` grows, which allows binary search.

---

## Approaches

1. **Brute Force — Count Every Window for Every Length**
2. **Better — Binary Search on Length + Rolling Hash**
3. **Optimal (Deterministic) — Suffix Array + LCP**

---

# Approach 1 — Brute Force / Count Every Window for Every Length

## Idea

Try lengths `L = 1, 2, ..., n`. For each length, store every window in a map with its occurrence count, and return the first `L` where some window has count `1`.

## Dry Run

```text
nums = [1, 1, 2, 2, 1]
```

`L = 1`:

```text
[1] -> 3 times, [2] -> 2 times -> no unique window
```

`L = 2`:

```text
[1,1] -> 1, [1,2] -> 1, [2,2] -> 1, [2,1] -> 1 -> unique windows exist
```

Return `2`.

## Algorithm

1. For `L` from `1` to `n`:

   * Build a map from window (as a vector) to its count.
   * If any count equals `1`, return `L`.
2. Return `n`.

## Complexity

* **Time:** `O(n³)`

  * There are `n` lengths, up to `n` windows per length, and each window costs up to `O(n)` to build and compare.
* **Space:** `O(n²)`

  * The map can hold up to `n` windows of length up to `n`.

## Notes / Tips

* Correct but far too slow for `n = 10^5`; it is only a baseline for correctness.
* The only expensive part is identifying a window. A fingerprint computed in `O(1)` removes the extra factor of `n`.

## Code

```cpp
class Solution {
public:
    int smallestUniqueSubarray(vector<int>& nums) {
        int n = nums.size();

        for (int L = 1; L <= n; L++) {
            map<vector<int>, int> cnt;
            for (int i = 0; i + L <= n; i++) {
                cnt[vector<int>(nums.begin() + i, nums.begin() + i + L)]++;
            }
            for (auto& p : cnt) {
                if (p.second == 1) {
                    return L;
                }
            }
        }

        return n;
    }
};
```

---

# Approach 2 — Better / Binary Search on Length + Rolling Hash

## Idea

Use monotonicity to binary search the answer. For a fixed `L`, compute the hash of every window of length `L` in `O(1)` each using prefix hashes, count the hashes, and check whether any hash appears exactly once.

## Dry Run

```text
nums = [1, 1, 2, 2, 1], n = 5
```

```text
lo = 1, hi = 5
mid = 3: windows [1,1,2], [1,2,2], [2,2,1] all unique -> check true -> hi = 3
mid = 2: windows [1,1], [1,2], [2,2], [2,1] all unique -> check true -> hi = 2
mid = 1: [1] x3, [2] x2 -> check false -> lo = 2
lo == hi == 2 -> return 2
```

## Algorithm

1. Build `pre[i+1] = pre[i] * BASE + nums[i]` and `pw[i+1] = pw[i] * BASE` modulo `2^61 - 1`, with a random `BASE`.
2. Hash of window `[i, i+L)` is `pre[i+L] - pre[i] * pw[L]` (mod `MOD`).
3. `check(L)`: count all window hashes and return `true` if any count is `1`.
4. Set `lo = 1`, `hi = n`. While `lo < hi`: `mid = (lo + hi) / 2`; if `check(mid)` then `hi = mid`, else `lo = mid + 1`.
5. Return `lo`.

## Complexity

* **Time:** `O(n log n)`

  * `log n` binary search steps, each doing `O(n)` hash computations and map updates.
* **Space:** `O(n)`

  * For the `pre` and `pw` arrays and the per-check hash map.

## Notes / Tips

* Use `MOD = 2^61 - 1` with `__uint128_t` multiplication and a randomized base so collisions are negligible and anti-hash tests cannot target it.
* Single-modulus hashes like `1e9+7` with a fixed base are risky at `n = 10^5`; avoid them.
* The solution is probabilistic. The suffix array approach below is fully deterministic.
* The right bound is `n`, which is always a valid answer, so the search never needs a "not found" case.

## Code

```cpp
class Solution {
    typedef unsigned long long ull;
    static const ull MOD = (1ULL << 61) - 1;

    static ull mul(ull a, ull b) {
        __uint128_t t = (__uint128_t)a * b;
        ull r = (ull)(t & MOD) + (ull)(t >> 61);
        if (r >= MOD) r -= MOD;
        return r;
    }

public:
    int smallestUniqueSubarray(vector<int>& nums) {
        int n = nums.size();

        mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
        ull BASE = rng() % (MOD - 1000000) + 500000;

        vector<ull> pw(n + 1, 1), pre(n + 1, 0);
        for (int i = 0; i < n; i++) {
            pw[i + 1] = mul(pw[i], BASE);
            pre[i + 1] = (mul(pre[i], BASE) + nums[i]) % MOD;
        }

        auto check = [&](int L) {
            unordered_map<ull, int> cnt;
            cnt.reserve(n * 2);
            for (int i = 0; i + L <= n; i++) {
                ull h = (pre[i + L] + MOD - mul(pre[i], pw[L])) % MOD;
                cnt[h]++;
            }
            for (auto& p : cnt) {
                if (p.second == 1) {
                    return true;
                }
            }
            return false;
        };

        int lo = 1, hi = n;
        while (lo < hi) {
            int mid = (lo + hi) / 2;
            if (check(mid)) {
                hi = mid;
            } else {
                lo = mid + 1;
            }
        }

        return lo;
    }
};
```

---

# Approach 3 — Optimal (Deterministic) / Suffix Array + LCP

## Idea

For every start index `p`, find the shortest prefix of suffix `p` that no other suffix shares. That length is `1 + (longest common prefix of suffix p with any other suffix)`. In a suffix array, the longest common prefix with any other suffix is always achieved by an adjacent suffix, so only neighbouring LCP values matter.

## Dry Run

```text
nums = [1, 1, 2, 2, 1]
```

Sorted suffixes:

```text
rank 0: [1]           (start 4)
rank 1: [1,1,2,2,1]   (start 0)
rank 2: [1,2,2,1]     (start 1)
rank 3: [2,1]         (start 3)
rank 4: [2,2,1]       (start 2)
```

```text
sa  = [4, 0, 1, 3, 2]
lcp = [0, 1, 1, 0, 1, 0]   (lcp[r] = LCP of sa[r-1] and sa[r], lcp[n] = 0)
```

Check each rank:

```text
r=0, p=4: m = max(0,1) = 1 -> need 2 -> 4 + 2 = 6 > 5 -> invalid
r=1, p=0: m = max(1,1) = 1 -> need 2 -> 0 + 2 <= 5 -> valid -> ans = 2
r=2, p=1: m = max(1,0) = 1 -> need 2 -> valid -> ans stays 2
r=3, p=3: m = max(0,1) = 1 -> need 2 -> 3 + 2 = 5 <= 5 -> valid -> ans stays 2
r=4, p=2: m = max(1,0) = 1 -> need 2 -> valid -> ans stays 2
```

Return `2`.

## Algorithm

1. Build the suffix array `sa` and rank array `rk` by prefix doubling.
2. Build `lcp` with Kasai's algorithm, where `lcp[r]` is the LCP of `sa[r-1]` and `sa[r]`, and `lcp[n] = 0`.
3. For each rank `r`, let `p = sa[r]` and `m = max(lcp[r], lcp[r+1])`.
4. The shortest unique subarray starting at `p` has length `m + 1`. It is valid only if `p + m + 1 <= n`.
5. Return the minimum valid `m + 1`.

## Complexity

* **Time:** `O(n log² n)`

  * Prefix doubling runs `O(log n)` rounds, each with an `O(n log n)` sort. Radix sort in each round brings it to `O(n log n)`.
* **Space:** `O(n)`

  * For `sa`, `rk`, `tmp`, and `lcp`.

## Notes / Tips

* The validity check `p + m + 1 <= n` matters. A suffix that is a prefix of another suffix (like `[1]` above) has no unique extension inside the array.
* The suffix starting at index `0` has length `n` and its neighbours are shorter, so at least one candidate is always valid and the answer never exceeds `n`.
* Works directly on integer values, so no coordinate compression is required for values up to `10^5`.
* Kasai's loop keeps `h` from decreasing by more than `1` per step, which makes the LCP build `O(n)`.

## Code

```cpp
class Solution {
public:
    int smallestUniqueSubarray(vector<int>& nums) {
        int n = nums.size();

        vector<int> sa(n), rk(nums.begin(), nums.end()), tmp(n);
        iota(sa.begin(), sa.end(), 0);

        for (int k = 1;; k <<= 1) {
            auto cmp = [&](int a, int b) {
                if (rk[a] != rk[b]) return rk[a] < rk[b];
                int ra = a + k < n ? rk[a + k] : -1;
                int rb = b + k < n ? rk[b + k] : -1;
                return ra < rb;
            };

            sort(sa.begin(), sa.end(), cmp);

            tmp[sa[0]] = 0;
            for (int i = 1; i < n; i++) {
                tmp[sa[i]] = tmp[sa[i - 1]] + (cmp(sa[i - 1], sa[i]) ? 1 : 0);
            }
            rk = tmp;

            if (rk[sa[n - 1]] == n - 1) {
                break;
            }
        }

        vector<int> lcp(n + 1, 0);
        int h = 0;
        for (int i = 0; i < n; i++) {
            if (rk[i] > 0) {
                int j = sa[rk[i] - 1];
                while (i + h < n && j + h < n && nums[i + h] == nums[j + h]) {
                    h++;
                }
                lcp[rk[i]] = h;
                if (h > 0) h--;
            } else {
                h = 0;
            }
        }

        int ans = n;
        for (int r = 0; r < n; r++) {
            int p = sa[r];
            int need = max(lcp[r], lcp[r + 1]) + 1;
            if (p + need <= n) {
                ans = min(ans, need);
            }
        }

        return ans;
    }
};
```

---

## Key Template

```text
Binary search on length (monotone: unique at L => unique at L+1 for containing windows)

pre[i+1] = pre[i] * BASE + nums[i]        (mod 2^61 - 1, random BASE)
pw[i+1]  = pw[i] * BASE
hash(i, L) = pre[i+L] - pre[i] * pw[L]

check(L):
    count hash(i, L) for all i in [0, n-L]
    return any count == 1

lo = 1, hi = n
while lo < hi:
    mid = (lo + hi) / 2
    if check(mid): hi = mid
    else: lo = mid + 1
return lo

Deterministic alternative:
    build sa, rk, lcp (Kasai)
    for each rank r with p = sa[r]:
        need = max(lcp[r], lcp[r+1]) + 1
        if p + need <= n: ans = min(ans, need)
    return ans
```