# LeetCode 3360 — Stone Removal Game

## Metadata

* **LeetCode:** 3360
* **Problem:** Stone Removal Game
* **Difficulty:** Easy
* **Topics:** Math, Simulation
* **Pattern:** Simulation with Parity of Moves
* **Key Pattern:** The player who cannot make the next move loses, so the winner is decided by whether the total number of moves is odd or even
* **Key Template:** Decrementing Move Simulation with Parity Check
* **Key Technique:** Simulate removals of 10, 9, 8, ... and check the parity of the number of successful moves
* **Optimal Complexity:** `O(1)` time, `O(1)` space (at most 10 moves are ever possible)

---

# Problem Summary

Alice and Bob play a game with `n` stones. Alice moves first.

```text
Alice's first move: remove exactly 10 stones
Every later move:   remove exactly 1 fewer stone than the opponent just removed
```

The player who cannot make a move loses. Return `true` if Alice wins.

### Constraints

```text
1 <= n <= 50
```

### Examples

```text
n = 12 → true
n = 1  → false
```

---

# Approaches

1. **Brute Force — Turn-by-Turn Simulation**
2. **Better — Count Moves and Check Parity**
3. **Optimal — Precomputed Winning Ranges**

---

# Approach 1 — Brute Force / Turn-by-Turn Simulation

## Idea

Play the game exactly as described. Track whose turn it is and how many stones must be removed.

```text
move 1 (Alice): remove 10
move 2 (Bob):   remove 9
move 3 (Alice): remove 8
...
```

When the current player needs `k` stones but fewer than `k` remain, that player loses.

## Dry Run

```text
n = 12
```

```text
Alice needs 10, stones = 12 → remove, stones = 2
Bob needs 9,    stones = 2  → cannot move
```

Bob loses, so:

```text
true
```

### Example

```text
n = 19
```

```text
Alice needs 10, stones = 19 → remove, stones = 9
Bob needs 9,    stones = 9  → remove, stones = 0
Alice needs 8,  stones = 0  → cannot move
```

Alice loses, so:

```text
false
```

## Algorithm

1. Set `k = 10` and `aliceTurn = true`.
2. While the current player can move (`k > 0` and `n >= k`):

   * Remove `k` stones.
   * Decrease `k` by 1.
   * Switch the turn.
3. The player whose turn it is now cannot move and loses.
4. Alice wins if it is not her turn.

## Complexity

* **Time:** `O(1)` — at most 10 iterations
* **Space:** `O(1)`

## Notes / Tips

* Directly mirrors the statement, so it is the safest first solution.
* The `k > 0` guard prevents an endless loop of zero-stone moves.
* Under the given constraints, `k` never reaches 0 because removing 10 down to 1 needs 55 stones.

## Code

```cpp
class Solution {
public:
    bool canAliceWin(int n) {
        int k = 10;
        bool aliceTurn = true;

        while (k > 0 && n >= k) {
            n -= k;
            k--;
            aliceTurn = !aliceTurn;
        }

        return !aliceTurn;
    }
};
```

---

# Approach 2 — Better / Count Moves and Check Parity

## Idea

Alice makes moves 1, 3, 5, ... and Bob makes moves 2, 4, 6, ...

If the total number of successful moves is odd, Alice made the last move, so Bob is the one who cannot move.

```text
moves odd  → Alice wins
moves even → Bob wins
```

No turn variable is needed. Count the moves and check the parity.

## Dry Run

```text
n = 12
```

```text
k = 10 → n >= 10, remove, n = 2,  moves = 1
k = 9  → n < 9,  stop
```

```text
moves = 1 → odd
```

Therefore:

```text
true
```

### Example

```text
n = 30
```

```text
k = 10 → n = 20, moves = 1
k = 9  → n = 11, moves = 2
k = 8  → n = 3,  moves = 3
k = 7  → n < 7,  stop
```

```text
moves = 3 → odd
```

Therefore:

```text
true
```

## Algorithm

1. Initialize `moves = 0`.
2. For `k` from `10` down to `1`:

   * If `n < k`, stop.
   * Otherwise subtract `k` from `n` and increment `moves`.
3. Return `moves % 2 == 1`.

## Complexity

* **Time:** `O(1)`
* **Space:** `O(1)`

## Notes / Tips

* Same work as Approach 1, but cleaner.
* If no move is possible (`n < 10`), `moves = 0`, which is even, so the answer is `false`.
* The parity trick applies to any "last player to move wins" game.

## Code

```cpp
class Solution {
public:
    bool canAliceWin(int n) {
        int moves = 0;

        for (int k = 10; k > 0 && n >= k; k--) {
            n -= k;
            moves++;
        }

        return moves % 2 == 1;
    }
};
```

---

# Approach 3 — Optimal / Precomputed Winning Ranges

## Idea

The total stones used after `m` moves is the cumulative sum:

```text
m = 1  → 10
m = 2  → 10 + 9 = 19
m = 3  → 27
m = 4  → 34
m = 5  → 40
m = 6  → 45
m = 7  → 49
m = 8  → 52
m = 9  → 54
m = 10 → 55
```

The number of moves played for a given `n` is the largest `m` whose cumulative sum is at most `n`. Alice wins when that `m` is odd.

### Winning Ranges for Alice

```text
10 <= n <= 18  → 1 move
27 <= n <= 33  → 3 moves
40 <= n <= 44  → 5 moves
49 <= n <= 51  → 7 moves
n == 54        → 9 moves
```

Every other `n` gives an even number of moves, so Alice loses.

## Dry Run

```text
n = 12
```

```text
10 <= 12 <= 18 → true
```

### Example

```text
n = 20
```

```text
20 is not in any winning range
```

Therefore:

```text
false
```

## Algorithm

1. Precompute the cumulative sums of `10, 9, 8, ...`.
2. Convert them into the ranges where the move count is odd.
3. Return `true` if `n` lies in any of those ranges.

## Complexity

* **Time:** `O(1)`
* **Space:** `O(1)`

## Notes / Tips

* A direct constant-time check, but harder to derive and easier to get wrong.
* Useful to verify Approach 2 against the thresholds.
* Under the constraints, `n <= 50`, so the last two ranges (`49..51` partially and `54`) are never fully reachable.

## Code

```cpp
class Solution {
public:
    bool canAliceWin(int n) {
        return (n >= 10 && n <= 18)
            || (n >= 27 && n <= 33)
            || (n >= 40 && n <= 44)
            || (n >= 49 && n <= 51)
            || n == 54;
    }
};
```

---

# Approach Comparison

| Approach                      | Time   | Space  | Status      |
| ----------------------------- | ------ | ------ | ----------- |
| Turn-by-Turn Simulation       | `O(1)` | `O(1)` | Brute       |
| Count Moves and Check Parity  | `O(1)` | `O(1)` | Better      |
| Precomputed Winning Ranges    | `O(1)` | `O(1)` | **Optimal** |

All three are bounded by at most 10 moves.

---

# Common Mistakes

* Returning `aliceTurn` instead of `!aliceTurn`. The player who is to move when the loop ends is the one who lost.
* Forgetting the case `n < 10`, where Alice cannot make her first move and loses.
* Letting `k` reach 0 without a guard, which can cause an infinite loop.

---

# Key Template

### Decrementing Move Simulation with Parity Check

```cpp
int moves = 0;

for (int k = 10; k > 0 && n >= k; k--) {
    n -= k;
    moves++;
}

return moves % 2 == 1;
```

### Turn Toggle Version

```cpp
int k = 10;
bool firstPlayerTurn = true;

while (k > 0 && n >= k) {
    n -= k;
    k--;
    firstPlayerTurn = !firstPlayerTurn;
}

return !firstPlayerTurn;
```

## Pattern Recognition

When you see:

```text
Two players
+
Fixed move sequence
+
Player who cannot move loses
```

Think:

```text
Simulate the game turn by turn
        ↓
Better: count the moves and check parity
        ↓
Optimal: precompute the winning ranges
```

The key observation is:

> **If the total number of successful moves is odd, Alice made the last move and Bob is stuck, so Alice wins.**