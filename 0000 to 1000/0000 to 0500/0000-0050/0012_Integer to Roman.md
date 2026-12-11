# LeetCode 12 — Integer to Roman

## Metadata

* **LeetCode:** 12
* **Problem:** Integer to Roman
* **Difficulty:** Medium
* **Topics:** Hash Table, Math, String
* **Pattern:** Greedy Table Mapping
* **Key Pattern:** Repeatedly subtract the largest value that fits and append its symbol
* **Key Template:** Greedy Over Descending Value-Symbol Table
* **Key Technique:** Include subtractive pairs (CM, CD, XC, XL, IX, IV) in the table so no special-case logic is needed
* **Optimal Complexity:** `O(1)` time, `O(1)` space (since `1 <= num <= 3999`)

---

# Roman Numeral Rules

```text
I = 1     V = 5     X = 10    L = 50
C = 100   D = 500   M = 1000
```

Subtractive forms:

```text
IV = 4    IX = 9
XL = 40   XC = 90
CD = 400  CM = 900
```

A symbol repeats at most 3 times in a row. Beyond that, a subtractive form is used.

### Examples

```text
3749 → MMMDCCXLIX
58   → LVIII
1994 → MCMXCIV
```

---

# Approaches

1. **Brute Force — Digit-by-Digit with Conditions**
2. **Optimal — Greedy with Value-Symbol Table**
3. **Optimal — Precomputed Lookup Tables per Place**

---

# Approach 1 — Brute Force / Digit-by-Digit with Conditions

## Idea

Roman numerals are decimal-positional. Split the number into thousands, hundreds, tens and ones, then convert each digit independently using explicit conditions.

Each place has its own symbols `(one, five, ten)`:

```text
thousands → (M, -, -)
hundreds  → (C, D, M)
tens      → (X, L, C)
ones      → (I, V, X)
```

## Digit Rules

For a digit `d` with symbols `(one, five, ten)`:

```text
d = 0      → nothing
d = 1..3   → one repeated d times
d = 4      → one + five
d = 5..8   → five + one repeated (d - 5) times
d = 9      → one + ten
```

## Dry Run

```text
num = 1994
```

```text
thousands digit = 1 → M
hundreds digit  = 9 → CM
tens digit      = 9 → XC
ones digit      = 4 → IV
```

Therefore:

```text
MCMXCIV
```

### Example

```text
num = 58
```

```text
tens digit = 5 → L
ones digit = 8 → VIII
```

Therefore:

```text
LVIII
```

## Algorithm

1. Extract the digit at each place, from thousands down to ones.
2. Convert each digit using the digit rules.
3. Append the pieces in order.
4. Return the built string.

## Complexity

* **Time:** `O(1)`
* **Space:** `O(1)`

## Notes / Tips

* Easy to reason about, but verbose.
* The same helper handles hundreds, tens and ones; only the symbols change.
* Thousands only needs the `one` symbol because `num <= 3999`.

## Code

```cpp
class Solution {
public:
    string convert(int d, char one, char five, char ten) {
        string s;

        if (d >= 1 && d <= 3) {
            s = string(d, one);
        } else if (d == 4) {
            s = string(1, one) + five;
        } else if (d >= 5 && d <= 8) {
            s = string(1, five) + string(d - 5, one);
        } else if (d == 9) {
            s = string(1, one) + ten;
        }

        return s;
    }

    string intToRoman(int num) {
        string res;

        res += string(num / 1000, 'M');
        res += convert((num / 100) % 10, 'C', 'D', 'M');
        res += convert((num / 10) % 10, 'X', 'L', 'C');
        res += convert(num % 10, 'I', 'V', 'X');

        return res;
    }
};
```

---

# Approach 2 — Optimal / Greedy with Value-Symbol Table

## Idea

Store all 13 Roman values in **descending order**, including the subtractive forms:

```text
1000  M
900   CM
500   D
400   CD
100   C
90    XC
50    L
40    XL
10    X
9     IX
5     V
4     IV
1     I
```

Repeatedly subtract the largest value that fits and append its symbol.

## Why Greedy Works

* The table already contains every subtractive pair, so no special handling is needed.
* Taking the largest possible value first always gives the correct representation.
* Each symbol is used at most 3 times in a row because the next larger table entry takes over before a fourth repeat.

## Dry Run

```text
num = 1994
```

```text
1994 >= 1000 → append M,  num = 994
994  >= 900  → append CM, num = 94
94   >= 90   → append XC, num = 4
4    >= 4    → append IV, num = 0
```

Therefore:

```text
MCMXCIV
```

### Example

```text
num = 58
```

```text
58 >= 50 → append L,   num = 8
8  >= 5  → append V,   num = 3
3  >= 1  → append III, num = 0
```

Therefore:

```text
LVIII
```

## Algorithm

1. Create parallel arrays of values and symbols in descending order.
2. For each `(value, symbol)` pair:

   * While `num >= value`, append `symbol` and subtract `value`.
3. Stop when `num == 0`.
4. Return the built string.

## Complexity

* **Time:** `O(1)` — at most 13 table entries and a bounded number of appends
* **Space:** `O(1)`

## Notes / Tips

* This is the standard and most reusable solution.
* The table must be in descending order, or the greedy choice breaks.
* The same idea works for any greedy "value to symbol" conversion, such as coin change with canonical denominations.

## Code

```cpp
class Solution {
public:
    string intToRoman(int num) {
        int val[] = {1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1};
        string sym[] = {"M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"};

        string res;

        for (int i = 0; i < 13 && num > 0; i++) {
            while (num >= val[i]) {
                res += sym[i];
                num -= val[i];
            }
        }

        return res;
    }
};
```

---

# Approach 3 — Optimal / Precomputed Lookup Tables per Place

## Idea

Each place (thousands, hundreds, tens, ones) has only a few possible outputs. Precompute them and build the answer by direct lookup.

```text
thousands → "", M, MM, MMM
hundreds  → "", C, CC, CCC, CD, D, DC, DCC, DCCC, CM
tens      → "", X, XX, XXX, XL, L, LX, LXX, LXXX, XC
ones      → "", I, II, III, IV, V, VI, VII, VIII, IX
```

## Dry Run

```text
num = 1994
```

```text
thousands[1] = M
hundreds[9]  = CM
tens[9]      = XC
ones[4]      = IV
```

Therefore:

```text
MCMXCIV
```

## Algorithm

1. Build four arrays of strings for thousands, hundreds, tens and ones.
2. Extract each digit using `/` and `%`.
3. Concatenate:

   ```text
   thousands[d3] + hundreds[d2] + tens[d1] + ones[d0]
   ```

## Complexity

* **Time:** `O(1)`
* **Space:** `O(1)`

## Notes / Tips

* No loops and no conditions, so it is the fastest in practice.
* Requires the tables to be written correctly; a single typo breaks a whole range of inputs.
* Less reusable than the greedy table.

## Code

```cpp
class Solution {
public:
    string intToRoman(int num) {
        string thousands[] = {"", "M", "MM", "MMM"};
        string hundreds[] = {"", "C", "CC", "CCC", "CD", "D", "DC", "DCC", "DCCC", "CM"};
        string tens[] = {"", "X", "XX", "XXX", "XL", "L", "LX", "LXX", "LXXX", "XC"};
        string ones[] = {"", "I", "II", "III", "IV", "V", "VI", "VII", "VIII", "IX"};

        return thousands[num / 1000]
             + hundreds[(num / 100) % 10]
             + tens[(num / 10) % 10]
             + ones[num % 10];
    }
};
```

---

# Approach Comparison

| Approach                  | Time   | Space  | Status      |
| ------------------------- | ------ | ------ | ----------- |
| Digit-by-Digit Conditions | `O(1)` | `O(1)` | Brute       |
| Greedy Value-Symbol Table | `O(1)` | `O(1)` | **Optimal** |
| Precomputed Lookup Tables | `O(1)` | `O(1)` | **Optimal** |

Time is `O(1)` because the input is bounded by `3999`. In terms of the number of digits `d`, all three are `O(d)`.

---

# Common Mistakes

* Forgetting subtractive pairs and writing `IIII` for 4 or `VIIII` for 9.
* Putting the value table in ascending order, which breaks the greedy choice.
* Looping on `num > 0` without bounding the table index.

---

# Key Template

### Greedy Over Descending Value-Symbol Table

```cpp
vector<pair<int, string>> table = {
    {1000, "M"}, {900, "CM"}, {500, "D"}, {400, "CD"},
    {100, "C"}, {90, "XC"}, {50, "L"}, {40, "XL"},
    {10, "X"}, {9, "IX"}, {5, "V"}, {4, "IV"}, {1, "I"}
};

string res;

for (auto &[value, symbol] : table) {
    while (num >= value) {
        res += symbol;
        num -= value;
    }
}

return res;
```

### Digit Split by Place

```cpp
int thousands = num / 1000;
int hundreds = (num / 100) % 10;
int tens = (num / 10) % 10;
int ones = num % 10;
```

## Pattern Recognition

When you see:

```text
Number
+
Convert to symbols
+
Fixed set of values
```

Think:

```text
Split by place value
        ↓
Better: greedy over a descending value-symbol table
        ↓
Optimal: greedy table or direct lookup per place
```

The key observation is:

> **Adding the subtractive pairs to a descending value table turns Roman conversion into a plain greedy subtraction loop.**