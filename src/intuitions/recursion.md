# Recursion — Detailed Intuition Playbook

> **Learning goal:** Understand recursion as solving a problem by asking a smaller version of the same problem to solve itself. Learn how calls are created, how they return, and how to explore choices safely.
>
> **Study sequence:** Define the state → define the base case → make progress toward it → understand what each call returns → combine the result or undo the choice.

---

# How to use these notes

Every pattern follows the same learning path.

| Step | What to understand |
|---|---|
| 1. Problem understanding | What is the task, and what would a smaller version look like? |
| 2. State | What information does one recursive call need? |
| 3. Base case | When is the problem small enough to answer directly? |
| 4. Recursive step | How do we make the problem smaller? |
| 5. Call flow | What happens before the call, during the call, and after it returns? |
| 6. Walkthrough | What does the call stack look like? |
| 7. Invariant | What does each call promise to do? |
| 8. Implementation | Translate the state, base case, and recursive step into code. |
| 9. Complexity | How many calls are created, and how deep can the call stack become? |
| 10. Variations | Does the problem require branching, undoing choices, dividing, or caching? |

**Reading rule:** Before writing recursive code, complete this sentence:

> `solve(state)` means: ______________________________.

If the meaning of a recursive call is unclear, the implementation will usually become unclear too.

---

# Part I — Understand recursion

## 1. What is Recursion?

Recursion is a technique where a function calls itself to solve a smaller version of the same problem.

Think of standing in a corridor of mirrors. Each mirror reflects another mirror, until you reach the last one. The function calls continue until a stopping condition is reached; then the calls return one by one.

A recursive function needs three things:

| Part | Purpose | Question to ask |
|---|---|---|
| Base case | Stops the recursion | When can I answer directly? |
| Recursive call | Solves a smaller problem | What smaller input should I pass? |
| Processing | Uses the current state or returned result | What work happens before or after the call? |

A useful fourth check is **progress**:

> Does every recursive call move closer to a base case?

Without progress, the function may call itself forever.

### 1.1 A simple example: factorial

Factorial is:

\[
n! = n \times (n-1) \times (n-2) \times \cdots \times 1
\]

We can express it recursively:

\[
n! = n \times (n-1)!
\]

The smaller problem is simply the factorial of `n - 1`.

Base case:

\[
0! = 1
\]

Python:

```python
def factorial(n: int) -> int:
    if n < 0:
        raise ValueError("Factorial is not defined for negative integers")

    if n == 0:
        return 1

    return n * factorial(n - 1)
```

### 1.2 Understand the call stack

Calling `factorial(4)` creates nested function calls:

```text
factorial(4)
    = 4 * factorial(3)
              = 3 * factorial(2)
                        = 2 * factorial(1)
                                  = 1 * factorial(0)
```

At this point, the base case returns `1`.

Now the calls can complete in reverse order:

```text
factorial(0) returns 1
factorial(1) returns 1 * 1 = 1
factorial(2) returns 2 * 1 = 2
factorial(3) returns 3 * 2 = 6
factorial(4) returns 4 * 6 = 24
```

Final result:

\[
4! = 24
\]

### 1.3 The call stack visual

```text
Going deeper                    Returning

factorial(4)                    factorial(4) = 24
    ↓                               ↑
factorial(3)                    factorial(3) = 6
    ↓                               ↑
factorial(2)                    factorial(2) = 2
    ↓                               ↑
factorial(1)                    factorial(1) = 1
    ↓                               ↑
factorial(0)  ── base case ──>  returns 1
```

Each call waits for the call below it to return. The active calls are stored on the program's call stack.

### 1.4 What is stored in a recursive call?

Each active call has its own execution frame, including:

- Its function arguments.
- Its local variables.
- The place to continue after the recursive call returns.
- Any return value produced by that call.

For `factorial(4)`, the call `factorial(3)` does not overwrite the local `n` in `factorial(4)`. Each call has its own frame.

### 1.5 Before vs after the recursive call

The position of the processing changes the order in which work happens.

**Processing before the call:**

```python
def print_forward(i, n):
    if i > n:
        return

    print(i)             # work before recursion
    print_forward(i + 1, n)
```

Output:

```text
1 2 3 4
```

**Processing after the call:**

```python
def print_backward(i, n):
    if i > n:
        return

    print_backward(i + 1, n)
    print(i)             # work after recursion returns
```

Output:

```text
4 3 2 1
```

| Processing location | When it runs | Mental model |
|---|---|---|
| Before recursive call | While going deeper | Work on the current state first |
| After recursive call | While returning | Let the smaller problem finish, then process the current state |

This is often described as:

- **Top-down work:** process the current element before making the recursive call.
- **Bottom-up / unwind work:** process the current element after the recursive call returns.

### 1.6 The recursion checklist

Before coding, answer:

1. What does the function's state represent?
2. What is the base case?
3. How does each recursive call make progress?
4. Does the function return a value, modify shared state, or collect answers?
5. Is the work done before the recursive call, after it, or both?
6. Could the same state be computed more than once?
7. What is the maximum recursion depth?

### 1.7 Recursion complexity: two separate questions

Always analyse both:

- **Total work:** how many calls are made?
- **Maximum depth:** how many calls can be active at once?

For factorial:

| Measure | Complexity | Reason |
|---|---:|---|
| Number of calls | \(O(n)\) | One call for each value down to zero |
| Call-stack depth | \(O(n)\) | Calls wait for the next call to return |
| Total time | \(O(n)\) | Constant work per call |
| Extra space | \(O(n)\) | Recursive call stack |

The number of recursive calls and the depth of the recursion tree are not always the same. This distinction becomes important in branching recursion.

---

# Part II — Recursion and backtracking patterns

## 2. Pattern: Pick / No-Pick (Subsets)

### 2.1 Understand the problem

Given an array, generate every possible subset.

Example:

```text
nums = [1, 2, 3]
```

A subset is formed by deciding which elements to include. The order of elements is not changed.

Expected subsets:

```text
[]
[1]
[2]
[3]
[1, 2]
[1, 3]
[2, 3]
[1, 2, 3]
```

There are no more than eight subsets.

Why eight?

For every element, we have two choices:

- Pick it.
- Do not pick it.

For `n` elements:

\[
\boxed{2^n \text{ subsets}}
\]

### 2.2 Build the intuition

Process the array from left to right.

At each index, make a binary decision:

```text
                       []
                    /      \
               skip 1      pick 1
                 /            \
                ...            ...
```

After deciding about an element, move to the next index.

The recursive state needs:

- `i`: the next index to decide.
- `path`: the subset built so far.

The recursive function means:

> `dfs(i, path)` generates all subsets using the elements from index `i` onward, starting with the choices already stored in `path`.

### 2.3 Decision tree for `[1, 2, 3]`

At each level, one element is either skipped or selected.

```text
                         []
                      /      \
                   skip 1    pick 1
                   /             \
                 []              [1]
               /    \           /   \
           skip 2  pick 2   skip 2  pick 2
             /       \        /       \
           []        [2]     [1]      [1,2]
          /  \       / \     / \       / \
        []  [3]   [2] [2,3] [1] [1,3] [1,2] [1,2,3]
```

Each root-to-leaf path represents one unique set of decisions.

### 2.4 The two recursive calls

For each index:

1. **No-pick:** move to the next index without changing `path`.
2. **Pick:** add the current value, recurse, then remove the value before exploring another branch.

That final removal restores the path to its previous state.

```python
path.append(nums[i])
dfs(i + 1, path)
path.pop()
```

Why is `pop()` needed?

Because `path` is a mutable list shared by the recursive calls. We must undo the selected value after its branch has finished.

This is backtracking.

### 2.5 Python implementation

```python
def subsets(nums: list[int]) -> list[list[int]]:
    result = []
    path = []

    def dfs(i: int) -> None:
        if i == len(nums):
            result.append(path.copy())
            return

        # Choice 1: do not pick nums[i].
        dfs(i + 1)

        # Choice 2: pick nums[i].
        path.append(nums[i])
        dfs(i + 1)
        path.pop()  # undo the choice

    dfs(0)
    return result
```

### 2.6 Why use `path.copy()`?

This line is important:

```python
result.append(path.copy())
```

If we append `path` directly, every entry in `result` would refer to the same mutable list. Later `append()` and `pop()` operations would change the previously stored answers.

A copy saves the current state of the subset.

### 2.7 Walkthrough of the first few calls

For:

```text
nums = [1, 2]
```

| Call | Decision | Path |
|---|---|---|
| `dfs(0)` | Start | `[]` |
| `dfs(1)` | Skip 1 | `[]` |
| `dfs(2)` | Skip 2; save subset | `[]` |
| Return to `dfs(1)` | Pick 2 | `[2]` |
| `dfs(2)` | Save subset | `[2]` |
| Return to `dfs(0)` | Pick 1 | `[1]` |
| `dfs(1)` | Skip 2 | `[1]` |
| `dfs(2)` | Save subset | `[1]` |
| Return to `dfs(1)` | Pick 2 | `[1, 2]` |
| `dfs(2)` | Save subset | `[1, 2]` |

Result:

```text
[[], [2], [1], [1, 2]]
```

The order depends on whether the no-pick or pick branch is explored first. The set of subsets is the same.

### 2.8 Complexity

There are \(2^n\) subsets.

Copying a path can take up to \(O(n)\), so the total output-building time is:

\[
O(n2^n)
\]

The recursion depth is \(O(n)\).

The output itself occupies \(O(n2^n)\) space in the worst case. Auxiliary recursion/path space is \(O(n)\), excluding the output.

### 2.9 The invariant

> At the beginning of `dfs(i)`, `path` contains exactly the elements selected from indices before `i`.

The function explores every valid decision for the remaining suffix.

### 2.10 Subset Sum and Count Subsets

The same decision tree works for related tasks.

**Generate subsets with a target sum:**

```python
def subsets_with_sum(nums: list[int], target: int) -> list[list[int]]:
    result = []
    path = []

    def dfs(i: int, current_sum: int) -> None:
        if i == len(nums):
            if current_sum == target:
                result.append(path.copy())
            return

        # No-pick.
        dfs(i + 1, current_sum)

        # Pick.
        path.append(nums[i])
        dfs(i + 1, current_sum + nums[i])
        path.pop()

    dfs(0, 0)
    return result
```

Do not prune with `current_sum > target` unless the constraints guarantee that all remaining values are non-negative. Negative values can bring the sum back down.

**Count subsets with a target sum:**

Instead of storing each subset, return the number of valid subsets:

```python
def count_subsets_with_sum(nums: list[int], target: int) -> int:
    def dfs(i: int, remaining: int) -> int:
        if i == len(nums):
            return 1 if remaining == 0 else 0

        no_pick = dfs(i + 1, remaining)

        pick = dfs(i + 1, remaining - nums[i])

        return no_pick + pick

    return dfs(0, target)
```

This version demonstrates a different recursion style: each call returns a count, and the parent adds the answers from its two branches.

### 2.11 What if the input has duplicates?

If equal values appear in the input, the basic pick/no-pick method treats equal elements at different indices as distinct choices.

For example:

```text
nums = [1, 2, 2]
```

It can generate duplicate subset values.

To generate unique subsets, sort first and use a loop-based combination approach that skips equal values at the same recursion depth. That version is covered under Backtracking / Combinations.

### 2.12 When to use

- Generate all subsets.
- Subset sum.
- Count subsets satisfying a condition.
- Generate subsequences when each element is either taken or skipped.

**Remember:** At every index, decide pick or no-pick. If you mutate a shared path, undo the pick after the recursive call returns.

---

## 3. Pattern: Backtracking

### 3.1 Understand the problem

Backtracking is used when we need to explore possible choices while respecting constraints.

Examples:

- N-Queens.
- Sudoku.
- Rat in a Maze.
- Word Search.
- Palindrome Partitioning.
- Generate valid configurations.

The task is not merely to generate every combination. We must avoid or abandon choices that cannot lead to a valid solution.

### 3.2 Maze analogy

Imagine solving a maze:

1. Choose a path.
2. Move forward.
3. If the path reaches a dead end, return to the last junction.
4. Undo the last move.
5. Try another direction.

That is backtracking.

### 3.3 The three operations

Every backtracking choice follows this structure:

```text
Choose
  ↓
Explore recursively
  ↓
Undo the choice
```

In code:

```python
make_choice()

dfs(next_state)

undo_choice()
```

The undo step restores the state so that the next option can be explored independently.

### 3.4 Why do we need pruning?

Suppose a partial configuration already violates a rule.

There is no reason to explore all the possible completions of that invalid configuration.

Example:

- In N-Queens, if two queens attack each other, adding more queens cannot repair that conflict.
- In Sudoku, if a digit violates the row/column/box constraint, that branch is invalid.
- In a maze, if a path hits a wall, do not continue through it.

**Pruning** means stopping a branch as soon as we know it cannot lead to a valid answer.

### 3.5 General backtracking template

```python
def backtrack(state):
    if is_complete(state):
        record_answer(state)
        return

    for choice in available_choices(state):
        if not is_valid(choice, state):
            continue

        apply(choice, state)
        backtrack(updated_state)
        undo(choice, state)
```

Each problem changes:

- The state.
- The available choices.
- The validity test.
- The completion condition.
- The way an answer is recorded.

The choose → recurse → undo structure stays the same.

### 3.6 Example: N-Queens

Place `n` queens on an `n × n` chessboard so that no two queens attack each other.

A queen attacks along:

- Its row.
- Its column.
- Both diagonals.

A useful strategy is to place exactly one queen per row.

Why one per row?

If we process rows from top to bottom, each recursive level fixes one row. The loop explores the possible columns for that row.

This reduces the choices and makes the state simpler.

### 3.7 The Golden Rule applied

For N-Queens:

- **Recursion fixes WHERE:** the current row.
- **Loop explores WHAT:** which column to use in that row.

For a row `r`, try every column `c`:

```python
for c in range(n):
    ...
```

If the position is safe:

1. Place the queen.
2. Recurse to row `r + 1`.
3. Remove the queen.

### 3.8 How to check whether a queen is safe

If we place one queen per row, we only need to check:

- Same column.
- Same main diagonal.
- Same anti-diagonal.

For a cell `(r, c)`:

| Conflict | Identifier |
|---|---|
| Same column | `c` |
| Main diagonal | `r - c` |
| Anti-diagonal | `r + c` |

Why do these diagonal identifiers work?

Along a top-left to bottom-right diagonal, `r - c` stays constant.

Along a top-right to bottom-left diagonal, `r + c` stays constant.

We can maintain three sets:

```python
cols = set()
diag1 = set()  # r - c
diag2 = set()  # r + c
```

Then checking whether a position is safe is an average \(O(1)\) membership check.

### 3.9 Valid N-Queens walkthrough for n = 4

One valid arrangement uses columns:

```text
row 0 → col 1
row 1 → col 3
row 2 → col 0
row 3 → col 2
```

Board:

```text
. Q . .
. . . Q
Q . . .
. . Q .
```

No two queens share a column or diagonal.

The supplied source visual used a different placement that contained a diagonal conflict; the arrangement above is a valid 4-Queens solution.

### 3.10 Python implementation — N-Queens

```python
def solve_n_queens(n: int) -> list[list[str]]:
    result = []
    board = [["."] * n for _ in range(n)]

    cols = set()
    diag1 = set()  # row - col
    diag2 = set()  # row + col

    def backtrack(row: int) -> None:
        if row == n:
            result.append(["".join(line) for line in board])
            return

        for col in range(n):
            d1 = row - col
            d2 = row + col

            if col in cols or d1 in diag1 or d2 in diag2:
                continue

            # Choose.
            board[row][col] = "Q"
            cols.add(col)
            diag1.add(d1)
            diag2.add(d2)

            # Explore.
            backtrack(row + 1)

            # Undo.
            board[row][col] = "."
            cols.remove(col)
            diag1.remove(d1)
            diag2.remove(d2)

    backtrack(0)
    return result
```

### 3.11 Why undo all four changes?

The choice changed four pieces of state:

- Board cell.
- Used column.
- Main diagonal.
- Anti-diagonal.

All four must be restored after the recursive call. Otherwise, the next column candidate would inherit restrictions from a queen that is no longer on the board.

### 3.12 Complexity

For N-Queens, a simple upper-bound way to think about the search is that each row can try up to `n` columns, with constraints pruning many branches. The search is exponential in the worst case; the exact number of valid and explored placements depends on `n` and the pruning.

- **Auxiliary state:** \(O(n)\) for the column and diagonal sets, excluding the board and output.
- **Recursion depth:** \(O(n)\).
- **Output space:** depends on the number of solutions.

For general backtracking problems, do not state one universal time complexity. Count the branching factor and maximum depth for the particular problem.

### 3.13 When to use

- Find all valid arrangements.
- Explore paths subject to constraints.
- Sudoku, N-Queens, maze/path problems.
- Generate valid partitions or combinations.
- Problems where a partial choice can be rejected early.

**Remember:** Choose → validate/prune → recurse → undo. The undo operation is what lets sibling branches start from the same parent state.

---

## 4. Pattern: The Golden Rule of DFS

### 4.1 The core idea

For many backtracking problems:

> **Recursion fixes WHERE you are. A loop explores WHAT you can do there.**

This is a way to design the recursion state and the candidate loop.

A recursive call usually represents one position, stage, or decision level. A loop enumerates the options available at that level.

### 4.2 Example: N-Queens

| Part | Meaning |
|---|---|
| Recursive state | Current row |
| Loop | Try each column |
| Choice | Place a queen |
| Constraint | No column or diagonal conflict |
| Recursive call | Move to next row |
| Undo | Remove the queen and clear its constraints |

### 4.3 Example: Sudoku

| Part | Meaning |
|---|---|
| Recursive state | Next empty cell |
| Loop | Try digits 1 through 9 |
| Choice | Place a digit |
| Constraint | Digit must not conflict in row, column, or box |
| Recursive call | Solve the next empty cell |
| Undo | Remove the digit if the branch fails |

### 4.4 Example: Permutations

| Part | Meaning |
|---|---|
| Recursive state | Current output slot |
| Loop | Try every unused number |
| Choice | Place a number in the slot |
| Constraint | Number has not been used |
| Recursive call | Fill the next slot |
| Undo | Mark the number unused |

### 4.5 Example: String partitioning

For palindrome partitioning:

| Part | Meaning |
|---|---|
| Recursive state | Starting index of the remaining string |
| Loop | Try every possible ending index |
| Choice | Select a substring |
| Constraint | Selected substring must be a palindrome |
| Recursive call | Continue after the selected substring |
| Undo | Remove the substring from the current partition |

### 4.6 How to find the recursion state

Ask:

1. What decision has already been made?
2. What is the next position or stage?
3. What information is needed to decide the options?
4. What information must be restored after exploring one option?

A good state should contain enough information to solve the remaining problem, but not unnecessary data.

### 4.7 The Golden Rule table

| Problem | Recursion fixes | Loop explores |
|---|---|---|
| Subsets | Array index | Pick / no-pick |
| Combinations | Next allowed index | Candidate values |
| Permutations | Output slot | Unused values |
| N-Queens | Row | Column |
| Sudoku | Next empty cell | Digits |
| Word Search | Current cell and word index | Neighbouring cells |
| Palindrome Partitioning | Start index | Possible substring endpoints |

This split is useful because it prevents mixing the progress of the algorithm with the options available at the current point.

**Remember:** First define the recursive level. Then write the loop for the options at that level.

---

## 5. Pattern: Permutations

### 5.1 Understand the problem

A permutation is an arrangement where order matters.

For:

```text
nums = [1, 2, 3]
```

The permutations are:

```text
[1, 2, 3]
[1, 3, 2]
[2, 1, 3]
[2, 3, 1]
[3, 1, 2]
[3, 2, 1]
```

There are:

\[
n!
\]

permutations of `n` distinct elements.

Why factorial?

- First slot: `n` choices.
- Second slot: `n - 1` choices.
- Third slot: `n - 2` choices.
- Continue until one choice remains.

\[
n\times(n-1)\times\cdots\times1=n!
\]

### 5.2 Build the slot-based intuition

Imagine filling a row of empty slots:

```text
[ _ , _ , _ ]
```

For the first slot, every number is available.

After choosing one number, it cannot be used again. The second slot has one fewer option, and so on.

The recursive state is:

- `path`: the partial permutation.
- `used`: which input indices are already selected.

The recursive function means:

> `dfs(path)` fills the remaining slots using elements that have not yet been used.

### 5.3 Walkthrough

For `[1, 2, 3]`:

```text
Choose 1
    Choose 2
        Choose 3 → [1,2,3]
    Undo 2
    Choose 3
        Choose 2 → [1,3,2]
Undo 1

Choose 2
    Choose 1
        Choose 3 → [2,1,3]
    ...
```

After a recursive call returns, undo the last selected value and try the next available value.

### 5.4 Python implementation — used array

```python
def permute(nums: list[int]) -> list[list[int]]:
    result = []
    path = []
    used = [False] * len(nums)

    def backtrack() -> None:
        if len(path) == len(nums):
            result.append(path.copy())
            return

        for i in range(len(nums)):
            if used[i]:
                continue

            # Choose.
            used[i] = True
            path.append(nums[i])

            # Explore.
            backtrack()

            # Undo.
            path.pop()
            used[i] = False

    backtrack()
    return result
```

### 5.5 Why track `used` by index?

Suppose the input contains:

```text
[1, 1, 2]
```

There are two different input positions containing `1`.

For the basic distinct-element permutation problem, a boolean `used` array is sufficient. But with duplicate values, it may generate the same value arrangement more than once.

For unique permutations with duplicate input values:

1. Sort the array.
2. Skip a duplicate if the previous equal element has not been used in the current branch.

Condition:

```python
if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
    continue
```

The `not used[i - 1]` condition ensures equal values are chosen in a consistent order at the same recursion depth.

### 5.6 Python implementation — unique permutations

```python
def permute_unique(nums: list[int]) -> list[list[int]]:
    nums.sort()

    result = []
    path = []
    used = [False] * len(nums)

    def backtrack() -> None:
        if len(path) == len(nums):
            result.append(path.copy())
            return

        for i in range(len(nums)):
            if used[i]:
                continue

            # Skip an equal value at the same decision depth.
            if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
                continue

            used[i] = True
            path.append(nums[i])

            backtrack()

            path.pop()
            used[i] = False

    backtrack()
    return result
```

### 5.7 Alternative: swap-based permutations

Instead of maintaining a `used` array, we can fix positions by swapping.

At index `idx`:

- Try every position `j` from `idx` to the end.
- Swap `nums[idx]` with `nums[j]`.
- Recurse to `idx + 1`.
- Swap back to restore the original state.

```python
def permute_swap(nums: list[int]) -> list[list[int]]:
    result = []

    def backtrack(idx: int) -> None:
        if idx == len(nums):
            result.append(nums.copy())
            return

        for j in range(idx, len(nums)):
            nums[idx], nums[j] = nums[j], nums[idx]

            backtrack(idx + 1)

            # Restore for the next candidate.
            nums[idx], nums[j] = nums[j], nums[idx]

    backtrack(0)
    return result
```

This method modifies the input temporarily, so the swap-back is essential.

### 5.8 Used-array vs swap-based approach

| Approach | State tracked | Main operation | Useful when |
|---|---|---|---|
| Used array | Which indices are selected | Append / pop | Keeping an explicit output path |
| Swap-based | Which prefix is already fixed | Swap / swap back | Generating arrangements in place |

### 5.9 Complexity

For `n` distinct values:

- Number of permutations: \(n!\).
- Each output permutation contains `n` elements.
- Total output-building time: \(O(n\cdot n!)\).
- Recursion depth: \(O(n)\).
- Auxiliary state: \(O(n)\), excluding output.
- Output storage: \(O(n\cdot n!)\).

### 5.10 The invariant

> At recursion depth `d`, the first `d` positions of the permutation are fixed, and the remaining available elements have not yet been used.

**Remember:** Subsets decide whether each element is included. Permutations decide which unused element occupies the next slot.

---

## 6. Pattern: Combinations — a useful variation of Pick / No-Pick

### 6.1 Understand the difference between subsets, combinations, and permutations

These concepts are related, but order matters differently.

| Concept | Is order important? | Example using 1 and 2 |
|---|---|---|
| Subset | No | `{1, 2}` |
| Combination | No | choose 2 values from a set; `{1, 2}` is one choice |
| Permutation | Yes | `[1, 2]` and `[2, 1]` are different |

Combinations often use a `start` index so the next choice comes from the remaining suffix.

### 6.2 Why use a start index?

Suppose we want combinations of size 2 from:

```text
[1, 2, 3, 4]
```

If we choose `1`, the next choice should come from `[2, 3, 4]`.

We should not choose `1` again, and we should not later generate `[2, 1]`, because it represents the same combination as `[1, 2]`.

The recursive state is:

- `start`: first index allowed for the next choice.
- `path`: combination built so far.

After choosing index `i`, recurse with `i + 1`.

### 6.3 Python implementation — combinations of size K

```python
def combine(n: int, k: int) -> list[list[int]]:
    result = []
    path = []

    def backtrack(start: int) -> None:
        if len(path) == k:
            result.append(path.copy())
            return

        for value in range(start, n + 1):
            path.append(value)
            backtrack(value + 1)
            path.pop()

    backtrack(1)
    return result
```

### 6.4 Why does this avoid duplicates?

Once we choose `value`, the next recursive call starts at `value + 1`.

That enforces increasing choice order, so each combination is generated exactly once.

### 6.5 Combination Sum intuition

In Combination Sum, values can often be reused. Therefore, after choosing candidate `x`, recurse with the same index `i`, not `i + 1`.

In Combination Sum II, each input position can be used once, and duplicate values must be skipped at the same recursion depth.

The choice of next index is determined by the problem's reuse rule.

| Problem rule | Next recursive index |
|---|---|
| Each element can be used once | `i + 1` |
| Current element can be reused | `i` |
| Need strictly increasing combinations | Start from `i + 1` |
| Permutation | Consider all unused indices |

### 6.6 When to use

- Choose K elements from N.
- Combination Sum.
- Letter Combinations of a Phone Number.
- Generate combinations without order duplicates.
- Problems where every recursive choice must come after the previous choice.

**Remember:** A `start` index controls which options are still allowed. It prevents reusing earlier positions and generating the same combination in a different order.

---

## 7. Pattern: Divide and Conquer

### 7.1 Understand the idea

Divide and Conquer solves a problem in three stages:

1. **Divide:** split the problem into smaller subproblems.
2. **Conquer:** solve each smaller subproblem recursively.
3. **Combine:** combine the smaller answers into the final answer.

The key is that the subproblems are usually independent.

### 7.2 Analogy: sorting a deck of cards

Instead of sorting a huge deck in one step:

- Split it into smaller piles.
- Sort each pile.
- Merge the sorted piles.

Merge Sort is the classic example.

### 7.3 Merge Sort walkthrough

Input:

```text
[5, 2, 4, 1, 3]
```

**Divide:**

```text
              [5, 2, 4, 1, 3]
                 /       \
             [5, 2]     [4, 1, 3]
              /  \        /    \
            [5]  [2]    [4]   [1, 3]
                               / \
                             [1] [3]
```

**Conquer:**

Single-element arrays are already sorted.

**Combine:**

```text
[5] + [2]       → [2, 5]
[1] + [3]       → [1, 3]
[4] + [1, 3]    → [1, 3, 4]
[2, 5] + [1,3,4] → [1, 2, 3, 4, 5]
```

### 7.4 Python implementation — Merge Sort

```python
def merge_sort(nums: list[int]) -> list[int]:
    if len(nums) <= 1:
        return nums

    mid = len(nums) // 2

    left = merge_sort(nums[:mid])
    right = merge_sort(nums[mid:])

    return merge(left, right)


def merge(left: list[int], right: list[int]) -> list[int]:
    result = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    result.extend(left[i:])
    result.extend(right[j:])

    return result
```

### 7.5 Why is Merge Sort \(O(n\log n)\)?

At each recursive level:

- The array is split into halves.
- Across all subproblems at that level, merging processes a total of `n` elements.

The number of levels is \(O(\log n)\).

So:

\[
T(n)=2T(n/2)+O(n)
\]

This recurrence solves to:

\[
\boxed{T(n)=O(n\log n)}
\]

The version above creates slices and new result arrays, so its auxiliary space is \(O(n)\), ignoring the recursive call stack which is \(O(\log n)\).

### 7.6 Binary Search is also Divide and Conquer

Binary Search uses the same broad idea, but it does **not** solve both halves.

It:

1. Checks the middle.
2. Discards one half.
3. Recursively or iteratively searches only the remaining half.

For a sorted array:

\[
T(n)=T(n/2)+O(1)
\]

Therefore:

\[
T(n)=O(\log n)
\]

### 7.7 Merge Sort vs Binary Search

| Property | Merge Sort | Binary Search |
|---|---|---|
| Divide | Split into two halves | Inspect midpoint |
| Recursive subproblems | Solve both halves | Solve one half |
| Combine | Merge results | No expensive combine step |
| Typical time | \(O(n\log n)\) | \(O(\log n)\) |
| Input requirement | No sorting requirement | Search space must have monotonic order |

### 7.8 Count Inversions while merging

A useful extension is counting pairs where:

\[
i<j \quad\text{and}\quad nums[i]>nums[j]
\]

If the left and right halves are already sorted and the current right value is smaller than the current left value, it is smaller than all remaining values in the left half.

So one comparison can count multiple inversions:

\[
inversionsAdded=mid-i+1
\]

This turns the quadratic pair-counting approach into an \(O(n\log n)\) merge-sort solution. The detailed implementation belongs with the Array / Merge Sort pattern.

### 7.9 Fast exponentiation — divide the problem by half

The original notes place `Pow(x, n)` under Divide and Conquer.

We want:

\[
x^n
\]

Instead of multiplying `x` by itself `n` times, use:

\[
x^n=
\begin{cases}
1 & n=0\\
(x^{n/2})^2 & n \text{ is even}\\
x(x^{n//2})^2 & n \text{ is odd}
\end{cases}
\]

The exponent is halved at each recursive call.

### 7.10 Python implementation — recursive fast power

```python
def my_pow(x: float, n: int) -> float:
    if n == 0:
        return 1.0

    if n < 0:
        return 1.0 / my_pow(x, -n)

    half = my_pow(x, n // 2)

    if n % 2 == 0:
        return half * half

    return x * half * half
```

For example:

\[
2^{10}=(2^5)^2
\]

\[
2^5=2\times(2^2)^2
\]

The exponent shrinks by half each time.

- **Time:** \(O(\log n)\)
- **Recursive stack:** \(O(\log n)\)

### 7.11 The invariant

> Each recursive call solves a smaller subproblem whose result can be combined to construct the answer to the original problem.

**Remember:** Divide and Conquer is most useful when a problem can be split into smaller subproblems and the results can be combined efficiently.

---

## 8. Pattern: Memoization — Recursion + Cache

### 8.1 Understand the problem

Memoization is useful when recursion solves the same subproblem multiple times.

Example: Fibonacci.

\[
fib(n)=fib(n-1)+fib(n-2)
\]

Base cases:

\[
fib(0)=0,\qquad fib(1)=1
\]

A direct recursive implementation:

```python
def fib(n):
    if n <= 1:
        return n

    return fib(n - 1) + fib(n - 2)
```

### 8.2 Why does plain recursion become slow?

Consider `fib(5)`:

```text
                    fib(5)
                 /         \
            fib(4)         fib(3)
           /    \          /   \
       fib(3)  fib(2)   fib(2) fib(1)
        /  \
    fib(2) fib(1)
```

Notice:

- `fib(3)` is computed more than once.
- `fib(2)` is computed multiple times.
- Each repeated call expands into more repeated work.

The problem is not the depth alone. It is overlapping subproblems.

### 8.3 Build the memoization intuition

Ask:

> Have I already solved this exact subproblem?

If yes, return the saved answer.

If no:

1. Solve it recursively.
2. Store the result.
3. Return the result.

The cache key must contain all information that determines the answer.

For Fibonacci, the entire subproblem is determined by `n`, so the key is just `n`.

### 8.4 Python implementation — memoization

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n: int) -> int:
    if n <= 1:
        return n

    return fib(n - 1) + fib(n - 2)
```

The first time `fib(4)` is called, it is computed and cached. Later calls to `fib(4)` return the stored result instead of expanding the recursion tree again.

### 8.5 Complexity comparison

| Approach | Time | Extra space |
|---|---:|---:|
| Plain recursive Fibonacci | \(O(2^n)\) upper bound | \(O(n)\) call stack |
| Memoized Fibonacci | \(O(n)\) | \(O(n)\) cache + stack |
| Iterative Fibonacci | \(O(n)\) | \(O(1)\) auxiliary variables |

Memoization changes the amount of repeated work. It does not necessarily reduce the maximum recursion depth.

### 8.6 Top-down Dynamic Programming

Memoization is also called **top-down DP**:

- Start with the original problem.
- Recursively ask for smaller states.
- Cache each state after it is solved.

A common progression is:

```text
Recursive solution
       ↓
Notice repeated states
       ↓
Add a cache
       ↓
Top-down Dynamic Programming
```

The bottom-up DP version fills the states iteratively, often avoiding recursion.

### 8.7 How to identify a memoization state

Suppose a recursive function is:

```python
solve(index, remaining)
```

Ask:

- Does the answer depend on `index`?
- Does it depend on `remaining`?
- Are there any other changing variables that affect future choices?

If the result is fully determined by `(index, remaining)`, the cache key should contain those values.

Example:

```python
from functools import lru_cache

def can_make_sum(nums: list[int], target: int) -> bool:

    @lru_cache(maxsize=None)
    def dfs(i: int, remaining: int) -> bool:
        if remaining == 0:
            return True

        if i == len(nums):
            return False

        # Skip current number.
        if dfs(i + 1, remaining):
            return True

        # Pick current number.
        return dfs(i + 1, remaining - nums[i])

    return dfs(0, target)
```

This example assumes each input position may be used at most once. If values can be negative, do not use an unproven pruning rule such as `remaining < 0`.

### 8.8 Memoization vs Backtracking

These ideas are related but solve different problems.

| Backtracking | Memoization |
|---|---|
| Explores choices | Stores solved states |
| Often collects all valid answers | Often computes one answer/count/feasibility |
| Uses choose → recurse → undo | Uses lookup → compute → cache |
| Prunes invalid partial paths | Avoids recomputing identical states |
| Different paths may represent different solutions | Identical states can reuse the same result |

A problem can use both: backtracking can explore choices, while memoization caches results for repeated states.

### 8.9 When to use

- Recursive calls repeat identical arguments.
- Fibonacci-like recurrence.
- Grid paths with repeated `(row, col)` states.
- Subset/partition problems with repeated `(index, remaining)` states.
- Word Break and other problems with overlapping suffix subproblems.

### 8.10 The invariant

> Once a state has been computed, its cached result is the correct answer for every later call with the same state.

**Remember:** If recursion recomputes the same state, identify the changing parameters and cache by those parameters.

---

# Part III — Choosing the right recursion pattern

## 9. Pick / No-Pick vs Backtracking vs Permutations

These patterns all explore choices, but the state and choice rules differ.

| Pattern | Main question | State | Choice structure |
|---|---|---|---|
| Pick / No-Pick | Include this element or skip it? | Next array index + path | Exactly two branches |
| Combinations | Which next value should be selected? | Start index + path | Loop over allowed suffix |
| Permutations | Which unused element fills the next slot? | Slot/path + used | Loop over all unused elements |
| Backtracking | Which valid option should I try here? | Problem-specific state | Loop + constraint check + undo |
| Memoization | Have I solved this state before? | Changing parameters | Cache result |
| Divide and Conquer | Can I split into independent smaller problems? | Problem range/input | Split, solve, combine |

### 9.1 Subsets vs Permutations

For three distinct elements:

- Subsets: \(2^3=8\)
- Permutations: \(3!=6\)

Subsets care about inclusion, not order.

Permutations care about order, so `[1, 2, 3]` and `[3, 2, 1]` are different results.

### 9.2 Backtracking vs Memoization

Backtracking explores a search tree of choices.

Memoization is useful when different paths reach the same state and the answer from that state can be reused.

Not every backtracking problem benefits from memoization. If every path represents a distinct output that must be generated, caching may not remove the need to explore those paths.

---

## 10. Decision flowchart

```mermaid
flowchart TD
    A([Recursion Problem]) --> B{What is the task?}

    B -->|Include or skip each item| C[Pick / No-Pick]
    B -->|Generate every ordering| D[Permutations]
    B -->|Choose values in increasing index order| E[Combinations]
    B -->|Find valid configurations under constraints| F[Backtracking]
    B -->|Split into smaller independent problems| G[Divide and Conquer]
    B -->|Same states are recomputed| H[Memoization / Top-down DP]

    F --> I{What does one level fix?}
    I -->|Array index| J[Subsets / Combinations]
    I -->|Output slot| K[Permutations]
    I -->|Board row or cell| L[N-Queens / Sudoku]
    I -->|String start index| M[Partitioning]

    G --> N{How many subproblems?}
    N -->|Both halves| O[Merge Sort]
    N -->|One remaining half| P[Binary Search]
    N -->|Exponent halves| Q[Fast Power]
```

---

## 11. Common recursion mistakes

| Mistake | Why it fails | Better habit |
|---|---|---|
| Missing base case | Recursion never stops | Define the smallest valid state first |
| Recursive call does not make progress | Same state repeats forever | Ensure an index, remaining value, or problem size changes |
| Wrong base-case return | Incorrect result propagates upward | Define what the function promises to return |
| Forgetting `path.pop()` | Choices leak into sibling branches | Undo every mutation after recursion |
| Forgetting to restore `used` | Elements remain unavailable in later branches | Reverse every state change |
| Appending `path` instead of `path.copy()` | All saved answers may refer to the same list | Copy mutable output state |
| Confusing subsets with permutations | Wrong branching rules / duplicate results | Decide whether order matters |
| Not skipping duplicate choices | Produces repeated combinations/permutations | Sort and skip equal siblings when required |
| Memoizing with an incomplete key | Different states incorrectly share one result | Include every parameter that affects the answer |
| Assuming every recursive algorithm is exponential | Ignores call structure and memoization | Count states, branches, and depth separately |
| Ignoring recursion depth | May exceed the language's recursion limit | Analyse depth; use iteration or an explicit stack if needed |
| Mutating shared state without undo | Later branches start from corrupted state | Choose → recurse → undo |

---

## 12. Complexity: how to analyse recursion

There is no single complexity for recursion. Count the structure of the calls.

### 12.1 Linear recursion

Example: factorial.

```text
solve(n)
  → solve(n-1)
      → solve(n-2)
          → ...
```

- Number of calls: \(O(n)\)
- Maximum depth: \(O(n)\)
- Time if each call does \(O(1)\) work: \(O(n)\)
- Stack space: \(O(n)\)

### 12.2 Binary branching

Example: pick/no-pick subsets.

```text
             call
           /      \
        call      call
       /   \      /   \
```

At each of `n` levels, there are two branches.

Number of leaves:

\[
2^n
\]

Total nodes in a full binary recursion tree are also \(O(2^n)\).

If every leaf copies a path of up to `n` elements, output construction can cost \(O(n2^n)\).

### 12.3 Permutations

The branch count shrinks at each level:

```text
Level 0: n choices
Level 1: n - 1 choices
Level 2: n - 2 choices
...
```

Number of leaves:

\[
n!
\]

If each permutation is copied, total output size is \(O(n\cdot n!)\).

### 12.4 Divide and Conquer

For Merge Sort:

\[
T(n)=2T(n/2)+O(n)
\]

There are \(O(\log n)\) levels, and each level does \(O(n)\) merge work:

\[
T(n)=O(n\log n)
\]

For Binary Search:

\[
T(n)=T(n/2)+O(1)
\]

Only one half is explored:

\[
T(n)=O(\log n)
\]

### 12.5 Memoized recursion

If there are `S` distinct states and each state checks a bounded number of transitions:

\[
Time=O(S\times transitionsPerState)
\]

The important measurement is the number of distinct states, not the number of paths in the un-memoized recursion tree.

---

## 13. Cross-topic connections

| Problem | Primary home | Recursion connection |
|---|---|---|
| Generate Parentheses | Backtracking | Each step chooses `(` or `)` while preserving validity |
| Palindrome Partitioning | Backtracking | Recursion chooses the next substring boundary |
| Word Search | Backtracking | DFS explores neighbours and restores visited state |
| N-Queens | Backtracking | One row per recursive level; loop tries columns |
| Sudoku Solver | Backtracking | Next empty cell is fixed; loop tries digits |
| Word Break | Dynamic Programming | Recursion over suffixes has overlapping subproblems; memoize |
| Merge Sort | Divide and Conquer | Split, recursively sort, merge |
| Count Inversions | Merge Sort / Divide and Conquer | Count cross-half pairs during merge |
| Binary Search | Binary Search / Divide and Conquer | Keep only one half |
| Pow(x, n) | Divide and Conquer | Halve the exponent at each call |
| Reverse Linked List | Linked List | Recursive call reverses the suffix, then reconnects the current node |

**Important distinction:** Generate Parentheses may use a stack to validate a sequence, but its primary generation technique is Backtracking because it explores choices under constraints.

---

## 14. Suggested practice order

Build intuition in this order. Each step adds one new responsibility to the recursive state.

| Order | Concept / Pattern | Suggested starting problem |
|---:|---|---|
| 1 | Base case and call stack | Factorial |
| 2 | Work before vs after call | Print 1 to N / N to 1 |
| 3 | Pick / No-Pick | Subsets |
| 4 | Pick / No-Pick with condition | Subset Sum |
| 5 | Count-returning recursion | Count Subsets with Sum K |
| 6 | Backtracking | Rat in a Maze |
| 7 | Golden Rule | N-Queens |
| 8 | Permutations | Permutations |
| 9 | Unique choices | Subsets II / Permutations II |
| 10 | Combinations | Combinations / Combination Sum |
| 11 | Divide and Conquer | Merge Sort |
| 12 | Divide and Conquer | Pow(x, n) |
| 13 | Memoization | Fibonacci |
| 14 | Memoized state design | Word Break |

---

## 15. Final problem-solving checklist

Before writing recursive code, write down:

1. **Function meaning:** What does `solve(state)` promise to return or accomplish?
2. **State:** Which parameters uniquely describe the remaining problem?
3. **Base case:** When is the answer immediate?
4. **Progress:** What becomes smaller or more complete after a recursive call?
5. **Choices:** Is there one recursive continuation, two branches, or a loop of choices?
6. **Processing order:** Does work happen before the call, after the call, or both?
7. **Shared state:** Am I mutating a path, board, set, or array?
8. **Undo:** Have I restored every mutation before trying the next choice?
9. **Repeated states:** Would memoization avoid solving the same state again?
10. **Complexity:** How many calls, how many branches, and how deep can the stack become?

> **The objective is not to memorise recursive code.** It is to define a clear state, stop at the right base case, make guaranteed progress, and understand what happens when each call returns. For exploration problems, add one more discipline: every choice must be undone before the next branch begins.
