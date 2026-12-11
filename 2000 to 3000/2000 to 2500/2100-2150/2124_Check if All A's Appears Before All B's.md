# LeetCode 2124 — Check if All A's Appears Before All B's

## Metadata

* **LeetCode:** 2124
* **Problem:** Check if All A's Appears Before All B's
* **Difficulty:** Easy
* **Topics:** String
* **Pattern:** Detect a Forbidden Order in One Pass
* **Key Technique:** The string is valid exactly when it contains no `'b'` followed later by an `'a'`, which is equivalent to having no adjacent `"ba"`
* **Optimal Complexity:** `O(n)` Time, `O(1)` Space

---

## Problem Statement

Given a string `s` consisting only of the characters `'a'` and `'b'`, return `true` if every `'a'` appears before every `'b'` in the string. Otherwise, return `false`.

Constraints: `1 <= s.length <= 100`, `s[i]` is either `'a'` or `'b'`.

Key observations:

* A valid string has the shape `a...ab...b`: all `a`s first, then all `b`s.
* A string is invalid exactly when some `'b'` appears at an index before some `'a'`.
* A string with no `'a'` (like `"bbb"`) or no `'b'` is always valid.
* If a `'b'` at index `i` comes before an `'a'` at index `j > i`, the string must switch from `'b'` to `'a'` somewhere between them, which creates an adjacent `"ba"`. So the invalid case is the same as the string containing `"ba"` as a substring.

---

## Approaches

1. **Brute Force — Check Every Pair of Indices**
2. **Better — Single Pass with a "Seen B" Flag**
3. **Optimal (Shortest Code) — Search for the Substring "ba"**

---

# Approach 1 — Brute Force / Check Every Pair of Indices

## Idea

For every pair `i < j`, check whether `s[i] == 'b'` and `s[j] == 'a'`. If such a pair exists, some `'b'` comes before some `'a'`, so the answer is `false`.

## Dry Run

```text
s = "abab"
```

```text
(0,1): s[0]='a' -> not 'b', skip
(0,2): s[0]='a' -> not 'b', skip
(0,3): s[0]='a' -> not 'b', skip
(1,2): s[1]='b', s[2]='a' -> violation found -> return false
```

## Algorithm

1. For each `i` from `0` to `n-1`, and each `j` from `i+1` to `n-1`:

   * If `s[i] == 'b'` and `s[j] == 'a'`, return `false`.
2. Return `true`.

## Complexity

* **Time:** `O(n²)`
  * Every ordered pair of indices is examined once.

* **Space:** `O(1)`
  * Only loop variables.

## Notes / Tips

* Fine for `n <= 100`, and it states the definition of the problem literally.
* Most of the pair checks are wasted. Once a `'b'` is seen, every later `'a'` is a violation, so the rest of the string needs only one scan.

## Code

```cpp
class Solution {
public:
    bool checkString(string s) {
        int n = s.size();

        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (s[i] == 'b' && s[j] == 'a') {
                    return false;
                }
            }
        }

        return true;
    }
};
```

---

# Approach 2 — Better / Single Pass with a "Seen B" Flag

## Idea

Scan left to right and remember whether a `'b'` has appeared. If an `'a'` shows up after a `'b'` has been seen, the order is broken.

## Dry Run

```text
s = "abab"
```

```text
i=0: 'a' -> seenB = false -> ok
i=1: 'b' -> seenB = true
i=2: 'a' -> seenB is true -> return false
```

```text
s = "aaabbb"
```

```text
i=0..2: 'a' -> seenB = false -> ok
i=3..5: 'b' -> seenB = true
end of string -> return true
```

## Algorithm

1. Set `seenB = false`.
2. For each character `c` in `s`:

   * If `c == 'b'`, set `seenB = true`.
   * Else (`c == 'a'`), if `seenB` is `true`, return `false`.
3. Return `true`.

## Complexity

* **Time:** `O(n)`
  * One pass over the string.

* **Space:** `O(1)`
  * A single boolean.

## Notes / Tips

* This is the direct translation of "no `'a'` after any `'b'`" into a streaming check, and it exits as soon as a violation appears.
* It handles the edge cases without special code: `"bbb"` never sees an `'a'`, and `"aaa"` never sets the flag.

## Code

```cpp
class Solution {
public:
    bool checkString(string s) {
        bool seenB = false;

        for (char c : s) {
            if (c == 'b') {
                seenB = true;
            } else if (seenB) {
                return false;
            }
        }

        return true;
    }
};
```

---

# Approach 3 — Optimal (Shortest Code) / Search for the Substring "ba"

## Idea

By the observation above, a `'b'` before an `'a'` forces an adjacent `"ba"` somewhere in the string. So the string is valid exactly when `"ba"` does not occur as a substring.

## Dry Run

```text
s = "abab"
```

```text
substring "ba" found at index 1 -> return false
```

```text
s = "bbb"
```

```text
no "ba" substring -> return true
```

## Algorithm

1. Search `s` for the substring `"ba"`.
2. If it is found, return `false`; otherwise return `true`.

## Complexity

* **Time:** `O(n)`
  * Substring search over a string of length `n` with a pattern of length `2`.

* **Space:** `O(1)`
  * No extra storage.

## Notes / Tips

* The equivalence: `"ba"` present means a `'b'` directly precedes an `'a'`, which is a violation. A violation `b ... a` forces a `b -> a` switch between the two positions, which is an adjacent `"ba"`.
* The complexity matches Approach 2. The difference is only code length, so either is acceptable in an interview.
* The same "no forbidden adjacent pair" idea applies to similar problems such as checking whether a binary string is sorted.

## Code

```cpp
class Solution {
public:
    bool checkString(string s) {
        return s.find("ba") == string::npos;
    }
};
```

---

## Key Template

```text
Valid string shape: a...ab...b  (all 'a' before all 'b')
Invalid <=> some 'b' before some 'a' <=> substring "ba" exists

Single pass:
seenB = false
for each char c in s:
    if c == 'b': seenB = true
    else if seenB: return false
return true

One-liner:
return "ba" not in s
```