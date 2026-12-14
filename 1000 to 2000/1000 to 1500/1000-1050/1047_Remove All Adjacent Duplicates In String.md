# LeetCode 1047 — Remove All Adjacent Duplicates In String

## Metadata

* **LeetCode:** 1047
* **Problem:** Remove All Adjacent Duplicates In String
* **Difficulty:** Easy
* **Topics:** String, Stack
* **Pattern:** Stack-Based Adjacent Cancellation
* **Key Pattern:** Two adjacent equal characters cancel each other, so compare each new character with the top of a stack
* **Key Template:** String as Stack (Write Pointer)
* **Key Technique:** If the current character equals the last kept character, remove the last kept character, otherwise keep the current one
* **Optimal Complexity:** `O(n)` time, `O(1)` extra space

---

# Problem Summary

Given a string `s` of lowercase letters, a **duplicate removal** chooses two adjacent and equal letters and removes them.

Repeat duplicate removals until no more can be made. Return the final string. The answer is unique.

### Constraints

```text
1 <= s.length <= 10^5
s consists of lowercase English letters
```

### Examples

```text
s = "abbaca" → "ca"
s = "azxxzy" → "ay"
```

Explanation for the first example:

```text
"abbaca" → remove "bb" → "aaca" → remove "aa" → "ca"
```

---

# Approaches

1. **Brute Force — Repeated Scan and Erase**
2. **Better — Stack**
3. **Optimal — In-Place Write Pointer**

---

# Key Observation

Removing a pair can make its two outer neighbours adjacent, which may create a new equal pair:

```text
"abba" → remove "bb" → "aa" → remove "aa" → ""
```

A left-to-right stack handles these cascades naturally. At any moment, the top of the stack is the closest surviving character to the left of the current one.

```text
current == top → they cancel, pop
current != top → keep it, push
```

---

# Approach 1 — Brute Force / Repeated Scan and Erase

## Idea

Scan the string for any adjacent equal pair. When one is found, erase both characters and start scanning again. Stop when a full scan finds no pair.

## Dry Run

```text
s = "abbaca"
```

```text
scan: 'a','b' no, 'b','b' → pair at index 1 → erase → "aaca"
scan: 'a','a' → pair at index 0 → erase → "ca"
scan: 'c','a' no → no pair found, stop
```

Therefore:

```text
"ca"
```

### Example

```text
s = "azxxzy"
```

```text
scan: pair "xx" at index 2 → erase → "azzy"
scan: pair "zz" at index 1 → erase → "ay"
scan: no pair found, stop
```

Therefore:

```text
"ay"
```

## Algorithm

1. Set `found = true`.
2. While `found` is true:

   * Set `found = false`.
   * For each index `i` from `0` to `n - 2`:

     * If `s[i] == s[i + 1]`, erase `s[i]` and `s[i + 1]`, set `found = true`, and break.
3. Return `s`.

## Complexity

* **Time:** `O(n^2)` — up to `n / 2` removals, each costing an `O(n)` scan and an `O(n)` erase
* **Space:** `O(1)` extra

## Notes / Tips

* Matches the statement exactly, so it is a safe first solution.
* The scan must restart after an erase, because a removal can create a new pair.
* With `n` up to `10^5`, this approach exceeds the time limit.

## Code

```cpp
class Solution {
public:
    string removeDuplicates(string s) {
        bool found = true;

        while (found) {
            found = false;

            for (int i = 0; i + 1 < s.size(); i++) {
                if (s[i] == s[i + 1]) {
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

* If the stack is non-empty and `ch` equals the top, pop the top.
* Otherwise, push `ch`.

The stack always holds a string with no adjacent duplicates, because every pair is removed the moment it forms.

## Dry Run

```text
s = "abbaca"
```

```text
'a' → push → [a]
'b' → top 'a', not equal → push → [a, b]
'b' → top 'b', equal → pop → [a]
'a' → top 'a', equal → pop → []
'c' → push → [c]
'a' → top 'c', not equal → push → [c, a]
```

Therefore:

```text
"ca"
```

### Example

```text
s = "azxxzy"
```

```text
'a' → push → [a]
'z' → push → [a, z]
'x' → push → [a, z, x]
'x' → top 'x', equal → pop → [a, z]
'z' → top 'z', equal → pop → [a]
'y' → push → [a, y]
```

Therefore:

```text
"ay"
```

## Algorithm

1. Create an empty stack of characters.
2. For each character `ch` in `s`:

   * If the stack is non-empty and `st.top() == ch`, pop the stack.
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
* Using a `string` with `push_back` and `pop_back` as the stack avoids the reverse step.

## Code

```cpp
class Solution {
public:
    string removeDuplicates(string s) {
        stack<char> st;

        for (char ch : s) {
            if (!st.empty() && st.top() == ch) {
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

* If `k > 0` and `s[k - 1] == s[i]`, do `k--`.
* Otherwise, write `s[i]` at `s[k]` and do `k++`.

The answer is the first `k` characters.

## Dry Run

```text
s = "abbaca"
k = 0
```

```text
'a' → k = 0 → s[0] = 'a', k = 1
'b' → s[0] = 'a' != 'b' → s[1] = 'b', k = 2
'b' → s[1] = 'b' == 'b' → k = 1
'a' → s[0] = 'a' == 'a' → k = 0
'c' → k = 0 → s[0] = 'c', k = 1
'a' → s[0] = 'c' != 'a' → s[1] = 'a', k = 2
```

Take the first `k = 2` characters:

```text
"ca"
```

## Algorithm

1. Initialize `k = 0`.
2. For each index `i` from `0` to `n - 1`:

   * If `k > 0` and `s[k - 1] == s[i]`, do `k--`.
   * Otherwise, set `s[k] = s[i]` and do `k++`.
3. Resize `s` to length `k`.
4. Return `s`.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(1)` extra, since `s` is modified in place

## Notes / Tips

* This is the preferred solution.
* The write pointer `k` never passes the read index `i`, so no unread character is overwritten.
* The comparison uses `s[k - 1]`, which is always an already-kept character at an index smaller than `i`.
* The same pattern solves Clear Digits, Make The String Great, Backspace String Compare and Removing Stars From a String.

## Code

```cpp
class Solution {
public:
    string removeDuplicates(string s) {
        int k = 0;

        for (int i = 0; i < s.size(); i++) {
            if (k > 0 && s[k - 1] == s[i]) {
                k--;
            } else {
                s[k] = s[i];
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

* Doing a single scan with erase and no restart, which misses pairs that form after a removal.
* Removing all copies of a repeated character instead of exactly two. For `"aaa"` the answer is `"a"`, not `""`.
* Pushing the current character after popping, which keeps a character that should have been cancelled.
* Forgetting to `resize(k)` in the write pointer version, which leaves leftover characters at the end.
* Reading the stack result without reversing it in the `stack<char>` version.
* Running the brute force version on `n = 10^5`, which times out.

---

# Key Template

### String as Stack (Write Pointer)

```cpp
int k = 0;

for (int i = 0; i < s.size(); i++) {
    if (k > 0 && s[k - 1] == s[i]) {
        k--;
    } else {
        s[k] = s[i];
        k++;
    }
}

s.resize(k);
```

### Stack Version

```cpp
stack<char> st;

for (char ch : s) {
    if (!st.empty() && st.top() == ch) {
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

> **Two adjacent equal characters cancel, and a stack always exposes the closest surviving character, so one left-to-right pass resolves every cascading removal.**