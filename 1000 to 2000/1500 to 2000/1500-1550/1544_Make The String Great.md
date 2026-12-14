# LeetCode 1544 — Make The String Great

## Metadata

* **LeetCode:** 1544
* **Problem:** Make The String Great
* **Difficulty:** Easy
* **Topics:** String, Stack
* **Pattern:** Stack-Based Adjacent Cancellation
* **Key Pattern:** Two adjacent characters that are the same letter in different cases cancel each other, so check the new character against the top of a stack
* **Key Template:** String as Stack (Write Pointer)
* **Key Technique:** Two characters cancel when `abs(a - b) == 32` (same letter, opposite case)
* **Optimal Complexity:** `O(n)` time, `O(1)` extra space

---

# Problem Summary

A string is **good** if it has no two adjacent characters `s[i]` and `s[i + 1]` where:

```text
s[i] is lowercase and s[i + 1] is the same letter in uppercase
or
s[i] is uppercase and s[i + 1] is the same letter in lowercase
```

Repeatedly choose two adjacent characters that make the string bad and remove them, until the string is good. Return the final string. An empty string is good.

### Constraints

```text
1 <= s.length <= 100
s contains only lowercase and uppercase English letters
```

### Examples

```text
s = "leEeetcode" → "leetcode"
s = "abBAcC"     → ""
s = "s"           → "s"
```

Explanation for the second example:

```text
"abBAcC" → remove "bB" → "aAcC" → remove "aA" → "cC" → remove "cC" → ""
```

---

# Approaches

1. **Brute Force — Repeated Scan and Erase**
2. **Better — Stack**
3. **Optimal — In-Place Write Pointer**

---

# Key Observation

Two characters form a bad pair when they are the same letter in opposite cases. In ASCII:

```text
'a' = 97, 'A' = 65  → difference 32
'b' = 98, 'B' = 66  → difference 32
```

So:

```text
bad pair ⇔ abs(a - b) == 32
```

Removing a pair can make its two outer neighbours adjacent, which may create a new bad pair. Example:

```text
"aAbB..." → removing "bB" first can expose a new pair around it
```

A left-to-right stack handles this naturally: the top of the stack is always the closest surviving character to the left.

---

# Approach 1 — Brute Force / Repeated Scan and Erase

## Idea

Scan the string for any adjacent bad pair. When one is found, erase both characters and start scanning again. Stop when a full scan finds no bad pair.

## Dry Run

```text
s = "abBAcC"
```

```text
scan: 'a','b' → no, 'b','B' → bad pair at index 1 → erase → "aAcC"
scan: 'a','A' → bad pair at index 0 → erase → "cC"
scan: 'c','C' → bad pair at index 0 → erase → ""
```

Therefore:

```text
""
```

### Example

```text
s = "leEeetcode"
```

```text
scan: 'l','e' no, 'e','E' → bad pair at index 1 → erase → "leetcode"
scan: no bad pair found
```

Therefore:

```text
"leetcode"
```

## Algorithm

1. Set `found = true`.
2. While `found` is true:

   * Set `found = false`.
   * For each index `i` from `0` to `n - 2`:

     * If `abs(s[i] - s[i + 1]) == 32`, erase `s[i]` and `s[i + 1]`, set `found = true`, and break.
3. Return `s`.

## Complexity

* **Time:** `O(n^2)` — up to `n / 2` removals, each costing an `O(n)` scan and an `O(n)` erase
* **Space:** `O(1)` extra

## Notes / Tips

* Matches the statement exactly, so it is a safe first solution.
* The scan must restart after an erase, because a removal can create a new bad pair.
* `n <= 100`, so it passes easily.

## Code

```cpp
class Solution {
public:
    string makeGood(string s) {
        bool found = true;

        while (found) {
            found = false;

            for (int i = 0; i + 1 < s.size(); i++) {
                if (abs(s[i] - s[i + 1]) == 32) {
                    s.erase(i, 2);
                    found = true;
                    break;
                }
            }
        }

        return s;
    }
};
```

---

# Approach 2 — Better / Stack

## Idea

Scan once from left to right. For each character `ch`:

* If the stack is non-empty and `ch` cancels with the top, pop the top.
* Otherwise, push `ch`.

The stack always holds a good string, because every bad pair is removed the moment it forms.

## Dry Run

```text
s = "abBAcC"
```

```text
'a' → push → [a]
'b' → top 'a', not a pair → push → [a, b]
'B' → top 'b', pair → pop → [a]
'A' → top 'a', pair → pop → []
'c' → push → [c]
'C' → top 'c', pair → pop → []
```

Therefore:

```text
""
```

### Example

```text
s = "leEeetcode"
```

```text
'l' → push → [l]
'e' → push → [l, e]
'E' → top 'e', pair → pop → [l]
'e' → push → [l, e]
'e' → top 'e', same case, no pair → push → [l, e, e]
't','c','o','d','e' → pushed one by one → [l, e, e, t, c, o, d, e]
```

Therefore:

```text
"leetcode"
```

## Algorithm

1. Create an empty stack of characters.
2. For each character `ch` in `s`:

   * If the stack is non-empty and `abs(st.top() - ch) == 32`, pop the stack.
   * Otherwise, push `ch`.
3. Pop all characters into a result string.
4. Reverse the result and return it.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(n)` for the stack

## Notes / Tips

* One pass instead of repeated rescans.
* Cascading removals are handled automatically, since after a pop the new top is compared with the next character.
* A `stack<char>` reads out in reverse, so the final string must be reversed.

## Code

```cpp
class Solution {
public:
    string makeGood(string s) {
        stack<char> st;

        for (char ch : s) {
            if (!st.empty() && abs(st.top() - ch) == 32) {
                st.pop();
            } else {
                st.push(ch);
            }
        }

        string res;

        while (!st.empty()) {
            res += st.top();
            st.pop();
        }

        reverse(res.begin(), res.end());

        return res;
    }
};
```

---

# Approach 3 — Optimal / In-Place Write Pointer

## Idea

Use the string itself as the stack. Keep a write index `k` that marks the current size of the stack.

* If `k > 0` and `s[k - 1]` cancels with the current character, do `k--`.
* Otherwise, write the character at `s[k]` and do `k++`.

The answer is the first `k` characters.

## Dry Run

```text
s = "leEeetcode"
k = 0
```

```text
'l' → k = 0 → s[0] = 'l', k = 1
'e' → |'l' - 'e'| = 7  → s[1] = 'e', k = 2
'E' → |'e' - 'E'| = 32 → k = 1
'e' → |'l' - 'e'| = 7  → s[1] = 'e', k = 2
'e' → |'e' - 'e'| = 0  → s[2] = 'e', k = 3
't' → s[3] = 't', k = 4
'c' → s[4] = 'c', k = 5
'o' → s[5] = 'o', k = 6
'd' → s[6] = 'd', k = 7
'e' → s[7] = 'e', k = 8
```

Take the first `k = 8` characters:

```text
"leetcode"
```

## Algorithm

1. Initialize `k = 0`.
2. For each index `i` from `0` to `n - 1`:

   * Read `ch = s[i]`.
   * If `k > 0` and `abs(s[k - 1] - ch) == 32`, do `k--`.
   * Otherwise, set `s[k] = ch` and do `k++`.
3. Resize `s` to length `k`.
4. Return `s`.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(1)` extra, since `s` is modified in place

## Notes / Tips

* This is the preferred solution.
* Read `s[i]` into `ch` before writing `s[k]`, because `k` can equal `i` and the write would overwrite the character being read.
* The write pointer `k` never passes the read index `i`, so no unread character is overwritten.
* The same pattern solves Clear Digits, Remove All Adjacent Duplicates in String, Backspace String Compare and Removing Stars From a String.

## Code

```cpp
class Solution {
public:
    string makeGood(string s) {
        int k = 0;

        for (int i = 0; i < s.size(); i++) {
            char ch = s[i];

            if (k > 0 && abs(s[k - 1] - ch) == 32) {
                k--;
            } else {
                s[k] = ch;
                k++;
            }
        }

        s.resize(k);

        return s;
    }
};
```

---

# Approach Comparison

| Approach                       | Time     | Space  | Status      |
| ------------------------------ | -------: | -----: | ----------- |
| Repeated Scan and Erase        | `O(n^2)` | `O(1)` | Brute       |
| Stack                          |   `O(n)` | `O(n)` | Better      |
| In-Place Write Pointer         |   `O(n)` | `O(1)` | **Optimal** |

---

# Common Mistakes

* Comparing only lowercase forms, such as `tolower(a) == tolower(b)`, which also removes equal pairs like `"ee"`. The two characters must also differ in case.
* Checking the difference in only one direction (for example `s[i] - s[i + 1] == 32`), which misses pairs like `"Aa"`.
* Doing a single scan with erase and no restart, which misses pairs that form after a removal.
* Writing `s[k] = s[i]` after changing `k`, or overwriting `s[i]` before reading it.
* Forgetting to `resize(k)` in the write pointer version, which leaves leftover characters at the end.
* Reading the stack result without reversing it in the `stack<char>` version.

---

# Key Template

### Cancel Condition

```cpp
abs(a - b) == 32
```

### String as Stack (Write Pointer)

```cpp
int k = 0;

for (int i = 0; i < s.size(); i++) {
    char ch = s[i];

    if (k > 0 && abs(s[k - 1] - ch) == 32) {
        k--;
    } else {
        s[k] = ch;
        k++;
    }
}

s.resize(k);
```

### Stack Version

```cpp
stack<char> st;

for (char ch : s) {
    if (!st.empty() && abs(st.top() - ch) == 32) {
        st.pop();
    } else {
        st.push(ch);
    }
}
```

## Pattern Recognition

When you see:

```text
String
+
Remove adjacent pairs that cancel
+
Repeat until none remain
```

Think:

```text
Rescan and erase after every removal
        ↓
Better: one pass with a stack
        ↓
Optimal: reuse the string as the stack with a write pointer
```

The key observation is:

> **Two adjacent characters cancel when they are the same letter in opposite cases, and a stack always exposes the closest surviving character, so one left-to-right pass resolves every cascading removal.**