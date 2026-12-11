# LeetCode 1352 — Product of the Last K Numbers

## Metadata

* **LeetCode:** 1352
* **Problem:** Product of the Last K Numbers
* **Difficulty:** Medium
* **Topics:** Array, Math, Design, Data Stream, Prefix Sum
* **Pattern:** Prefix Product with Reset on Zero
* **Key Technique:** Store running prefix products, and clear them whenever a `0` arrives, so the product of the last `k` numbers is one division of two prefix values (or `0` if a zero lies inside the last `k`)
* **Optimal Complexity:** `O(1)` Time per `add` and per `getProduct`, `O(n)` Space

---

## Problem Statement

Design a class `ProductOfNumbers` that accepts a stream of integers:

* `add(num)` appends `num` to the stream.
* `getProduct(k)` returns the product of the last `k` numbers in the stream. It is guaranteed that at least `k` numbers exist.

Constraints: `0 <= num <= 100`, `1 <= k <= 4 * 10^4`, at most `4 * 10^4` calls in total, and the product of any contiguous sequence fits in a 32-bit integer.

Follow-up: make both `add` and `getProduct` run in `O(1)`.

Key observations:

* This is the prefix sum idea applied to multiplication: `product(l..r) = prefix[r] / prefix[l-1]`.
* Division breaks down when a prefix product is `0`, because every later prefix would also be `0` and the division is undefined.
* Fix: a `0` wipes out everything before it. Any query that reaches back past the most recent `0` has answer `0`, and any query that stays after it only needs numbers from after that `0`. So clear the prefix list on every `0`.
* After a reset, all stored numbers are non-zero (`>= 1`), so the division is exact and well defined.

---

## Approaches

1. **Brute Force — Store the Stream, Multiply the Last K**
2. **Optimal — Prefix Products with Reset on Zero**

---

# Approach 1 — Brute Force / Store the Stream, Multiply the Last K

## Idea

Keep every number in an array. For `getProduct(k)`, multiply the last `k` entries directly.

## Dry Run

```text
add 3, add 0, add 2, add 5, add 4  ->  stream = [3, 0, 2, 5, 4]
```

```text
getProduct(2) = 5 * 4         = 20
getProduct(3) = 2 * 5 * 4     = 40
getProduct(4) = 0 * 2 * 5 * 4 = 0
add 8  ->  stream = [3, 0, 2, 5, 4, 8]
getProduct(2) = 4 * 8         = 32
```

## Algorithm

1. `add(num)`: append `num` to the array.
2. `getProduct(k)`: set `p = 1`, multiply `p` by each of the last `k` elements, and return `p`.

## Complexity

* **Time:** `O(1)` for `add`, `O(k)` for `getProduct`

  * Each query walks the last `k` elements, so `4 * 10^4` queries with `k` near `4 * 10^4` reach about `1.6 * 10^9` operations in the worst case.
* **Space:** `O(n)`

  * The whole stream is stored.

## Notes / Tips

* Correct and simple, but it fails the follow-up and can be too slow on adversarial inputs.
* The same last `k` numbers get multiplied again and again across queries, which is exactly what a prefix structure removes.

## Code

```cpp
class ProductOfNumbers {
    vector<int> a;

public:
    ProductOfNumbers() {}

    void add(int num) {
        a.push_back(num);
    }

    int getProduct(int k) {
        int n = a.size();
        int p = 1;
        for (int i = n - k; i < n; i++) {
            p *= a[i];
        }
        return p;
    }
};
```

---

# Approach 2 — Optimal / Prefix Products with Reset on Zero

## Idea

Maintain `prefix`, where `prefix[i]` is the product of the first `i` numbers added since the last `0`, with `prefix[0] = 1`. On `add(0)`, reset `prefix` to `[1]`. On `getProduct(k)`, if `k` reaches back to or past the last `0`, return `0`; otherwise return `prefix.back() / prefix[size - 1 - k]`.

## Dry Run

```text
add 3 -> prefix = [1, 3]
add 0 -> reset -> prefix = [1]
add 2 -> prefix = [1, 2]
add 5 -> prefix = [1, 2, 10]
add 4 -> prefix = [1, 2, 10, 40]
```

```text
getProduct(2): size = 4, k = 2 < 4 -> 40 / prefix[4 - 1 - 2] = 40 / 2  = 20
getProduct(3): size = 4, k = 3 < 4 -> 40 / prefix[0]         = 40 / 1  = 40
getProduct(4): size = 4, k = 4 >= 4 -> a zero is inside      -> 0
```

```text
add 8 -> prefix = [1, 2, 10, 40, 320]
getProduct(2): size = 5, k = 2 < 5 -> 320 / prefix[5 - 1 - 2] = 320 / 10 = 32
```

## Algorithm

1. Initialize `prefix = [1]`.
2. `add(num)`:

   * If `num == 0`, set `prefix = [1]`.
   * Otherwise, push `prefix.back() * num`.
3. `getProduct(k)`:

   * Let `size = prefix.size()`. The number of elements since the last `0` is `size - 1`.
   * If `k >= size`, return `0`.
   * Otherwise return `prefix.back() / prefix[size - 1 - k]`.

## Complexity

* **Time:** `O(1)` for both `add` and `getProduct`

  * `add` is one push or one clear (amortized `O(1)`), and `getProduct` is one comparison and one division.
* **Space:** `O(n)`

  * The prefix array holds at most one entry per number since the last `0`.

## Notes / Tips

* `k >= size` is the zero check: only `size - 1` numbers exist since the last `0`, so `k > size - 1` means the window includes the `0`.
* Every stored value after a reset is a product of numbers `>= 1`, so `prefix[i]` is never `0` and the integer division is exact.
* The problem guarantees any contiguous product fits in a 32-bit integer, so plain `int` is safe for `prefix`.
* Alternative without resetting: store prefix products that treat `0` as `1`, and track the index of the last `0`. If `k` covers that index return `0`, otherwise divide. It behaves the same but keeps the whole history.
* The reset also keeps the array small, since long non-zero runs are the only thing stored.

## Code

```cpp
class ProductOfNumbers {
    vector<int> prefix;

public:
    ProductOfNumbers() {
        prefix.push_back(1);
    }

    void add(int num) {
        if (num == 0) {
            prefix.clear();
            prefix.push_back(1);
        } else {
            prefix.push_back(prefix.back() * num);
        }
    }

    int getProduct(int k) {
        int size = prefix.size();
        if (k >= size) {
            return 0;
        }
        return prefix.back() / prefix[size - 1 - k];
    }
};
```

---

## Key Template

```text
prefix = [1]

add(num):
    if num == 0:
        prefix = [1]
    else:
        prefix.push(prefix.back() * num)

getProduct(k):
    size = prefix.size()
    if k >= size:
        return 0
    return prefix.back() / prefix[size - 1 - k]
```