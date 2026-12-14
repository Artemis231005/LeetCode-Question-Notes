# LeetCode 1700 — Number of Students Unable to Eat Lunch

## Metadata

* **LeetCode:** 1700
* **Problem:** Number of Students Unable to Eat Lunch
* **Difficulty:** Easy
* **Topics:** Array, Stack, Queue, Simulation
* **Pattern:** Queue Simulation Reduced to Counting
* **Key Pattern:** Student order does not matter, only how many students want each sandwich type, because anyone who is skipped simply goes to the back and gets another turn
* **Key Template:** Count Preferences + Scan Sandwiches
* **Key Technique:** Stop at the first sandwich that no remaining student wants; every student still in line cannot eat
* **Optimal Complexity:** `O(n)` time, `O(1)` space

---

# Problem Summary

A cafeteria has circular and square sandwiches, represented by `0` and `1`.

* `students[i]` is the preference of the `i`-th student in the queue (`0` or `1`).
* `sandwiches[i]` is the `i`-th sandwich in the stack, where `sandwiches[0]` is the **top**.

The process repeats:

```text
If the front student prefers the top sandwich → they take it and leave the queue.
Otherwise                                      → they go to the back of the queue.
```

This continues until no student in the queue wants the top sandwich. Return the number of students who are unable to eat.

### Constraints

```text
1 <= students.length, sandwiches.length <= 100
students.length == sandwiches.length
students[i] is 0 or 1
sandwiches[i] is 0 or 1
```

### Examples

```text
students = [1,1,0,0], sandwiches = [0,1,0,1]           → 0
students = [1,1,1,0,0,1], sandwiches = [1,0,0,0,1,1]   → 3
```

---

# Approaches

1. **Brute Force — Queue Simulation with Rotation Counter**
2. **Optimal — Count Preferences and Scan Sandwiches**

---

# Key Observation

If at least one student in the line wants the top sandwich, that student will eventually reach the front, because everyone ahead of them either takes the sandwich or rotates to the back. So the top sandwich always gets taken in that case.

The process only gets stuck when the top sandwich is wanted by **nobody** left in the line.

```text
stuck ⇔ count of students preferring sandwiches[i] == 0
```

At that point every remaining student wants the other type, so none of them can eat.

The order of the students never changes this outcome, so only the counts matter.

---

# Approach 1 — Brute Force / Queue Simulation with Rotation Counter

## Idea

Simulate the process literally:

* Put the students into a queue.
* Keep an index `i` pointing to the top sandwich.
* If the front student wants it, remove the student and move to the next sandwich.
* Otherwise, move the student to the back and count the rotation.

If the number of consecutive rotations reaches the queue size, every student has been offered the sandwich and refused it, so the process is stuck.

## Dry Run

```text
students = [1,1,1,0,0,1], sandwiches = [1,0,0,0,1,1]
```

```text
top = 1 → front 1 matches → eat → queue [1,1,0,0,1], rotations = 0
top = 0 → front 1 no → rotate → [1,0,0,1,1], rotations = 1
top = 0 → front 1 no → rotate → [0,0,1,1,1], rotations = 2
top = 0 → front 0 matches → eat → queue [0,1,1,1], rotations = 0
top = 0 → front 0 matches → eat → queue [1,1,1], rotations = 0
top = 0 → front 1 no → rotate, rotations = 1
top = 0 → front 1 no → rotate, rotations = 2
top = 0 → front 1 no → rotate, rotations = 3 = queue size → stuck
```

Therefore:

```text
3
```

### Example

```text
students = [1,1,0,0], sandwiches = [0,1,0,1]
```

```text
top = 0 → front 1 no → rotate → [1,0,0,1]
top = 0 → front 1 no → rotate → [0,0,1,1]
top = 0 → front 0 matches → eat → queue [0,1,1]
top = 1 → front 0 no → rotate → [1,1,0]
top = 1 → front 1 matches → eat → queue [1,0]
top = 0 → front 1 no → rotate → [0,1]
top = 0 → front 0 matches → eat → queue [1]
top = 1 → front 1 matches → eat → queue []
```

Therefore:

```text
0
```

## Algorithm

1. Push all students into a queue.
2. Initialize `i = 0` (top sandwich) and `rotations = 0`.
3. While the queue is non-empty and `rotations < queue.size()`:

   * If `queue.front() == sandwiches[i]`, pop the front, do `i++`, and reset `rotations = 0`.
   * Otherwise, move the front to the back and do `rotations++`.
4. Return `queue.size()`.

## Complexity

* **Time:** `O(n^2)` — a sandwich can cause up to `n` rotations before it is taken or the process is stuck
* **Space:** `O(n)` for the queue

## Notes / Tips

* Matches the statement exactly, so it is a safe first solution.
* Without the rotation counter, the loop never ends once the top sandwich is unwanted.
* Reset `rotations` to `0` every time a student eats, because the top sandwich changes.

## Code

```cpp
class Solution {
public:
    int countStudents(vector<int>& students, vector<int>& sandwiches) {
        queue<int> q;

        for (int s : students) {
            q.push(s);
        }

        int i = 0;
        int rotations = 0;

        while (!q.empty() && rotations < q.size()) {
            if (q.front() == sandwiches[i]) {
                q.pop();
                i++;
                rotations = 0;
            } else {
                q.push(q.front());
                q.pop();
                rotations++;
            }
        }

        return q.size();
    }
};
```

---

# Approach 2 — Optimal / Count Preferences and Scan Sandwiches

## Idea

Count how many students prefer `0` and how many prefer `1`.

Go through the sandwiches from top to bottom:

* If no student wants this sandwich type, the process stops here. Every student still in line is unable to eat.
* Otherwise, one student of that type takes it, so decrement that count.

If all sandwiches are served, the answer is `0`.

## Dry Run

```text
students = [1,1,1,0,0,1], sandwiches = [1,0,0,0,1,1]
cnt[0] = 2, cnt[1] = 4
```

```text
i = 0 → sandwich 1 → cnt[1] = 4 > 0 → cnt[1] = 3
i = 1 → sandwich 0 → cnt[0] = 2 > 0 → cnt[0] = 1
i = 2 → sandwich 0 → cnt[0] = 1 > 0 → cnt[0] = 0
i = 3 → sandwich 0 → cnt[0] = 0 → stuck
```

Students left:

```text
n - i = 6 - 3 = 3
```

Therefore:

```text
3
```

### Example

```text
students = [1,1,0,0], sandwiches = [0,1,0,1]
cnt[0] = 2, cnt[1] = 2
```

```text
i = 0 → sandwich 0 → cnt[0] = 1
i = 1 → sandwich 1 → cnt[1] = 1
i = 2 → sandwich 0 → cnt[0] = 0
i = 3 → sandwich 1 → cnt[1] = 0
```

All sandwiches are served, so:

```text
0
```

## Algorithm

1. Create `cnt[2] = {0, 0}` and count the preferences in `students`.
2. For `i` from `0` to `n - 1`:

   * If `cnt[sandwiches[i]] == 0`, return `n - i`.
   * Otherwise, do `cnt[sandwiches[i]]--`.
3. Return `0`.

## Complexity

* **Time:** `O(n)`
* **Space:** `O(1)` — the counter array has fixed size 2

## Notes / Tips

* This is the preferred solution.
* The queue is never needed, because rotations only reorder students and never change the counts.
* At the moment of getting stuck at index `i`, exactly `i` students have eaten, so `n - i` remain.
* The same "order does not matter, only counts matter" idea applies to many queue-rotation problems.

## Code

```cpp
class Solution {
public:
    int countStudents(vector<int>& students, vector<int>& sandwiches) {
        int n = students.size();
        int cnt[2] = {0, 0};

        for (int s : students) {
            cnt[s]++;
        }

        for (int i = 0; i < n; i++) {
            if (cnt[sandwiches[i]] == 0) {
                return n - i;
            }

            cnt[sandwiches[i]]--;
        }

        return 0;
    }
};
```

---

# Approach Comparison

| Approach                           | Time     | Space  | Status      |
| ---------------------------------- | -------: | -----: | ----------- |
| Queue Simulation with Rotations    | `O(n^2)` | `O(n)` | Brute       |
| Count Preferences + Scan Sandwiches |  `O(n)` | `O(1)` | **Optimal** |

---

# Common Mistakes

* Simulating the queue without a stuck check, which loops forever once the top sandwich is unwanted.
* Forgetting to reset the rotation counter after a student eats.
* Returning `i` (students served) instead of `n - i` (students left).
* Treating `sandwiches[n - 1]` as the top. The top is `sandwiches[0]`.
* Using the student order to decide the answer, when only the counts matter.

---

# Key Template

### Count Preferences + Scan Sandwiches

```cpp
int cnt[2] = {0, 0};

for (int s : students) {
    cnt[s]++;
}

for (int i = 0; i < n; i++) {
    if (cnt[sandwiches[i]] == 0) {
        return n - i;
    }

    cnt[sandwiches[i]]--;
}

return 0;
```

### Queue Rotation with Stuck Detection

```cpp
while (!q.empty() && rotations < q.size()) {
    if (q.front() == sandwiches[i]) {
        q.pop();
        i++;
        rotations = 0;
    } else {
        q.push(q.front());
        q.pop();
        rotations++;
    }
}
```

## Pattern Recognition

When you see:

```text
Queue that rotates
+
Items consumed from a stack in fixed order
+
Only two item types
```

Think:

```text
Simulate the queue and stack
        ↓
Better: detect the stuck state with a rotation counter
        ↓
Optimal: count preferences and stop at the first sandwich nobody wants
```

The key observation is:

> **A skipped student always gets another turn, so the line only gets stuck when the top sandwich is wanted by nobody, which means only the preference counts matter, not the order.**