# LeetCode 1844 — Replace All Digits with Characters

## Metadata

* **LeetCode:** 1844
* **Problem:** Replace All Digits with Characters
* **Difficulty:** Easy
* **Topics:** String
* **Pattern:** String Simulation with Character Arithmetic
* **Key Pattern:** Every digit sits at an odd index right after a letter, so replace it with that letter shifted forward by the digit
* **Key Template:** Character Shift Arithmetic
* **Key Technique:** `s[i] = s[i - 1] + (s[i] - '0')` for every odd index `i`
* **Optimal Complexity:** `O(n)` time, `O(1)` extra space

---

# Problem Summary

A 0-indexed string `s` has lowercase letters at even indices and digits at odd indices.

Define:

```text
shift(c, x) = the x-th character after c in the alphabet
```

For every odd index `i`, replace `s[i]` with `shift(s[i - 1], s[i])`. Return the resulting string.

It is guaranteed that `shift(s[i - 1], s[i])` never goes past `'z'`.

### Constraints

```text
1 <= s.length <= 100
s consists only of lowercase English letters and digits
shift(s[i - 1], s[i]) <= 'z' for all odd indices i
```

### Examples

```text
s = "a1c1e1"     → "abcdef"
s = "a1b2c3d4e"  → "abbdcfdhe"
```

---

# Approaches

1. **Brute Force — Alphabet Lookup into a New String**
2. **Better — Character Arithmetic into a New String**
3. **Optimal — In-Place Character Arithmetic**

---

# Key Observation

Letters are only at even indices and digits are only at odd indices, so:

```text
s[i - 1] is always a letter when i is odd
```

Letters are never modified, so `s[i - 1]` is still the original letter when the digit at `i` is processed.

Characters are stored as consecutive codes, so shifting forward is addition:

```text
'a' + 1 = 'b'
'c' + 3 = 'f'
digit value = s[i] - '0'
```

---

# Approach 1 — Brute Force / Alphabet Lookup into a New String

## Idea

Keep the string `"abcdefghijklmnopqrstuvwxyz"`. To shift a letter, find its position in the alphabet, add the digit, and read the letter at the new position.

Build the answer in a copy of `s`.

## Dry Run

```text
s = "a1c1e1"
```

```text
i = 1 → 'a' is at position 0, digit 1 → alphabet[1] = 'b'
i = 3 → 'c' is at position 2, digit 1 → alphabet[3] = 'd'
i = 5 → 'e' is at position 4, digit 1 → alphabet[5] = 'f'
```

Therefore:

```text
"abcdef"
```

### Example

```text
s = "a1b2c3d4e"
```

```text
i = 1 → 'a' (0) + 1 → 'b'
i = 3 → 'b' (1) + 2 → 'd'
i = 5 → 'c' (2) + 3 → 'f'
i = 7 → 'd' (3) + 4 → 'h'
```

Therefore:

```text
"abbdcfdhe"
```

## Algorithm

1. Create `alphabet = "abcdefghijklmnopqrstuvwxyz"`.
2. Copy `s` into `res`.
3. For every odd index `i`:

   * `pos = alphabet.find(s[i - 1])`
   * `res[i] = alphabet[pos + (s[i] - '0')]`
4. Return `res`.

## Complexity

* **Time:** `O(n × 26)`, which is `O(n)` because the alphabet size is constant
* **Space:** `O(n)` for the copy

## Notes / Tips

* Easy to follow, but the `find` call repeats work that arithmetic does in one step.
* Safe from out-of-range access only because the problem guarantees the shift never passes `'z'`.

## Code

```cpp
class Solution {
public:
    string replaceDigits(string s) {
        string alphabet = "abcdefghijklmnopqrstuvwxyz";
        string res = s;

        for (int i = 1; i < s.size(); i += 2) {
            int pos = alphabet.find(s[i - 1]);
            res[i] = alphabet[pos + (s[i] - '0')];
        }

        return res;
    }
};
```

---

# Approach 2 — Better / Character Arithmetic into a New String

## Idea

Replace the alphabet lookup with direct arithmetic on character codes:

```text
shifted = s[i - 1] + (s[i] - '0')
```

Build a fresh result string one character at a time.

## Dry Run

```text
s = "a1b2c3d4e"
```

```text
i = 0 → even → append 'a'
i = 1 → odd  → 'a' + 1 = 'b' → append 'b'
i = 2 → even → append 'b'
i = 3 → odd  → 'b' + 2 = 'd' → append 'd'
i = 4 → even → append 'c'
i = 5 → odd  → 'c' + 3 = 'f' → append 'f'
i = 6 → even → append 'd'
i = 7 → odd  → 'd' + 4 = 'h' → append 'h'
i = 8 → even → append 'e'
```

Therefore:

```text
"abbdcfdhe"
```

## Algorithm

1. Initialize an empty string `res`.
2. For each index `i`:

   * If `i` is even, append `s[i]`.
   * If `i` is odd, append `s[i - 1] + (s[i] - '0')`.
3. Return `res`.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(n)`

## Notes / Tips

* Removes the lookup, so each character is handled in constant time.
* The sum `s[i - 1] + (s[i] - '0')` is an `int`, so cast it back to `char` before appending.

## Code

```cpp
class Solution {
public:
    string replaceDigits(string s) {
        string res;

        for (int i = 0; i < s.size(); i++) {
            if (i % 2 == 0) {
                res += s[i];
            } else {
                res += (char)(s[i - 1] + (s[i] - '0'));
            }
        }

        return res;
    }
};
```

---

# Approach 3 — Optimal / In-Place Character Arithmetic

## Idea

Letters at even indices are never changed, so each digit can be overwritten directly in `s`.

```text
s[i] = s[i - 1] + (s[i] - '0')
```

No second string is needed.

## Dry Run

```text
s = "a1c1e1"
```

```text
i = 1 → s[1] = 'a' + 1 = 'b'   → "abc1e1"
i = 3 → s[3] = 'c' + 1 = 'd'   → "abcde1"
i = 5 → s[5] = 'e' + 1 = 'f'   → "abcdef"
```

Therefore:

```text
"abcdef"
```

## Algorithm

1. Loop `i` from `1` to `n - 1` in steps of `2`.
2. Set `s[i] = s[i - 1] + (s[i] - '0')`.
3. Return `s`.

## Complexity

* **Time:** `O(n)` — only the odd indices are visited, about `n / 2` iterations
* **Space:** `O(1)` extra, since `s` is modified in place (passed by value in the signature)

## Notes / Tips

* This is the preferred solution.
* It is safe to read `s[i - 1]` because even indices hold letters that are never overwritten.
* Starting at `i = 1` and stepping by `2` skips the letters automatically.
* A string of odd length ends with a letter, and the loop never touches it.

## Code

```cpp
class Solution {
public:
    string replaceDigits(string s) {
        for (int i = 1; i < s.size(); i += 2) {
            s[i] = s[i - 1] + (s[i] - '0');
        }

        return s;
    }
};
```

---

# Approach Comparison

| Approach                       | Time     | Space  | Status      |
| ------------------------------ | -------: | -----: | ----------- |
| Alphabet Lookup, New String    |   `O(n)` | `O(n)` | Brute       |
| Arithmetic, New String         |   `O(n)` | `O(n)` | Better      |
| Arithmetic, In-Place           |   `O(n)` | `O(1)` | **Optimal** |

---

# Common Mistakes

* Forgetting to subtract `'0'`, which adds the character code of the digit (for example `49` for `'1'`) instead of its value.
* Starting the loop at `i = 0`, which treats a letter as a digit.
* Stepping by `1` instead of `2`, which reads letters as digits.
* Appending the `int` result without a `char` cast in the new-string version, which can append a number instead of a character.

---

# Key Template

### Character Shift Arithmetic

```cpp
char shifted = c + (d - '0');
```

### In-Place Odd Index Loop

```cpp
for (int i = 1; i < s.size(); i += 2) {
    s[i] = s[i - 1] + (s[i] - '0');
}
```

## Pattern Recognition

When you see:

```text
String with alternating letters and digits
+
Replace each digit using the previous letter
+
Shift within the alphabet
```

Think:

```text
Look up positions in an alphabet string
        ↓
Better: shift with character arithmetic
        ↓
Optimal: overwrite the digits in place
```

The key observation is:

> **Letters sit at even indices and are never changed, so every digit at an odd index can be overwritten in place with `s[i - 1] + (s[i] - '0')`.**