# Dynamic Programming — Detailed Intuition Methodology

> **How to use these notes**
>
> Dynamic Programming (DP) becomes easier when you stop thinking of it as “fill a table” and instead think of it as **define a subproblem, solve it once, and reuse the answer**.
>
> These notes preserve the nine patterns in the source: 1D DP, 2D DP, 0/1 Knapsack, Unbounded Knapsack, LCS family, LIS, Stock DP, Interval DP, and Bitmask DP. The source's quick-reference section lists nine patterns, although one paragraph says eight; this document consistently treats them as nine.
>
> The most important habit is to define the state in a complete sentence before writing a recurrence.

---

# 1. What Is Dynamic Programming?

## 1.1 The intuition

Imagine someone asks:

“How many different ways can you reach step 10 if you can climb either one or two steps at a time?”

A recursive solution might repeatedly calculate the number of ways to reach step 8, step 7, step 6, and so on. The same smaller questions are solved again and again.

DP avoids that repeated work:

- Solve the smaller problem once.
- Store its answer.
- Reuse the stored answer when another state needs it.

For climbing stairs:

\[
dp[i] = dp[i-1] + dp[i-2]
\]

The answer for step `i` depends on answers already computed for steps `i-1` and `i-2`.

## 1.2 The two properties behind DP

### 1. Overlapping subproblems

A recursive problem has overlapping subproblems when the same smaller state is reached through different recursive paths.

For example:

```text
fib(5)
├── fib(4)
│   ├── fib(3)
│   └── fib(2)
└── fib(3)
```

`fib(3)` is computed more than once.

Memoization stores the first result so later calls reuse it.

### 2. Optimal substructure

A problem has optimal substructure when an optimal solution can be built from optimal solutions to smaller subproblems.

For example, if the minimum cost to reach a cell can come from above or from the left, then the minimum cost to the current cell is:

\[
dp[i][j] = cost[i][j] + \min(dp[i-1][j], dp[i][j-1])
\]

The optimal answer for the current state is assembled from optimal answers to predecessor states.

**Important:** overlapping subproblems and optimal substructure are useful signals, but they do not by themselves tell you the state or recurrence. Those must be derived from the problem's decisions and constraints.

## 1.3 Recursion, memoization, tabulation, and space optimisation

These are not four different problems. They are different ways of evaluating the same recurrence.

| Approach | How it works | Main advantage | Main limitation |
|---|---|---|---|
| Recursion | Express the problem as smaller calls | Reveals the natural choices | Repeats work; may be exponential |
| Memoization (top-down) | Recursion + cache | Computes only reached states | Recursion overhead and stack |
| Tabulation (bottom-up) | Fill states in dependency order | No recursion overhead; clear iteration | Must determine a valid fill order |
| Space optimisation | Retain only predecessor values still needed | Reduces memory | May discard information needed for reconstruction |

### Top-down: recursion + cache

Start from the state representing the full problem. Recursively request smaller states. Before solving a state, check whether its answer is already cached.

### Bottom-up: tabulation

Start with base cases and compute states in an order where all dependencies are ready before a state is evaluated.

### Space optimisation

Look at the recurrence and ask which older values are still needed. If `dp[i]` uses only `dp[i-1]` and `dp[i-2]`, the entire table is unnecessary.

## 1.4 The universal DP design process

Use this sequence for almost every DP problem:

1. **Define the state:** What exact subproblem does `dp[...]` represent?
2. **Identify the choices:** What can I do at this state?
3. **Write the transition:** How does each choice lead to smaller states?
4. **Define base cases:** What are the smallest states whose answers are known?
5. **Choose an evaluation order:** What must be computed before this state?
6. **Identify the final answer:** Which state or combination of states answers the original problem?
7. **Analyse complexity:** How many states exist, and how much work is done per state?
8. **Optimise space only after the recurrence is correct.**

A useful state-definition template is:

> `dp[state]` represents **[the exact quantity]** using **[the exact prefix, suffix, interval, capacity, or subset]**.

Avoid vague definitions such as “dp stores the answer up to i” unless you explain what “answer” means.

## 1.5 State, transition, base case, answer

Consider House Robber:

```python
nums = [2, 7, 9, 3, 1]
```

Define:

> `dp[i]` = maximum amount that can be robbed from houses `0` through `i`, without robbing adjacent houses.

At house `i`, there are two choices:

- Skip it: the best value remains `dp[i-1]`.
- Rob it: house `i-1` must be skipped, so the value is `dp[i-2] + nums[i]`.

Therefore:

\[
dp[i] = \max(dp[i-1], dp[i-2] + nums[i])
\]

Base cases:

\[
dp[0] = nums[0]
\]

\[
dp[1] = \max(nums[0], nums[1])
\]

The answer is `dp[n-1]` for a non-empty array. An empty array has answer 0.

## 1.6 Converting recursion → memoization → tabulation

### Step 1 — Start with the recursive state

Write a function that solves the problem for a state. The function parameters should include every changing quantity that affects the answer.

For House Robber:

```python
def solve(i):
    if i == 0:
        return nums[0]
    if i == 1:
        return max(nums[0], nums[1])

    return max(
        solve(i - 1),
        nums[i] + solve(i - 2)
    )
```

This is easy to understand, but it repeats states.

### Step 2 — Add memoization

Cache by the changing parameter `i`.

```python
from functools import lru_cache

def robMemo(nums):
    n = len(nums)

    @lru_cache(maxsize=None)
    def solve(i):
        if i < 0:
            return 0

        return max(
            solve(i - 1),
            nums[i] + solve(i - 2)
        )

    return solve(n - 1)
```

Here the base case `i < 0` returns 0, so the recurrence works even for the first two positions. This version also handles an empty list: `solve(-1)` returns 0.

### Step 3 — Convert to tabulation

The memoized recurrence depends on smaller indices, so fill from left to right.

```python
def robTabulation(nums):
    n = len(nums)

    if n == 0:
        return 0

    dp = [0] * n
    dp[0] = nums[0]

    for i in range(1, n):
        skip = dp[i - 1]
        take = nums[i] + (dp[i - 2] if i >= 2 else 0)
        dp[i] = max(skip, take)

    return dp[-1]
```

### Step 4 — Optimise space

Only the previous two results are needed.

```python
def rob(nums):
    prev2 = 0
    prev1 = 0

    for value in nums:
        current = max(prev1, prev2 + value)
        prev2 = prev1
        prev1 = current

    return prev1
```

Time is O(n). Auxiliary DP space is O(1).

---

# 2. Pattern 1 — 1D DP (Linear)

## 2.1 When to recognise it

A 1D DP state is often indexed by a position, prefix length, amount, or step.

Look for problems where:

- The answer for position `i` depends on a few earlier positions.
- You need the number of ways to reach a position.
- You need a minimum or maximum cost for a prefix.
- You make a local choice such as take/skip, jump, or partition.

The source examples are Climbing Stairs and House Robber. Word Break and Partition Array for Maximum Sum are further prefix-DP examples.

## 2.2 Climbing Stairs

You can climb one or two steps at a time. Let:

> `dp[i]` = number of distinct ways to reach step `i`.

To arrive at step `i`, the final move must have come from:

- Step `i-1` using a one-step move.
- Step `i-2` using a two-step move.

These final moves are mutually exclusive, so add their counts:

\[
dp[i] = dp[i-1] + dp[i-2]
\]

Base cases:

\[
dp[0] = 1,\quad dp[1] = 1
\]

Here `dp[0] = 1` means there is one way to stay at the starting position: make no moves. This convention makes the recurrence work cleanly.

```python
def climbStairs(n):
    if n < 0:
        return 0

    prev2 = 1
    prev1 = 1

    for _ in range(2, n + 1):
        current = prev1 + prev2
        prev2 = prev1
        prev1 = current

    return prev1
```

For `n = 4`:

| Step | Calculation | Ways |
|---:|---|---:|
| 0 | Base | 1 |
| 1 | Base | 1 |
| 2 | 1 + 1 | 2 |
| 3 | 2 + 1 | 3 |
| 4 | 3 + 2 | 5 |

The recurrence is Fibonacci-shaped, but the interpretation comes from the final move.

## 2.3 House Robber

Define:

> `dp[i]` = maximum amount obtainable from houses `0..i`, with no two adjacent houses selected.

At each index:

\[
dp[i] = \max(dp[i-1], dp[i-2] + nums[i])
\]

Example:

```text
nums = [2, 7, 9, 3, 1]
```

| Index | Value | Skip | Take | `dp[i]` |
|---:|---:|---:|---:|---:|
| 0 | 2 | — | 2 | 2 |
| 1 | 7 | 2 | 7 | 7 |
| 2 | 9 | 7 | 2 + 9 = 11 | 11 |
| 3 | 3 | 11 | 7 + 3 = 10 | 11 |
| 4 | 1 | 11 | 11 + 1 = 12 | 12 |

The optimal choice is houses with values `2 + 9 + 1 = 12`.

## 2.4 Word Break: DP over prefixes

Word Break asks whether a string can be segmented into dictionary words.

Define:

> `dp[i]` = whether the prefix `s[:i]` can be segmented into dictionary words.

`dp[0] = True` because the empty prefix is valid.

For each end position `i`, try a previous cut position `j`. If:

- `dp[j]` is true, and
- `s[j:i]` is a dictionary word,

then `dp[i]` is true.

```python
def wordBreak(s, wordDict):
    words = set(wordDict)
    n = len(s)

    dp = [False] * (n + 1)
    dp[0] = True

    for end in range(1, n + 1):
        for start in range(end):
            if dp[start] and s[start:end] in words:
                dp[end] = True
                break

    return dp[n]
```

This illustrates why not all 1D DP transitions use only the previous two positions. A prefix state may examine many earlier cut positions.

With substring creation and hashing, a common upper bound is O(n³) character work in Python in the straightforward implementation; the number of `(start, end)` pairs is O(n²). Optimisations can restrict candidate word lengths or use a trie.

## 2.5 Partition Array for Maximum Sum

Define:

> `dp[i]` = maximum score obtainable from the first `i` elements.

If each partition may have length at most `k`, choose the final partition length `length` from 1 through `k`. Its score is:

\[
length \times \max(nums[i-length:i])
\]

Then:

\[
dp[i] = \max_{1 \le length \le k}
\left(dp[i-length] + length \times \max(nums[i-length:i])\right)
\]

Implementation:

```python
def maxSumAfterPartitioning(arr, k):
    n = len(arr)
    dp = [0] * (n + 1)

    for i in range(1, n + 1):
        current_max = 0

        for length in range(1, min(k, i) + 1):
            current_max = max(current_max, arr[i - length])

            candidate = (
                dp[i - length]
                + current_max * length
            )

            dp[i] = max(dp[i], candidate)

    return dp[n]
```

The state is still one-dimensional; the transition tries several possible final partition lengths.

## 2.6 Complexity and invariant

For a recurrence with O(1) work per state:

- Time: O(n).
- Space: O(n) for the table, often reducible to O(1).

For a recurrence trying up to `k` previous choices:

- Time: O(nk).
- Space: O(n), sometimes optimisable.

**Invariant to remember:** `dp[i]` has one precise meaning for a prefix or position. The transition considers every valid way the current prefix can be completed.

---

# 3. Pattern 2 — 2D DP (Grid and Two-Parameter States)

## 3.1 When to recognise it

A 2D state is useful when the subproblem needs two changing coordinates.

Common meanings include:

- Grid position `(row, col)`.
- Prefix lengths `(i, j)` for two strings.
- `(number of items considered, capacity)`.
- `(eggs, floors)` in Egg Dropping.

The important point is that “2D DP” describes the **shape of the state**, not one single recurrence.

## 3.2 Unique Paths

You start at the top-left of an `m × n` grid and can move only right or down.

Define:

> `dp[i][j]` = number of ways to reach cell `(i, j)` from `(0, 0)`.

To enter `(i, j)`, the last move must have come from:

- Above: `(i-1, j)`.
- Left: `(i, j-1)`.

Therefore:

\[
dp[i][j] = dp[i-1][j] + dp[i][j-1]
\]

For cells in the first row or first column, there is only one path: move straight right or straight down.

```python
def uniquePaths(m, n):
    if m <= 0 or n <= 0:
        return 0

    dp = [[1] * n for _ in range(m)]

    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1]

    return dp[m - 1][n - 1]
```

For a 3 × 3 grid:

```text
1  1  1
1  2  3
1  3  6
```

There are 6 paths to the bottom-right cell.

## 3.3 Minimum Path Sum

Now every cell has a cost. The goal is to minimise the sum of values along a path from top-left to bottom-right, moving only right or down.

Define:

> `dp[i][j]` = minimum path sum from the start to cell `(i, j)`.

The transition is:

\[
dp[i][j] = grid[i][j] + \min(dp[i-1][j], dp[i][j-1])
\]

The first row can only be reached from the left; the first column can only be reached from above.

```python
def minPathSum(grid):
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    dp = [[0] * cols for _ in range(rows)]

    dp[0][0] = grid[0][0]

    for i in range(1, rows):
        dp[i][0] = dp[i - 1][0] + grid[i][0]

    for j in range(1, cols):
        dp[0][j] = dp[0][j - 1] + grid[0][j]

    for i in range(1, rows):
        for j in range(1, cols):
            dp[i][j] = grid[i][j] + min(
                dp[i - 1][j],
                dp[i][j - 1]
            )

    return dp[-1][-1]
```

## 3.4 Space optimisation: one row

At cell `(i, j)`, only two values are needed:

- `dp[j]` before update represents the cell above.
- `dp[j-1]` after update represents the cell to the left.

```python
def minPathSumOptimized(grid):
    if not grid or not grid[0]:
        return 0

    cols = len(grid[0])
    dp = [float("inf")] * cols
    dp[0] = 0

    for row in grid:
        dp[0] += row[0]

        for j in range(1, cols):
            dp[j] = row[j] + min(dp[j], dp[j - 1])

    return dp[-1]
```

The row is updated from left to right, so `dp[j-1]` already contains the current row's left result while `dp[j]` still contains the previous row's above result.

Time O(rows × cols), auxiliary space O(cols).

## 3.5 Two-string DP: the same state shape, different meaning

For two strings `s1` and `s2`, define:

> `dp[i][j]` = answer using the first `i` characters of `s1` and the first `j` characters of `s2`.

That is also a 2D state, but the transitions depend on whether the current characters match and what operation is allowed.

This leads to the LCS family in Pattern 5.

## 3.6 Egg Dropping: two parameters, not a grid path

The source places Egg Dropping under 2D DP with state `(eggs, floors)`.

A state can be defined as:

> `dp[e][f]` = minimum number of drops needed in the worst case with `e` eggs and `f` floors.

The decision is which floor to drop from. The result depends on two possibilities:

- Egg breaks: search below with one fewer egg.
- Egg survives: search above with the same number of eggs.

For the classical minimax recurrence:

\[
dp[e][f] = 1 + \min_{1 \le x \le f}
\max(dp[e-1][x-1], dp[e][f-x])
\]

The `max` reflects the worst outcome; the outer `min` selects the drop floor minimising that worst case.

A direct implementation is:

```python
def eggDrop(eggs, floors):
    if floors == 0:
        return 0
    if eggs <= 0:
        raise ValueError("At least one egg is required")
    if eggs == 1:
        return floors

    dp = [[0] * (floors + 1) for _ in range(eggs + 1)]

    for e in range(1, eggs + 1):
        dp[e][0] = 0
        if floors >= 1:
            dp[e][1] = 1

    for f in range(1, floors + 1):
        dp[1][f] = f

    for e in range(2, eggs + 1):
        for f in range(2, floors + 1):
            best = float("inf")

            for x in range(1, f + 1):
                worst = 1 + max(
                    dp[e - 1][x - 1],
                    dp[e][f - x]
                )
                best = min(best, worst)

            dp[e][f] = best

    return dp[eggs][floors]
```

This straightforward recurrence takes O(eggs × floors²) time. More advanced formulations optimise it, but this version illustrates the state and minimax transition.

## 3.7 Complexity and invariant

For a grid with `m × n` cells:

- Time: O(mn).
- Space: O(mn), often reducible to O(n) when only one previous row is needed.

For two-string DP with lengths `m` and `n`:

- Time: typically O(mn).
- Space: typically O(mn), sometimes reducible to O(min(m, n)) for length-only results.

**Invariant to remember:** a 2D state records two independent pieces of information that are necessary to identify the subproblem; the meaning of each dimension must be explicit.

---

# 4. Pattern 3 — 0/1 Knapsack

## 4.1 Problem understanding

You have items. Each item has:

- A weight.
- A value.

Your backpack has capacity `W`. Maximise total value without exceeding the capacity.

Each item can be selected **at most once**.

This creates one decision per item:

- Take it.
- Skip it.

## 4.2 Define the state

For the 2D version:

> `dp[i][w]` = maximum value using the first `i` items with capacity `w`.

At item `i-1`, consider two choices.

### Skip

The current item is not used:

\[
skip = dp[i-1][w]
\]

### Take

Only possible when its weight fits:

\[
take = value[i-1] + dp[i-1][w-weight[i-1]]
\]

Notice both choices use the **previous row**. That prevents the current item from being selected again.

Transition:

\[
dp[i][w] =
\max(skip, take)
\]

when the item fits; otherwise only the skip choice is possible.

## 4.3 Implementation: 2D table

```python
def knapsack01(weights, values, capacity):
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        weight = weights[i - 1]
        value = values[i - 1]

        for w in range(capacity + 1):
            # Do not take the current item.
            dp[i][w] = dp[i - 1][w]

            # Take it only when it fits.
            if weight <= w:
                take = value + dp[i - 1][w - weight]
                dp[i][w] = max(dp[i][w], take)

    return dp[n][capacity]
```

## 4.4 Dry run

Items:

```text
item 1: weight 1, value 1
item 2: weight 3, value 4
item 3: weight 4, value 5

capacity = 4
```

The key states are:

- With no items, every capacity has value 0.
- After item 1, capacities 1 through 4 can achieve value 1.
- After item 2, capacity 4 can achieve value `1 + 4 = 5`.
- After item 3, capacity 4 can achieve value 5 by selecting item 3 alone.

The best value is 5. There are two optimal choices: item 1 + item 2, or item 3 alone.

## 4.5 1D optimisation — why iterate capacity downward?

We can compress the 2D table into one array because the transition only reads the previous item row.

```python
def knapsack01Optimized(weights, values, capacity):
    dp = [0] * (capacity + 1)

    for weight, value in zip(weights, values):
        for w in range(capacity, weight - 1, -1):
            dp[w] = max(
                dp[w],
                dp[w - weight] + value
            )

    return dp[capacity]
```

The loop goes **downward**.

Why? At capacity `w`, `dp[w-weight]` must still represent the answer before processing the current item. A descending loop ensures the source capacity has not yet been updated for this item.

If we loop upward, the same item could be reused during the same iteration, turning the transition into an unbounded-knapsack transition.

## 4.6 Subset Sum and Partition Equal Subset Sum

Subset Sum asks whether some subset has total sum equal to a target.

Define:

> `dp[s]` = whether a subset of processed numbers can form sum `s`.

Initial:

```python
dp[0] = True
```

For each number, update possible sums downward:

```python
def canPartition(nums):
    total = sum(nums)

    if total % 2:
        return False

    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True

    for num in nums:
        for s in range(target, num - 1, -1):
            dp[s] = dp[s] or dp[s - num]

    return dp[target]
```

Why target half? The array can be split into two equal-sum subsets exactly when the total sum is even and one subset sums to `total // 2`.

The descending loop is still essential because each number can be used only once.

## 4.7 Target Sum connection

Target Sum assigns either `+` or `-` to each number so the resulting expression equals `target`.

Let `P` be the sum of numbers assigned plus and `N` the sum assigned minus:

\[
P - N = target
\]

\[
P + N = total
\]

Adding:

\[
2P = total + target
\]

Therefore:

\[
P = \frac{total + target}{2}
\]

The problem can be reduced to counting subsets with sum `(total + target) // 2`, provided the value is integral and feasible.

A 1D count-DP version iterates downward so each number is used once:

```python
def findTargetSumWays(nums, target):
    total = sum(nums)

    if abs(target) > total:
        return 0

    if (total + target) % 2:
        return 0

    subset_sum = (total + target) // 2
    dp = [0] * (subset_sum + 1)
    dp[0] = 1

    for num in nums:
        for s in range(subset_sum, num - 1, -1):
            dp[s] += dp[s - num]

    return dp[subset_sum]
```

This also handles zeros correctly: for a zero, every `dp[s]` is added to itself, doubling the number of assignments, as it should.

## 4.8 Complexity

For `n` items and capacity `W`:

- Time: O(nW).
- 2D space: O(nW).
- 1D space: O(W).

This is **pseudo-polynomial**, not polynomial in the number of input bits: it depends on the numeric capacity `W`.

**Invariant to remember:** 0/1 means each item may contribute once. In a 1D compressed DP, iterate capacity downward so the current item cannot feed into itself.

---

# 5. Pattern 4 — Unbounded Knapsack

## 5.1 What changes from 0/1 Knapsack?

The item may be reused unlimited times.

That changes the take transition:

- 0/1: after taking the item, move to the previous item row.
- Unbounded: after taking the item, the same item is still available.

For a capacity-style 1D DP, this is why the loop usually moves **upward**.

## 5.2 Coin Change: minimum number of coins

Given coin denominations and an amount, find the fewest coins needed. Each denomination can be used repeatedly.

Define:

> `dp[x]` = minimum number of coins needed to make amount `x`.

Base case:

\[
dp[0] = 0
\]

For every amount, try each coin that does not exceed it:

\[
dp[x] = \min_{coin \le x}(dp[x-coin] + 1)
\]

```python
def coinChange(coins, amount):
    inf = amount + 1
    dp = [inf] * (amount + 1)
    dp[0] = 0

    for value in range(1, amount + 1):
        for coin in coins:
            if coin <= value:
                dp[value] = min(
                    dp[value],
                    dp[value - coin] + 1
                )

    return -1 if dp[amount] == inf else dp[amount]
```

For coins `[1, 3, 4]` and amount 6:

| Amount | Best construction | Minimum coins |
|---:|---|---:|
| 0 | Empty selection | 0 |
| 1 | 1 | 1 |
| 2 | 1 + 1 | 2 |
| 3 | 3 | 1 |
| 4 | 4 | 1 |
| 5 | 4 + 1 | 2 |
| 6 | 3 + 3 | 2 |

The answer is 2.

This amount-first recurrence is often easier to derive than a table indexed by item and capacity.

## 5.3 Coin Change 2: count combinations

Now ask for the number of combinations, not the minimum number of coins.

Define:

> `dp[x]` = number of combinations that make amount `x` using the coins processed so far.

Initial:

```python
dp[0] = 1
```

For each coin, iterate amounts upward:

```python
def change(amount, coins):
    dp = [0] * (amount + 1)
    dp[0] = 1

    for coin in coins:
        for value in range(coin, amount + 1):
            dp[value] += dp[value - coin]

    return dp[amount]
```

Why coin-first order? It counts combinations without treating different coin orderings as different answers. For example, `1 + 2` and `2 + 1` are one combination.

If amount were the outer loop and coin the inner loop, the update could count permutations/orderings instead.

## 5.4 Loop direction and loop order are not decoration

| Problem type | Typical compressed loop | Why |
|---|---|---|
| 0/1 knapsack | Capacity downward | Prevent reuse of current item |
| Unbounded knapsack | Capacity upward | Allow current item to be reused |
| Count coin combinations | Coin outer, amount upward | Count combinations, not orderings |
| Count ordered compositions | Amount outer, choice inner | Different orders may count separately |

The recurrence and desired counting convention determine the loop order. Do not memorise “unbounded always upward” without checking the state and meaning.

## 5.5 Rod Cutting

Rod Cutting asks for the maximum revenue from cutting a rod into lengths whose prices are known. Each length can be used multiple times.

Define:

> `dp[length]` = maximum revenue obtainable for a rod of this length.

For each rod length, try the first piece length and reuse the same price list for the remaining length.

```python
def rodCutting(prices, n):
    dp = [0] * (n + 1)

    for length in range(1, n + 1):
        best = float("-inf")

        for piece in range(1, length + 1):
            price = prices[piece - 1]
            best = max(
                best,
                price + dp[length - piece]
            )

        dp[length] = best

    return dp[n]
```

This allows repeated use of a piece size.

## 5.6 Complexity and invariant

For `amount` and `c` coin types:

- Time: O(amount × c).
- Space: O(amount).

**Invariant to remember:** unbounded reuse means the take transition may refer to a state that still has access to the same item. For a 1D capacity loop, upward iteration allows that reuse.

---

# 6. Pattern 5 — Longest Common Subsequence (LCS) Family

## 6.1 What is a subsequence?

A subsequence keeps the relative order of selected characters but does not require them to be adjacent.

For:

```text
s = "ABCDE"
```

Examples:

- `"ACE"` is a subsequence.
- `"BCD"` is a subsequence.
- `"AEC"` is not, because the order changes.

A substring must be contiguous. A subsequence does not.

## 6.2 LCS problem

Given two strings, find the length of their longest common subsequence.

Example:

```text
s1 = "ABCB"
s2 = "BDCAB"
```

One longest common subsequence is `"BCB"`, with length 3.

## 6.3 Define the state

Let:

> `dp[i][j]` = length of the LCS between the first `i` characters of `s1` and the first `j` characters of `s2`.

Using prefix lengths rather than character indices gives a convenient empty-string base row and column.

\[
dp[0][j] = 0,\quad dp[i][0] = 0
\]

## 6.4 Derive the transition

There are two cases.

### Case 1 — Last characters match

If `s1[i-1] == s2[j-1]`, these two equal characters can extend a common subsequence of the previous prefixes:

\[
dp[i][j] = 1 + dp[i-1][j-1]
\]

### Case 2 — Last characters differ

They cannot both be the final matched character. One optimal solution must exclude one of them:

- Drop the last character of `s1`.
- Or drop the last character of `s2`.

Take the better result:

\[
dp[i][j] = \max(dp[i-1][j], dp[i][j-1])
\]

## 6.5 Implementation

```python
def longestCommonSubsequence(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = 1 + dp[i - 1][j - 1]
            else:
                dp[i][j] = max(
                    dp[i - 1][j],
                    dp[i][j - 1]
                )

    return dp[m][n]
```

For `"ABCB"` and `"BDCAB"`, the final result is 3.

## 6.6 Reconstruct an LCS

If the problem asks for the actual subsequence, not only its length, walk backward from `(m, n)`:

- If characters match, include the character and move diagonally.
- Otherwise, move toward the neighbour with the larger DP value.

```python
def buildLCS(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    result = []
    i, j = m, n

    while i > 0 and j > 0:
        if text1[i - 1] == text2[j - 1]:
            result.append(text1[i - 1])
            i -= 1
            j -= 1
        elif dp[i - 1][j] >= dp[i][j - 1]:
            i -= 1
        else:
            j -= 1

    result.reverse()
    return "".join(result)
```

When the two alternatives tie, either direction may lead to a valid LCS; the exact sequence returned need not be unique.

## 6.7 Edit Distance

Edit Distance asks for the minimum number of insertions, deletions, and replacements to transform one string into another.

Define:

> `dp[i][j]` = minimum operations to transform the first `i` characters of `word1` into the first `j` characters of `word2`.

Base cases:

- Transform a prefix of length `i` into empty string: delete `i` characters.
- Transform empty string into a prefix of length `j`: insert `j` characters.

If the last characters match:

\[
dp[i][j] = dp[i-1][j-1]
\]

Otherwise choose the cheapest operation:

\[
dp[i][j] =
1 + \min(
dp[i-1][j],\;
dp[i][j-1],\;
dp[i-1][j-1]
)
\]

These correspond to delete, insert, and replace.

```python
def minDistance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(m + 1):
        dp[i][0] = i

    for j in range(n + 1):
        dp[0][j] = j

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(
                    dp[i - 1][j],      # delete
                    dp[i][j - 1],      # insert
                    dp[i - 1][j - 1]   # replace
                )

    return dp[m][n]
```

## 6.8 Longest Palindromic Subsequence

A palindrome reads the same forward and backward.

The source connection is:

\[
LPS(s) = LCS(s, reverse(s))
\]

Therefore, the LCS length between a string and its reverse gives the length of its longest palindromic subsequence.

```python
def longestPalindromeSubseq(s):
    return longestCommonSubsequence(s, s[::-1])
```

This is a useful length reduction. If reconstructing a palindrome, take care with LCS tie choices and validate the reconstructed sequence; the two strings' shared subsequence must also be a palindrome for a direct reconstruction to be accepted.

## 6.9 Distinct Subsequences

A related two-string DP asks: how many subsequences of `s` equal `t`?

Define:

> `dp[i][j]` = number of ways the first `i` characters of `s` can form the first `j` characters of `t`.

If the current characters match, there are two choices:

- Use `s[i-1]` to match `t[j-1]`.
- Skip `s[i-1]`.

If they differ, only the skip choice remains.

\[
dp[i][j] =
\begin{cases}
dp[i-1][j-1] + dp[i-1][j], & s[i-1] = t[j-1] \\
dp[i-1][j], & \text{otherwise}
\end{cases}
\]

Base cases:

- Empty `t` can be formed in one way: choose nothing.
- Non-empty `t` cannot be formed from empty `s`.

```python
def numDistinct(s, t):
    m, n = len(s), len(t)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(m + 1):
        dp[i][0] = 1

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            dp[i][j] = dp[i - 1][j]

            if s[i - 1] == t[j - 1]:
                dp[i][j] += dp[i - 1][j - 1]

    return dp[m][n]
```

## 6.10 Complexity and invariant

For two strings of lengths `m` and `n`:

- Time: O(mn).
- Space: O(mn), reducible to O(min(m, n)) for length-only variants in many cases.

**Invariant to remember:** the two indices describe prefixes of two sequences. Matching or skipping the final character determines how the current prefix pair relates to smaller prefix pairs.

---

# 7. Pattern 6 — Longest Increasing Subsequence (LIS)

## 7.1 Problem understanding

Given an array, find the length of the longest subsequence whose values are strictly increasing.

Subsequence means we can skip elements, but the original relative order must remain.

Example:

```text
arr = [3, 1, 4, 2, 5]
```

One LIS is:

```text
[1, 2, 5]
```

Another is:

```text
[3, 4, 5]
```

The length is 3.

## 7.2 O(n²) DP: define the state by the ending index

Define:

> `dp[i]` = length of the longest increasing subsequence that ends exactly at index `i`.

This phrase “ends exactly at i” is crucial. It is not the LIS of the whole prefix.

A subsequence ending at `i` can extend any earlier subsequence ending at `j` when:

- `j < i`, and
- `arr[j] < arr[i]`.

So:

\[
dp[i] = 1 + \max_{\substack{j < i\\arr[j] < arr[i]}} dp[j]
\]

If no earlier value is smaller, `dp[i] = 1` because the element itself is a subsequence.

```python
def lengthOfLISQuadratic(nums):
    if not nums:
        return 0

    n = len(nums)
    dp = [1] * n

    for i in range(n):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)

    return max(dp)
```

For `[3, 1, 4, 2, 5]`:

| Index | Value | Valid earlier values | `dp[i]` |
|---:|---:|---|---:|
| 0 | 3 | None | 1 |
| 1 | 1 | None | 1 |
| 2 | 4 | 3, 1 | 2 |
| 3 | 2 | 1 | 2 |
| 4 | 5 | 3, 1, 4, 2 | 3 |

The answer is `max(dp) = 3`, because the best subsequence may end at any index.

## 7.3 O(n log n): patience sorting / tails

For each subsequence length `k`, maintain the smallest possible tail value of an increasing subsequence of length `k`.

Call the list `tails`.

Example:

```text
nums = [3, 1, 4, 2, 5]
```

Process:

| Value | `tails` after processing | Intuition |
|---:|---|---|
| 3 | `[3]` | Smallest tail for length 1 |
| 1 | `[1]` | Improve the tail for length 1 |
| 4 | `[1, 4]` | Extend to length 2 |
| 2 | `[1, 2]` | Improve the tail for length 2 |
| 5 | `[1, 2, 5]` | Extend to length 3 |

The length of `tails` is the LIS length.

For a **strictly increasing** subsequence, use the first position whose value is greater than or equal to the current value (`bisect_left`).

```python
from bisect import bisect_left

def lengthOfLIS(nums):
    tails = []

    for value in nums:
        index = bisect_left(tails, value)

        if index == len(tails):
            tails.append(value)
        else:
            tails[index] = value

    return len(tails)
```

Do not interpret `tails` as an actual LIS sequence at every intermediate step. It stores optimal tail values for each possible length. Reconstructing an LIS requires additional parent/index tracking.

For a **non-decreasing** subsequence, use `bisect_right` instead.

## 7.4 Why the binary search is valid

The `tails` values are maintained in increasing order. For a new value, binary search finds the first tail it can improve.

- If the new value is larger than all tails, it extends the longest known subsequence.
- Otherwise, replacing the first tail that is `>= value` creates a smaller/equal tail for that length, which is more useful for future extensions.

This maintains the best possible tail for each length without explicitly storing every subsequence.

## 7.5 Related problems

- Longest Bitonic Subsequence: increasing subsequence ending at each index plus decreasing subsequence starting there.
- Largest Divisible Subset: after sorting, extend a subset when the divisibility condition holds.
- String Chain: sort by length, then extend when one word can follow another by adding a character.
- Russian Doll Envelopes: sort one dimension carefully, then apply an LIS-style method to the other dimension. Equal first dimensions require a descending secondary order to avoid invalid nesting.

## 7.6 Complexity

| Method | Time | Space |
|---|---:|---:|
| DP | O(n²) | O(n) |
| Tails + binary search | O(n log n) | O(n) |

**Invariant to remember:** in O(n²) DP, `dp[i]` means LIS ending exactly at `i`; in the optimised method, `tails[k]` is the smallest achievable tail for a subsequence of length `k+1`.

---

# 8. Pattern 7 — Stock Buy/Sell DP

## 8.1 Why stock problems are state-machine DP

Stock problems describe decisions over time. On each day you may:

- Buy.
- Sell.
- Hold / do nothing.
- Be prevented from buying or selling due to cooldown or transaction limits.

Your future choices depend on the state you are in. This makes the problem a **state machine**.

A useful state often includes:

- Day or index.
- Whether you are holding a stock.
- How many transactions remain.
- Whether you are in cooldown.

Do not begin by memorising a formula. First define what each state means.

## 8.2 One transaction: track the minimum price so far

The simplest variant allows at most one buy and one sell.

For each day:

- Keep the lowest price seen so far.
- Calculate the profit if selling today.
- Keep the best profit seen so far.

```python
def maxProfitOneTransaction(prices):
    min_price = float("inf")
    best_profit = 0

    for price in prices:
        min_price = min(min_price, price)
        best_profit = max(best_profit, price - min_price)

    return best_profit
```

Example:

```text
prices = [7, 1, 5, 3, 6, 4]
```

The minimum price becomes 1. Selling at 6 yields profit 5, which is the maximum.

This is a compact form of DP with two running states. It does not cover the more complex variants by itself.

## 8.3 Unlimited transactions: holding / not holding

Assume you may complete as many transactions as you like, but you cannot hold more than one stock at a time.

Define at the end of day `i`:

- `cash`: maximum profit when not holding a stock.
- `hold`: maximum profit when holding a stock.

Transitions using today's price `p`:

- To end in cash: either remain in cash or sell a stock held yesterday.
- To end holding: either keep holding or buy today using yesterday's cash.

\[
cash_i = \max(cash_{i-1}, hold_{i-1} + p)
\]

\[
hold_i = \max(hold_{i-1}, cash_{i-1} - p)
\]

Use previous-day values for both transitions so today's sell cannot be immediately reused as today's buy unless the problem convention explicitly allows it.

```python
def maxProfitUnlimited(prices):
    cash = 0
    hold = float("-inf")

    for price in prices:
        previous_cash = cash
        previous_hold = hold

        cash = max(previous_cash, previous_hold + price)
        hold = max(previous_hold, previous_cash - price)

    return cash
```

## 8.4 At most k transactions

Define:

> `dp[day][transactions][holding]` = best profit after processing `day` prices, with a specified transaction budget and holding state.

One common recursion uses the remaining number of sells (completed transactions):

- If not holding: skip or buy.
- If holding: skip or sell; selling consumes one transaction.

A top-down version:

```python
from functools import lru_cache

def maxProfitK(k, prices):
    n = len(prices)

    @lru_cache(maxsize=None)
    def solve(day, transactions_left, holding):
        if day == n:
            return 0 if not holding else float("-inf")

        # Do nothing today.
        best = solve(day + 1, transactions_left, holding)

        if holding:
            if transactions_left > 0:
                best = max(
                    best,
                    prices[day] + solve(
                        day + 1,
                        transactions_left - 1,
                        0
                    )
                )
        else:
            if transactions_left > 0:
                best = max(
                    best,
                    -prices[day] + solve(
                        day + 1,
                        transactions_left,
                        1
                    )
                )

        return best

    return solve(0, k, 0)
```

Here `transactions_left` counts the number of sells still allowed. Buying does not reduce it; selling completes a transaction and reduces it by one.

An equivalent formulation can count transactions differently, but the state contract must match the transition.

## 8.5 Transaction fee

If a fee is charged per completed transaction, subtract it when selling (or when buying, as long as the convention is consistent).

Using the cash/hold states:

```python
def maxProfitWithFee(prices, fee):
    cash = 0
    hold = float("-inf")

    for price in prices:
        previous_cash = cash
        previous_hold = hold

        cash = max(previous_cash, previous_hold + price - fee)
        hold = max(previous_hold, previous_cash - price)

    return cash
```

## 8.6 Cooldown

After selling, you cannot buy on the next day.

Use states such as:

- `hold`: holding a stock.
- `sold`: sold today; tomorrow is a cooldown day.
- `rest`: not holding and allowed to buy.

Transitions:

\[
hold_i = \max(hold_{i-1}, rest_{i-1} - price_i)
\]

\[
sold_i = hold_{i-1} + price_i
\]

\[
rest_i = \max(rest_{i-1}, sold_{i-1})
\]

```python
def maxProfitCooldown(prices):
    if not prices:
        return 0

    hold = float("-inf")
    sold = float("-inf")
    rest = 0

    for price in prices:
        previous_hold = hold
        previous_sold = sold
        previous_rest = rest

        hold = max(previous_hold, previous_rest - price)
        sold = previous_hold + price
        rest = max(previous_rest, previous_sold)

    return max(sold, rest)
```

A buy on day `i` uses `rest` from day `i-1`, not `sold` from day `i-1`, so the cooldown is enforced.

## 8.7 Complexity

- One transaction: O(n) time, O(1) space.
- Unlimited transactions with two states: O(n) time, O(1) space.
- At most `k` transactions: commonly O(nk) time and O(k) space in a tabulated optimisation.
- Fee/cooldown: O(n) time, O(1) space.

**Invariant to remember:** the DP state must describe the trading condition at the end of a day. Transitions represent legal actions from yesterday's states; constraints change which transitions are allowed or their costs.

---

# 9. Pattern 8 — Interval DP

## 9.1 Problem understanding

Interval DP is useful when the subproblem is defined over a contiguous range `[i, j]`, and solving that interval requires trying a split point `k`.

Examples:

- Matrix Chain Multiplication.
- Burst Balloons.
- Minimum Cost to Cut a Stick.
- Palindrome Partitioning II.

The key question is often:

> What should be the **last operation** performed inside this interval?

Choosing the last operation can make the left and right subproblems independent.

## 9.2 General interval state

Define:

> `dp[i][j]` = the optimal answer for the interval from `i` to `j`.

Try each valid split or final decision `k`:

\[
dp[i][j] = \operatorname{best}_{k \in [i,j]}
\left(
dp[i][k] + dp[k+1][j] + cost(i,k,j)
\right)
\]

The exact boundaries and cost depend on the problem. Do not copy this formula blindly; first decide whether subintervals are inclusive or exclusive.

## 9.3 Why fill by interval length?

A large interval depends on smaller intervals.

For example, if `dp[i][j]` uses `dp[i][k]` and `dp[k+1][j]`, both subintervals are shorter than `[i, j]`.

Therefore:

1. Initialise empty or single-element intervals.
2. Compute intervals of length 2.
3. Then length 3.
4. Continue until the full interval.

This guarantees dependencies are already computed.

## 9.4 Burst Balloons: choose the last balloon

Given:

```text
nums = [3, 1, 5, 8]
```

When a balloon is burst, the coins gained are the product of its value and the values of its current neighbours.

The neighbour relationship changes as balloons are removed. That makes “which balloon is first?” awkward.

Instead, ask:

**Which balloon is burst last in this interval?**

If balloon `k` is last, all balloons to its left and right inside the interval have already been removed. Its neighbours at that final moment are the fixed boundary values.

Add sentinel balloons:

```text
arr = [1, 3, 1, 5, 8, 1]
```

Define:

> `dp[left][right]` = maximum coins from bursting all balloons strictly between `left` and `right`. The boundary balloons at `left` and `right` are not burst as part of this interval.

If `k` is the final balloon burst between the boundaries:

\[
candidate =
dp[left][k] +
arr[left] \times arr[k] \times arr[right] +
dp[k][right]
\]

Try every `k` strictly between `left` and `right`:

\[
dp[left][right] =
\max_{left < k < right}
candidate
\]

### Implementation

```python
def maxCoins(nums):
    values = [1] + nums + [1]
    n = len(values)

    # dp[left][right] covers the open interval (left, right).
    dp = [[0] * n for _ in range(n)]

    # Fill shorter intervals before longer intervals.
    for gap in range(2, n):
        for left in range(n - gap):
            right = left + gap

            best = 0

            for last in range(left + 1, right):
                coins = (
                    dp[left][last]
                    + values[left] * values[last] * values[right]
                    + dp[last][right]
                )

                best = max(best, coins)

            dp[left][right] = best

    return dp[0][n - 1]
```

For `[3, 1, 5, 8]`, the answer is 167.

### A corrected intermediate table

The source's interval-DP visualization contains inconsistent intermediate values. With the open-interval definition above and padded values `[1, 3, 1, 5, 8, 1]`, selected correct states are:

| State | Balloons inside | Value |
|---|---|---:|
| `dp[0][2]` | `[3]` | 3 |
| `dp[1][3]` | `[1]` | 15 |
| `dp[2][4]` | `[5]` | 40 |
| `dp[3][5]` | `[8]` | 40 |
| `dp[1][4]` | `[1, 5]` | 135 |
| `dp[2][5]` | `[5, 8]` | 48 |
| `dp[1][5]` | `[1, 5, 8]` | 159 |
| `dp[0][5]` | `[3, 1, 5, 8]` | 167 |

This corrected definition is important: `dp[left][right]` excludes both boundary indices.

## 9.5 Matrix Chain Multiplication

Given matrices:

```text
A1: p0 × p1
A2: p1 × p2
...
An: p(n-1) × pn
```

Matrix multiplication is associative, but the order of parenthesisation changes the number of scalar multiplications.

Define:

> `dp[i][j]` = minimum scalar multiplications needed to multiply matrices `Ai` through `Aj`.

Try the final split after matrix `k`:

\[
dp[i][j] =
\min_{i \le k < j}
\left(
dp[i][k] + dp[k+1][j] + p_{i-1}p_kp_j
\right)
\]

The last term is the cost of multiplying the two resulting matrices.

```python
def matrixChainOrder(dimensions):
    # Matrix i has dimensions dimensions[i-1] x dimensions[i].
    n = len(dimensions) - 1

    if n <= 1:
        return 0

    dp = [[0] * (n + 1) for _ in range(n + 1)]

    for length in range(2, n + 1):
        for i in range(1, n - length + 2):
            j = i + length - 1
            dp[i][j] = float("inf")

            for k in range(i, j):
                cost = (
                    dp[i][k]
                    + dp[k + 1][j]
                    + dimensions[i - 1] * dimensions[k] * dimensions[j]
                )

                dp[i][j] = min(dp[i][j], cost)

    return dp[1][n]
```

## 9.6 Minimum Cost to Cut a Stick

Sort the cut positions and add boundaries `0` and `n`.

A cut costs the current segment length. The first cut in an interval determines two smaller independent segments.

This is another interval DP where the choice is the first cut (rather than last cut). The recurrence shape is analogous to matrix-chain multiplication.

## 9.7 Palindrome Partitioning II

The goal is the minimum number of cuts needed to partition a string into palindromic substrings.

One approach:

1. Precompute `pal[i][j]`: whether substring `s[i:j+1]` is a palindrome.
2. Define a prefix DP for minimum cuts.

This is related to interval reasoning, although a common efficient solution uses a palindrome table plus 1D prefix DP.

```python
def minCut(s):
    n = len(s)

    if n <= 1:
        return 0

    pal = [[False] * n for _ in range(n)]

    for right in range(n):
        for left in range(right, -1, -1):
            if (
                s[left] == s[right]
                and (right - left <= 2 or pal[left + 1][right - 1])
            ):
                pal[left][right] = True

    # cuts[i] = minimum cuts needed for s[:i]
    cuts = [0] * (n + 1)
    cuts[0] = -1  # makes a palindromic whole prefix require zero cuts

    for end in range(1, n + 1):
        cuts[end] = end - 1

        for start in range(end):
            if pal[start][end - 1]:
                cuts[end] = min(cuts[end], cuts[start] + 1)

    return cuts[n]
```

## 9.8 Complexity

For a typical interval DP with O(n²) intervals and O(n) split points:

- Time: O(n³).
- Space: O(n²).

Palindrome partitioning with precomputed palindrome checks and prefix DP is O(n²) time and O(n²) space.

**Invariant to remember:** define exactly what interval `dp[i][j]` covers, decide whether the split describes the first or last operation, and fill shorter intervals before longer ones.

---

# 10. Pattern 9 — Bitmask DP (DP on Subsets)

## 10.1 When to recognise it

Bitmask DP is useful when:

- The number of elements is small, often around 20 or fewer.
- The state depends on which elements have been selected, visited, assigned, or used.
- A regular boolean array or set would need to be part of the DP key.

An `n`-bit integer compactly represents a subset of `n` elements.

For example, with 4 elements:

```text
mask = 1011
```

means elements 0, 1, and 3 are selected (depending on the chosen bit-to-index convention).

## 10.2 Bit operations

To test whether bit `j` is set:

```python
if mask & (1 << j):
    ...
```

To set bit `j`:

```python
new_mask = mask | (1 << j)
```

To clear bit `j`:

```python
new_mask = mask & ~(1 << j)
```

To toggle bit `j`:

```python
new_mask = mask ^ (1 << j)
```

To count set bits in modern Python:

```python
count = mask.bit_count()
```

All elements are selected when:

```python
full_mask = (1 << n) - 1
```

## 10.3 Assignment DP

Suppose `n` people must be assigned to `n` jobs, and `cost[i][j]` is the cost of assigning person `i` to job `j`.

Define:

> `dp[mask]` = minimum cost after assigning the set of jobs represented by `mask` to the first `k` people, where `k = number of set bits in mask`.

The number of assigned jobs tells us which person is next:

\[
k = popcount(mask)
\]

For each unassigned job `j`, transition to:

\[
newMask = mask \;|\; (1 \ll j)
\]

\[
dp[newMask] = \min(dp[newMask], dp[mask] + cost[k][j])
\]

## 10.4 Implementation

```python
def minAssignmentCost(cost):
    n = len(cost)

    if n == 0:
        return 0

    if any(len(row) != n for row in cost):
        raise ValueError("Cost matrix must be square")

    full_mask = (1 << n) - 1
    inf = float("inf")

    dp = [inf] * (1 << n)
    dp[0] = 0

    for mask in range(1 << n):
        person = mask.bit_count()

        if person == n:
            continue

        for job in range(n):
            if mask & (1 << job):
                continue

            new_mask = mask | (1 << job)

            dp[new_mask] = min(
                dp[new_mask],
                dp[mask] + cost[person][job]
            )

    return dp[full_mask]
```

## 10.5 Dry run intuition

For 3 people and 3 jobs:

- `000`: no jobs assigned; cost 0.
- `001`: job 0 assigned to person 0.
- `011`: jobs 0 and 1 assigned to the first two people.
- `111`: all jobs assigned; all people have a job.

From each mask, add one previously unused job. The bit count determines the next person.

## 10.6 Travelling Salesperson Problem (TSP)

For TSP, a state generally needs both:

- The set of visited cities.
- The current city.

Define:

> `dp[mask][u]` = minimum cost to start at the chosen source, visit exactly the cities in `mask`, and finish at city `u`.

From city `u`, move to an unvisited city `v`:

\[
dp[mask \cup \{v\}][v] =
\min(
dp[mask \cup \{v\}][v],
dp[mask][u] + cost[u][v]
)
\]

After all cities are visited, add the cost to return to the starting city (for a tour).

The extra current-city dimension is essential. `dp[mask]` alone cannot distinguish where the route currently ends.

## 10.7 Complexity

For the simple assignment DP:

- States: O(2ⁿ).
- Transitions per state: O(n).
- Time: O(2ⁿ × n).
- Space: O(2ⁿ).

For TSP with current-city dimension:

- States: O(2ⁿ × n).
- Transitions: O(n) per state.
- Time: O(2ⁿ × n²).
- Space: O(2ⁿ × n).

This exponential state space is why bitmask DP is suited to small `n`.

**Invariant to remember:** the mask precisely represents the subset chosen so far. Add any other parameter (such as current location) when the future depends on it too.

---

# 11. How the Nine Patterns Connect

| Pattern | Typical state | Choice / transition shape | Common examples |
|---|---|---|---|
| 1D DP | Index or prefix length | Use earlier prefix states | Climbing Stairs, House Robber, Word Break |
| 2D DP | Two indices / coordinates | Combine predecessor states | Unique Paths, Minimum Path Sum, LCS |
| 0/1 Knapsack | Item index + capacity | Take or skip once | Subset Sum, Partition, Target Sum |
| Unbounded Knapsack | Amount / capacity | Reuse an item | Coin Change, Rod Cutting |
| LCS family | Two prefix indices | Match, skip, insert/delete/replace | LCS, Edit Distance, Distinct Subsequences |
| LIS | Ending index or tails | Extend a valid earlier element | LIS, Bitonic Subsequence |
| Stock DP | Day + holding/transaction state | Buy, sell, hold | Stock with fee/cooldown/k transactions |
| Interval DP | Left and right boundaries | Try a split / final operation | Burst Balloons, Matrix Chain |
| Bitmask DP | Subset mask (+ other state) | Add an unused element | Assignment, TSP |

## 11.1 The real meta-skill: state design

Most DP mistakes begin before the recurrence.

A state must include every piece of information that affects future choices. Examples:

- House Robber: current index is enough.
- LCS: both prefix lengths are required.
- Knapsack: item progress and remaining capacity are required.
- Stock with transaction limit: day, holding state, and transactions left are required.
- TSP: visited set and current city are required.

If two situations have the same DP state but different possible futures, the state is missing information.

## 11.2 State compression is not the same as changing the recurrence

A 2D table may be compressed to one row because the recurrence needs only the previous row and the current row's already-computed values.

But the update direction is important:

- 0/1 Knapsack: downward capacity loop.
- Unbounded Knapsack: upward capacity loop.
- Grid DP: left-to-right row update when each cell needs the cell above and left.
- LCS length: one-row optimisation is possible, but preserve the old diagonal value before overwriting it.

Never space-optimise until the full-table dependency is clear.

---

# 12. Problem → Pattern Cross-References

This table follows the source notes' pattern homes and avoids placing the same problem in multiple primary categories.

| Problem | Home pattern | Why it belongs there / related idea |
|---|---|---|
| Climbing Stairs | 1D DP | Ways to reach a step from a few previous steps |
| House Robber | 1D DP | Take-or-skip recurrence across a linear sequence |
| Word Break | 1D DP | Prefix DP tries possible final dictionary word |
| Partition Array for Maximum Sum | 1D DP | Try each allowed final partition length |
| Unique Paths | 2D DP | Each cell combines paths from top and left |
| Minimum Path Sum | 2D DP | Minimise cost over predecessor cells |
| Egg Dropping | 2D DP | State is eggs and floors; minimax over drop floor |
| Subset Sum | 0/1 Knapsack | Select each number at most once to hit a target |
| Target Sum | 0/1 Knapsack | Transform signs into a subset-count problem |
| Partition Equal Subset Sum | 0/1 Knapsack | Find a subset of half the total sum |
| Coin Change (minimum coins) | Unbounded Knapsack | Reuse denominations to minimise count |
| Coin Change 2 | Unbounded Knapsack | Count combinations with unlimited coin use |
| Rod Cutting | Unbounded Knapsack | Reuse piece lengths to maximise revenue |
| Longest Common Subsequence | LCS family | Compare two prefixes and match or skip |
| Edit Distance | LCS family | Two-string DP with insert/delete/replace |
| Longest Palindromic Subsequence | LCS family | LCS of string and its reverse gives the length |
| Distinct Subsequences | LCS family | Count ways to form one string from another |
| Longest Increasing Subsequence | LIS | Extend subsequences ending at earlier smaller values |
| Longest Bitonic Subsequence | LIS | Combine increasing and decreasing subsequence lengths |
| Largest Divisible Subset | LIS | Sort and extend under divisibility relation |
| String Chain | LIS | Sort by length and extend by predecessor relation |
| Russian Doll Envelopes | LIS | Sort one dimension and run LIS on the other |
| Best Time to Buy and Sell Stock variants | Stock DP | State machine over day, holding, and constraints |
| Matrix Chain Multiplication | Interval DP | Try the final multiplication split |
| Burst Balloons | Interval DP | Choose the last balloon burst in an interval |
| Minimum Cost to Cut a Stick | Interval DP | Try which cut divides the interval |
| Palindrome Partitioning II | Interval DP family | Palindrome intervals plus prefix minimum cuts |
| Travelling Salesperson Problem | Bitmask DP | Visited subset plus current city |
| Assignment Problem | Bitmask DP | Assigned-job mask determines next person |
| Shortest Path Visiting All Nodes | Bitmask DP family | State includes visited set and current node |
| Partition to K Equal Subsets | Bitmask / subset DP family | Track used elements and partial bucket state |

## 12.1 Cross-topic homes retained from the source

| Problem | Primary home | Why it is not placed in this DP catalogue |
|---|---|---|
| Maximum Product Subarray | Array / Kadane's family | Linear scan tracks running maximum and minimum products |
| Longest Palindromic Substring | String | Expand-around-centre is the source's preferred home |
| Maximal Rectangle | Stack & Queue | Monotonic stack per row |
| Count Square Submatrices | 2D DP | Pure grid DP |

---

# 13. DP Decision Flow

Use this after defining the problem and identifying the state shape.

```mermaid
flowchart TD
    A([DP Problem]) --> B{What defines a subproblem?}
    B -->|One index or prefix| C{Few previous choices?}
    C -->|Yes| D[1D DP]
    C -->|Many earlier endpoints| E[Prefix / subsequence DP]
    B -->|Two indices| F{What do they represent?}
    F -->|Grid coordinates| G[2D Grid DP]
    F -->|Two string prefixes| H[LCS / String DP]
    F -->|Item + capacity| I{Can item be reused?}
    I -->|No| J[0/1 Knapsack]
    I -->|Yes| K[Unbounded Knapsack]
    F -->|Interval boundaries| L[Interval DP]
    B -->|Day + action state| M[Stock State Machine DP]
    B -->|Small subset of elements| N[Bitmask DP]
    B -->|More dimensions| O[Higher-dimensional DP]
```

---

# 14. A Repeatable Method for Solving DP Problems

## Step 1 — Start from a brute-force decision process

Before creating an array, identify the choices.

Examples:

- House Robber: take current house or skip it.
- Knapsack: take item or skip it.
- LCS: match equal characters or skip one side.
- Burst Balloons: choose which balloon is last in the interval.
- Stock: buy, sell, or do nothing.

If you cannot explain the choices, the recurrence is probably not ready.

## Step 2 — Define the state in a sentence

Examples:

- `dp[i]`: best loot from the first `i` houses.
- `dp[i][j]`: LCS length of the first `i` and first `j` characters.
- `dp[i][w]`: best value using the first `i` items with capacity `w`.
- `dp[l][r]`: maximum coins from bursting balloons strictly between boundaries `l` and `r`.
- `dp[mask][u]`: minimum route cost for the visited set `mask`, ending at `u`.

## Step 3 — Derive the transition from the choices

Do not memorise a formula before understanding why each term appears.

For every choice, ask:

- What state does the choice lead to?
- Does the choice add cost, value, or one way?
- Is the state smaller?
- Does it preserve the problem's constraints?

## Step 4 — Write base cases from the state meaning

Examples:

- Empty prefix: often 0 or one empty construction, depending on whether you are optimising or counting.
- Zero capacity: value 0.
- Empty string against any prefix in LCS: length 0.
- Zero amount: zero coins, but one way to make amount zero in a counting problem.
- Empty interval: often 0.
- Empty subset: initial cost 0.

Do not assume that every DP base case is zero. For counting problems, `dp[0] = 1` is often essential.

## Step 5 — Determine the dependency order

Ask which states must already be computed.

Examples:

- 1D prefix DP: left to right.
- Grid DP: top to bottom, left to right.
- Knapsack: item by item, with direction based on reuse.
- LCS: increasing prefix lengths.
- LIS O(n²): increasing ending index.
- Interval DP: increasing interval length.
- Bitmask DP: masks with fewer selected bits before masks with more bits.

## Step 6 — Decide whether to memoize or tabulate

Top-down is often easier when:

- The recursive definition is natural.
- Only a fraction of the possible states is reached.
- The dependencies are awkward to express iteratively.

Bottom-up is often better when:

- The state space is dense.
- Recursion depth could be large.
- A clean dependency order exists.
- You want easier space optimisation.

## Step 7 — Optimise space last

First produce a correct full-table solution. Then inspect which previous states are actually needed.

When compressing:

- Keep the old diagonal in LCS if it is overwritten.
- Iterate 0/1 knapsack capacities downward.
- Iterate unbounded capacity upward.
- Preserve previous-day stock states before computing current-day states.

## Step 8 — Dry run a small example

Choose inputs that expose the recurrence:

- House Robber: include adjacent high values.
- Knapsack: include an item that fits only at larger capacity.
- Coin Change: include an amount that needs reuse.
- LCS: include both matching and mismatching final characters.
- LIS: include duplicates to test strict vs non-decreasing handling.
- Stock: include a falling price after a possible sell.
- Interval DP: use at least three elements so a split matters.
- Bitmask: use a small `n` and enumerate the masks.

## Step 9 — Derive complexity from states × work per state

Examples:

| Pattern | Number of states | Work per state | Typical time |
|---|---:|---:|---:|
| 1D with constant transition | O(n) | O(1) | O(n) |
| 1D with up to k choices | O(n) | O(k) | O(nk) |
| Grid / two-string DP | O(mn) | O(1) | O(mn) |
| 0/1 Knapsack | O(nW) | O(1) | O(nW) |
| LIS quadratic | O(n) | O(n) | O(n²) |
| LIS tails | O(n) | O(log n) | O(n log n) |
| Stock with k transactions | O(nk) | O(1) | O(nk) |
| Interval DP | O(n²) | O(n) splits | O(n³) |
| Assignment bitmask DP | O(2ⁿ) | O(n) | O(2ⁿn) |
| TSP bitmask DP | O(2ⁿn) | O(n) | O(2ⁿn²) |

For knapsack, `W` is a numeric capacity, so O(nW) is pseudo-polynomial.

---

# 15. Final Mental Models

1. **DP is reuse, not a table:** cache answers to repeated subproblems.
2. **State is the foundation:** it must contain every parameter that changes the future.
3. **Transition comes from choices:** take/skip, match/skip, split, buy/sell, or add an unused element.
4. **Base cases come from the state meaning:** counting problems often need `dp[0] = 1`, not 0.
5. **Bottom-up order follows dependencies:** a state can be computed only when all states it needs are ready.
6. **0/1 and unbounded knapsack differ by reuse:** downward vs upward capacity iteration in the compressed form.
7. **LCS is two-prefix reasoning:** compare the final characters and decide whether to match or skip.
8. **LIS has two useful forms:** O(n²) ending-index DP and O(n log n) tails with binary search.
9. **Stock problems are state machines:** holding, cash, transaction count, fee, and cooldown define the legal transitions.
10. **Interval DP chooses a split or final operation:** define the interval boundaries precisely.
11. **Bitmask DP stores a subset compactly:** add any other parameter that affects the future, such as current city.
12. **Optimise space only after correctness:** loop direction and update order preserve the recurrence's meaning.

> **The unifying move for DP:** define what one state means, list the choices that can produce it, and express each choice using smaller states. Once the recurrence is correct, memoization, tabulation, complexity analysis, and space optimisation follow systematically.
