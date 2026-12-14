# LeetCode 3174 — Clear Digits

## Metadata

* **LeetCode:** 3174
* **Problem:** Clear Digits
* **Difficulty:** Easy
* **Topics:** String, Stack, Simulation
* **Pattern:** Stack-Based Cancellation
* **Key Pattern:** Each digit removes the closest surviving letter to its left, which is exactly a stack pop
* **Key Template:** String as Stack (Write Pointer)
* **Key Technique:** Scan left to right, push letters, and pop one letter whenever a digit appears
* **Optimal Complexity:** `O(n)` time, `O(1)` extra space

---

# Problem Summary

Given a string `s` of lowercase letters and digits, repeat this operation until no digit remains:

```text
Delete the first digit and the closest non-digit character to its left.
```

Return the resulting string. The input is generated so that every digit can be deleted.

### Constraints

```text
1 <= s.length <= 100
s consists only of lowercase English letters and digits
The input guarantees that all digits can be deleted
```

### Examples

```text
s = "abc"  → "abc"
s = "cb34" → ""
```

Explanation for the second example:

```text
"cb34" → remove first digit '3' and its left letter 'b' → "c4"
"c4"   → remove first digit '4' and its left letter 'c' → ""
```

---

# Approaches

1. **Brute Force — Simulate Each Removal**
2. **Better — Stack of Letters**
3. **Optimal — In-Place Write Pointer**

---

# Key Observation

The operation always targets the **first** digit.

Every character before the first digit is a letter, so its closest non-digit to the left is simply the character right before it.

Processing the string left to right gives the same result:

```text
When a digit is reached, every earlier digit has already been resolved.
All characters kept so far are letters.
The closest letter to the left is the most recently kept letter.
```

That is the top of a stack.

---

# Approach 1 — Brute Force / Simulate Each Removal

## Idea

Follow the statement literally:

1. Find the first digit at index `i`.
2. Erase `s[i - 1]` and `s[i]`.
3. Repeat until no digit remains.

Since `i` is the first digit, `s[i - 1]` is guaranteed to be a letter.

## Dry Run

```text
s = "abc12d"
```

```text
first digit '1' at index 3 → erase indices 2 and 3 ('c','1') → "ab2d"
first digit '2' at index 2 → erase indices 1 and 2 ('b','2') → "ad"
no digit left → stop
```

Therefore:

```text
"ad"
```

### Example

```text
s = "cb34"
```

```text
first digit '3' at index 2 → erase 'b','3' → "c4"
first digit '4' at index 1 → erase 'c','4' → ""
```

Therefore:

```text
""
```

## Algorithm

1. Scan `s` to find the index `i` of the first digit.
2. If no digit exists, stop.
3. Erase two characters starting at `i - 1`.
4. Repeat from step 1.
5. Return `s`.

## Complexity

* **Time:** `O(n^2)` — up to `n / 2` removals, each costing an `O(n)` scan and an `O(n)` erase
* **Space:** `O(1)` extra

## Notes / Tips

* Matches the statement exactly, so it is a safe first solution.
* Rescanning from the start after every removal is the wasted work.
* `n <= 100`, so it passes easily.

## Code

```cpp
class Solution {
public:
    string clearDigits(string s) {
        while (true) {
            int i = 0;

            while (i < s.size() && !isdigit(s[i])) {
                i++;
            }

            if (i == s.size()) {
                break;
            }

            s.erase(i - 1, 2);
        }

        return s;
    }
};
```

---

# Approach 2 — Better / Stack of Letters

## Idea

Scan once from left to right:

* On a **letter**, push it.
* On a **digit**, pop the top letter.

The stack holds the surviving letters, in order.

## Dry Run

```text
s = "abc12d"
```

```text
'a' → push → [a]
'b' → push → [a, b]
'c' → push → [a, b, c]
'1' → pop  → [a, b]
'2' → pop  → [a]
'd' → push → [a, d]
```

Therefore:

```text
"ad"
```

### Example

```text
s = "cb34"
```

```text
'c' → push → [c]
'b' → push → [c, b]
'3' → pop  → [c]
'4' → pop  → []
```

Therefore:

```text
""
```

## Algorithm

1. Create an empty stack of characters.
2. For each character `ch` in `s`:

   * If `ch` is a digit, pop the stack.
   * Otherwise, push `ch`.
3. Pop all characters into a result string.
4. Reverse the result and return it.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(n)` for the stack

## Notes / Tips

* One pass instead of repeated rescans.
* The problem guarantees a letter exists for every digit, so the stack is never empty when popping.
* A `stack<char>` reads out in reverse, so the final string must be reversed.

## Code

```cpp
class Solution {
public:
    string clearDigits(string s) {
        stack<char> st;

        for (char ch : s) {
            if (isdigit(ch)) {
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

Use the string itself as the stack. Keep a write index `k` that marks the current top of the stack.

* On a **letter**, write it at `s[k]` and increase `k`.
* On a **digit**, decrease `k`, which removes the last kept letter.

The final answer is the first `k` characters.

## Dry Run

```text
s = "abc12d"
k = 0
```

```text
'a' → s[0] = 'a', k = 1
'b' → s[1] = 'b', k = 2
'c' → s[2] = 'c', k = 3
'1' → k = 2
'2' → k = 1
'd' → s[1] = 'd', k = 2
```

Take the first `k = 2` characters:

```text
"ad"
```

## Algorithm

1. Initialize `k = 0`.
2. For each index `i` from `0` to `n - 1`:

   * If `s[i]` is a digit, do `k--`.
   * Otherwise, set `s[k] = s[i]` and do `k++`.
3. Resize `s` to length `k`.
4. Return `s`.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(1)` extra, since `s` is modified in place

## Notes / Tips

* This is the preferred solution.
* The write pointer `k` never passes the read index `i`, so no unread character is overwritten.
* Decreasing `k` is safe because the input guarantees every digit has a letter to remove.
* The same pattern solves Remove All Adjacent Duplicates in String, Backspace String Compare and Removing Stars