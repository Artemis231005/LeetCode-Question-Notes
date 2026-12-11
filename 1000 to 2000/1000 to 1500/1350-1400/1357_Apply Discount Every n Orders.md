# LeetCode 1357 — Apply Discount Every n Orders

## Metadata

* **LeetCode:** 1357
* **Problem:** Apply Discount Every n Orders
* **Difficulty:** Medium
* **Topics:** Array, Hash Table, Design
* **Pattern:** Class Design with Hash Lookup and Counter
* **Key Pattern:** Store product prices for O(1) lookup, and use a customer counter with modulo to detect every n-th customer
* **Key Template:** Price Lookup Table + Counter Modulo
* **Key Technique:** Precompute `product → price` in the constructor and apply `total * (100 - discount) / 100` when `count % n == 0`
* **Optimal Complexity:** `O(P)` time per `getBill` call (P = products in the order), `O(M)` space (M = products in the store)

---

# Problem Summary

A supermarket gives a discount to every `n`-th customer.

```text
Cashier(n, discount, products, prices)
getBill(product[], amount[]) → bill for the current customer
```

* `products[i]` has price `prices[i]`.
* The customer buys `amount[j]` units of `product[j]`.
* Every `n`-th customer receives a discount of `discount` percent on the whole bill.

```text
bill = total
bill = total × (100 − discount) / 100    (for every n-th customer)
```


### Example

```text
n = 3, discount = 50
products = [1,2,3,4,5,6,7]
prices   = [100,200,300,400,300,200,100]
```

```text
getBill([1,2], [1,2])                   → 500.0
getBill([3,7], [10,10])                 → 4000.0
getBill([1,2,3,4,5,6,7], [1,1,1,1,1,1,1]) → 800.0   (3rd customer, 50% off 1600)
```

---

# Approaches

1. **Brute Force — Linear Search for Each Product Price**
2. **Better — HashMap Price Lookup**
3. **Optimal — Direct-Address Array Price Lookup**

---

# Approach 1 — Brute Force / Linear Search for Each Product Price

## Idea

Keep the original `products` and `prices` arrays. For every item in the order, scan `products` to find its index, then read the matching price.

Track the number of customers served. Every `n`-th customer gets the discount.

## Dry Run

```text
n = 3, discount = 50
products = [1,2,3], prices = [100,200,300]
```

Customer 1:

```text
getBill([1,2], [1,2])
product 1 → scan → index 0 → price 100 → 1 × 100 = 100
product 2 → scan → index 1 → price 200 → 2 × 200 = 400
total = 500
count = 1, 1 % 3 != 0 → no discount
```

Result:

```text
500.0
```

Customer 3:

```text
getBill([1,2,3], [1,1,1])
total = 100 + 200 + 300 = 600
count = 3, 3 % 3 == 0 → discount
bill = 600 × (100 − 50) / 100 = 300
```

Result:

```text
300.0
```

## Algorithm

1. In the constructor, store `n`, `discount`, `products` and `prices`, and set `count = 0`.
2. In `getBill`, increment `count`.
3. For each item in the order:

   * Scan `products` to find its index.
   * Add `prices[index] × amount` to `total`.
4. If `count % n == 0`, apply the discount.
5. Return the bill.

## Complexity

Let `P` be the number of items in the order and `M` the number of store products.

* **Time:** `O(P × M)` per `getBill` call
* **Space:** `O(M)`

## Notes / Tips

* Simple and fine for the given constraints (`P, M <= 200`).
* The repeated scan is the wasted work that the next approaches remove.

## Code

```cpp
class Cashier {
    int n, discount, count;
    vector<int> products, prices;

public:
    Cashier(int n, int discount, vector<int>& products, vector<int>& prices) {
        this->n = n;
        this->discount = discount;
        this->products = products;
        this->prices = prices;
        count = 0;
    }

    double getBill(vector<int> product, vector<int> amount) {
        count++;
        long long total = 0;

        for (int i = 0; i < product.size(); i++) {
            for (int j = 0; j < products.size(); j++) {
                if (products[j] == product[i]) {
                    total += (long long)prices[j] * amount[i];
                    break;
                }
            }
        }

        if (count % n == 0) {
            return total * (100 - discount) / 100.0;
        }

        return (double)total;
    }
};
```

---

# Approach 2 — Better / HashMap Price Lookup

## Idea

Build a hash map from `product → price` once in the constructor. Each lookup then takes `O(1)` on average, so a bill needs only one pass over the order.

## Dry Run

```text
n = 3, discount = 50
priceOf = {1:100, 2:200, 3:300}
```

Customer 1:

```text
getBill([1,2], [1,2])
priceOf[1] × 1 = 100
priceOf[2] × 2 = 400
total = 500
count = 1 → no discount
```

Result:

```text
500.0
```

Customer 3:

```text
getBill([1,2,3], [1,1,1])
total = 100 + 200 + 300 = 600
count = 3 → 3 % 3 == 0
bill = 600 × 50 / 100 = 300
```

Result:

```text
300.0
```

## Algorithm

1. In the constructor, fill `priceOf[products[i]] = prices[i]` and set `count = 0`.
2. In `getBill`, increment `count`.
3. Sum `priceOf[product[i]] × amount[i]` over the order.
4. If `count % n == 0`, multiply the total by `(100 − discount) / 100`.
5. Return the result.

## Complexity

* **Time:** `O(P)` per `getBill` call on average
* **Space:** `O(M)`

## Notes / Tips

* Standard design-problem pattern: precompute in the constructor, answer queries quickly.
* Use `100.0` or a `double` cast, because integer division by `100` would lose the fraction.

## Code

```cpp
class Cashier {
    int n, discount, count;
    unordered_map<int, int> priceOf;

public:
    Cashier(int n, int discount, vector<int>& products, vector<int>& prices) {
        this->n = n;
        this->discount = discount;
        count = 0;

        for (int i = 0; i < products.size(); i++) {
            priceOf[products[i]] = prices[i];
        }
    }

    double getBill(vector<int> product, vector<int> amount) {
        count++;
        long long total = 0;

        for (int i = 0; i < product.size(); i++) {
            total += (long long)priceOf[product[i]] * amount[i];
        }

        if (count % n == 0) {
            return total * (100 - discount) / 100.0;
        }

        return (double)total;
    }
};
```

---

# Approach 3 — Optimal / Direct-Address Array Price Lookup

## Idea

Product ids are bounded by `200`, so a plain array of size `201` can replace the hash map.

```text
price[productId] = price of that product
```

Lookups become true `O(1)` with no hashing overhead.

## Dry Run

```text
n = 3, discount = 50
price[1] = 100, price[2] = 200, price[3] = 300
```

Customer 2:

```text
getBill([3], [2])
price[3] × 2 = 600
total = 600
count = 2 → 2 % 3 != 0 → no discount
```

Result:

```text
600.0
```

Customer 3:

```text
getBill([1,2], [3,1])
price[1] × 3 = 300
price[2] × 1 = 200
total = 500
count = 3 → discount
bill = 500 × 50 / 100 = 250
```

Result:

```text
250.0
```

## Algorithm

1. In the constructor, create `price[201]` and set `price[products[i]] = prices[i]`.
2. Initialize `count = 0`.
3. In `getBill`, increment `count`.
4. Sum `price[product[i]] × amount[i]` over the order.
5. If `count % n == 0`, apply `(100 − discount) / 100`.
6. Return the bill.

## Complexity

* **Time:** `O(P)` per `getBill` call
* **Space:** `O(1)` extra — the array has a fixed size of `201`

## Notes / Tips

* Works because product ids are in `[1, 200]`.
* If ids were unbounded, fall back to the hash map from Approach 2.
* The maximum possible total is `200 × 1000 × 1000 = 2 × 10^8`, which fits in `int`, but `long long` is a safe habit.

## Code

```cpp
class Cashier {
    int n, discount, count;
    int price[201];

public:
    Cashier(int n, int discount, vector<int>& products, vector<int>& prices) {
        this->n = n;
        this->discount = discount;
        count = 0;

        for (int i = 0; i < 201; i++) {
            price[i] = 0;
        }

        for (int i = 0; i < products.size(); i++) {
            price[products[i]] = prices[i];
        }
    }

    double getBill(vector<int> product, vector<int> amount) {
        count++;
        long long total = 0;

        for (int i = 0; i < product.size(); i++) {
            total += (long long)price[product[i]] * amount[i];
        }

        if (count % n == 0) {
            return total * (100 - discount) / 100.0;
        }

        return (double)total;
    }
};
```

---

# Approach Comparison

| Approach                   | Time per getBill | Space  | Status      |
| -------------------------- | ---------------: | -----: | ----------- |
| Linear Search per Product  |      `O(P × M)`  | `O(M)` | Brute       |
| HashMap Price Lookup       |          `O(P)`  | `O(M)` | Better      |
| Direct-Address Array       |          `O(P)`  | `O(1)` | **Optimal** |

Where `P` is the number of items in the order and `M` is the number of store products.

---

# Common Mistakes

* Using integer division such as `discount / 100`, which becomes `0` for any discount below `100`.
* Applying the discount to every customer instead of only when `count % n == 0`.
* Forgetting to increment `count` on every call, including customers that happen to have a small order.
* Mixing up the discount formula: the customer pays `(100 − discount)` percent, not `discount` percent.

---

# Key Template

### Price Lookup Table

```cpp
unordered_map<int, int> priceOf;

for (int i = 0; i < products.size(); i++) {
    priceOf[products[i]] = prices[i];
}
```

### Every n-th Customer Check

```cpp
count++;

if (count % n == 0) {
    return total * (100 - discount) / 100.0;
}

return (double)total;
```

## Pattern Recognition

When you see:

```text
Class design
+
Repeated queries
+
Fixed lookup data
```

Think:

```text
Scan the data on every query
        ↓
Better: precompute a hash map in the constructor
        ↓
Optimal: use an array when keys are small and bounded
```

The key observation is:

> **Precompute the price lookup once, then each bill is a single pass over the order, with a modulo counter deciding the discount.**