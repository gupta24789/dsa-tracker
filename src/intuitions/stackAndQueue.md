# Stack & Queue — Detailed Intuition Playbook

> **Learning goal:** Understand why a stack, queue, or deque solves a problem before memorising a template.
>
> **Study sequence:** Understand the problem → build a brute-force idea → find the repeated work → derive the data-structure insight → dry run → implement → analyse.

---

# How to use these notes

Every pattern follows the same learning path:

| Step | Question to answer |
|---|---|
| 1. Understand | What exactly must the problem return? |
| 2. Recognise | What clue suggests a stack, queue, or deque? |
| 3. Brute force | How would we solve it without the pattern? |
| 4. Find the bottleneck | What work are we repeating? |
| 5. Build intuition | What information should we remember or discard? |
| 6. Walk through | Can we trace the data structure after every operation? |
| 7. State the invariant | What must always be true? |
| 8. Implement | Can we translate each reasoning step into code? |
| 9. Analyse | Why is the complexity what it is? |
| 10. Extend | Which related problems use the same idea? |

**Reading rule:** Do not skip directly to the code. Try to predict the next stack/queue state during each walkthrough.

---

# Part I — Stack intuition

## 1. Stack fundamentals: why LIFO matters

A stack follows **Last In, First Out (LIFO)**.

Think of a stack of plates:

- A new plate is placed on the top.
- You remove the top plate first.
- You cannot directly remove a plate from the middle without moving the plates above it.

| Operation | Meaning | Typical complexity |
|---|---|---:|
| `push(x)` | Add `x` to the top | \(O(1)\) |
| `pop()` | Remove the top element | \(O(1)\) |
| `peek()` / `top()` | Read the top without removing it | \(O(1)\) |
| `isEmpty()` | Check whether the stack is empty | \(O(1)\) |

### The key intuition

A stack is useful when the **most recently encountered unresolved item must be handled first**.

Examples:

- The most recently opened bracket must close first.
- The most recent candidate may be invalidated by a new value.
- The most recent operator or operand is the next one needed during expression evaluation.
- A sequence of decisions may need to be undone from the most recent decision backwards.

### Recognising LIFO

Look for phrases such as:

- matching, balanced, nested, innermost
- previous or next greater/smaller
- undo the latest decision
- evaluate an expression in postfix form

These are clues, not automatic rules. Confirm that the order of processing really is last-in, first-out.

---

## 2. Pattern: Balanced parentheses and nested structures

### 2.1 Understand the problem

Given a string containing brackets, determine whether every opening bracket is closed by the correct type and in the correct order.

Example:

```text
Input:  "({[]})"
Output: True
```

A string can have the correct number of opening and closing brackets and still be invalid:

```text
Input:  "([)]"
Output: False
```

The issue is not only the count. It is the **order in which brackets close**.

### 2.2 Start with the natural approach

When scanning from left to right:

- An opening bracket creates an unresolved obligation.
- A closing bracket must resolve the most recent unresolved opening bracket.
- If the types do not match, the string is invalid.
- If a closing bracket appears when there is no opening bracket to match, the string is invalid.

Why must the most recent opening bracket close first?

Consider:

```text
( [ { } ] )
```

The `{` was opened most recently, so it must be closed before `[` and `(`. This is exactly LIFO behaviour.

### 2.3 Why a stack is the right structure

The stack remembers only the opening brackets that have not yet been matched.

- On an opening bracket: push it.
- On a closing bracket: inspect the stack top.
- If the top is the matching opening bracket: pop it.
- Otherwise: return `False`.

At the end, the stack must be empty. Any remaining opening bracket was never closed.

### 2.4 Visual walkthrough

Input: `({[]})`

| Character | Action | Stack (bottom → top) | Reason |
|---|---|---|---|
| `(` | Push | `(` | Opening bracket |
| `{` | Push | `( {` | Newest opening bracket |
| `[` | Push | `( { [` | Newest opening bracket |
| `]` | Match and pop | `( {` | `[` is on top |
| `}` | Match and pop | `(` | `{` is on top |
| `)` | Match and pop | empty | `(` is on top |

<details>
<summary><strong>What would happen for "([)]"?</strong></summary>

| Character | Action | Stack | Result |
|---|---|---|---|
| `(` | Push | `(` | Continue |
| `[` | Push | `( [` | Continue |
| `)` | Compare with top `[` | `( [` | Mismatch → invalid |

The closing `)` cannot skip over the unmatched `[`. That is why counting brackets is insufficient.
</details>

### 2.5 Algorithm

1. Create an empty stack.
2. Scan each character.
3. Push opening brackets.
4. For a closing bracket:
   - If the stack is empty, return `False`.
   - Pop the top and check whether it is the matching opening bracket.
   - If not, return `False`.
5. Return `True` only if the stack is empty.

### 2.6 Python implementation

```python
def is_valid(s: str) -> bool:
    stack = []
    pairs = {
        ")": "(",
        "]": "[",
        "}": "{"
    }

    for ch in s:
        if ch in "([{":
            stack.append(ch)
        else:
            if not stack:
                return False

            if stack.pop() != pairs[ch]:
                return False

    return len(stack) == 0
```

### 2.7 Complexity

Let \(n\) be the length of the string.

| Complexity | Reason |
|---|---|
| Time: \(O(n)\) | Each character is processed once; each bracket is pushed and popped at most once. |
| Space: \(O(n)\) | In the worst case, all characters are opening brackets. |

### 2.8 Invariant — what remains true?

At every point in the scan:

> The stack contains exactly the opening brackets that have been seen but not yet matched, in their original nesting order.

This invariant explains both the push and pop operations.

### 2.9 Where this intuition extends

- Valid Parentheses
- Decode String — nested repetition needs the most recently opened context first
- Simplify Path — stack-like processing of path components
- Expression parsing — parentheses define nested scopes

**Remember:** A stack is useful here because the most recently opened, unmatched bracket must be resolved first.

---

## 3. Pattern: Monotonic stack

<badge color="success">High-leverage pattern</badge>

### 3.1 Understand the family of problems

A monotonic stack is a stack whose values (or indexed values) remain in a consistent order:

- **Monotonically increasing:** values increase from bottom to top.
- **Monotonically decreasing:** values decrease from bottom to top.

It is useful when an element is waiting for a greater or smaller element, or when we need the nearest boundary that satisfies a comparison.

Common problems:

- Next Greater Element (NGE)
- Next Smaller Element (NSE)
- Previous Greater / Smaller Element
- Stock Span
- Largest Rectangle in Histogram
- Sum of Subarray Minimums / Maximums
- Trapping Rain Water (one of its solutions)

### 3.2 Begin with brute force: Next Greater Element

For every index `i`, find the first element to its right that is greater than `arr[i]`.

Example:

```text
arr = [2, 1, 5, 3, 4]
```

Brute-force thinking:

- Start at index `0`, scan right until finding a value greater than `2`.
- Start at index `1`, scan right until finding a value greater than `1`.
- Repeat for every index.

Result:

```text
[5, 5, -1, 4, -1]
```

The problem is that the same elements may be scanned repeatedly.

| Index | Value | Next greater |
|---:|---:|---:|
| 0 | 2 | 5 |
| 1 | 1 | 5 |
| 2 | 5 | -1 |
| 3 | 3 | 4 |
| 4 | 4 | -1 |

Worst-case time complexity is \(O(n^2)\).

### 3.3 The key question

Instead of repeatedly asking:

> For this element, where is the next greater element?

Ask:

> As I scan from left to right, which earlier elements are still waiting for their next greater element?

This changes the way we process the array.

When a new value arrives, it may answer the question for several earlier values.

For example:

```text
arr = [2, 1, 5, 3, 4]
```

When `5` arrives:

- `1` was waiting for something greater. Its answer is now `5`.
- `2` was also waiting for something greater. Its answer is also `5`.
- Both can be removed from the stack because their answer is known.

The new value resolves pending work.

### 3.4 Build the stack step by step

We store **indices**, not just values. Indices let us access values and preserve positions when duplicates exist.

For Next Greater Element to the right:

- Traverse left to right.
- While the current value is greater than the value at the stack top, pop.
- The current value is the next greater element for every index popped.
- Push the current index.

```text
arr = [2, 1, 5, 3, 4]
```

| Current value | What gets resolved? | Stack after processing (indices) |
|---:|---|---|
| 2 | Nothing | `[0]` |
| 1 | Nothing | `[0, 1]` |
| 5 | Resolves 1 and 2 | `[2]` |
| 3 | Nothing | `[2, 3]` |
| 4 | Resolves 3 | `[2, 4]` |

Indices still in the stack never found a greater value to their right, so their answer remains `-1`.

### 3.5 Visual state changes

```text
Read 2:       [2]
Read 1:       [2, 1]
Read 5:       [2, 1]  → pop 1 (answer = 5)
                       → pop 2 (answer = 5)
              [5]
Read 3:       [5, 3]
Read 4:       [5, 3]  → pop 3 (answer = 4)
              [5, 4]
```

The stack stores unresolved indices. A pop is not arbitrary deletion: it means the current element has permanently answered the popped element's question.

### 3.6 Python implementation — Next Greater Element to the right

```python
def next_greater_right(nums):
    n = len(nums)
    answer = [-1] * n
    stack = []  # indices whose next greater value is unknown

    for i in range(n):
        while stack and nums[i] > nums[stack[-1]]:
            idx = stack.pop()
            answer[idx] = nums[i]

        stack.append(i)

    return answer
```

### 3.7 Why is this \(O(n)\), not \(O(n^2)\)?

The `while` loop is nested inside the `for` loop, but that does not automatically make the algorithm quadratic.

Each index:

- Enters the stack exactly once.
- Leaves the stack at most once.

So across the entire algorithm there can be at most \(n\) pushes and \(n\) pops.

| Operation | Maximum total count |
|---|---:|
| Push | \(n\) |
| Pop | \(n\) |
| Iteration | \(n\) |

Therefore:

- **Time:** \(O(n)\)
- **Auxiliary space:** \(O(n)\)

This is an example of **amortized analysis**: an individual iteration may pop many elements, but the total number of pops across the complete run is bounded by \(n\).

### 3.8 The invariant

> The stack contains indices whose next greater element has not yet been found. Their values are in decreasing order from bottom to top.

When the current value is greater than the top value, the monotonic order breaks. That tells us the current value resolves the top index.

### 3.9 Changing the comparison changes the question

The direction of traversal and the comparison operator determine which boundary you find.

| Desired result | Scan direction | Pop condition |
|---|---|---|
| Next Greater to Right | Left → Right | `current > top` |
| Next Smaller to Right | Left → Right | `current < top` |
| Previous Greater to Left | Left → Right | `current > top` (remaining top is the previous greater candidate) |
| Previous Smaller to Left | Left → Right | `current < top` (remaining top is the previous smaller candidate) |

For previous-element variants, after popping, the remaining stack top is the nearest valid previous candidate. For next-element variants, the current element answers the popped indices.

**Important:** Equal values require careful handling. Whether you pop on `>` or `>=` depends on whether the problem asks for strictly greater or greater-or-equal. This becomes especially important in contribution counting.

---

## 4. Monotonic stack extension: contribution counting

### 4.1 Recognise the problem

Trigger:

> Find the sum of the minimum (or maximum) of every possible subarray.

A brute-force approach enumerates every subarray and calculates its minimum. There are \(O(n^2)\) subarrays, and calculating each minimum naively can make the work even larger.

The useful change in perspective is:

**Do not ask what the minimum is for every subarray. Ask how many subarrays each index contributes its value to.**

### 4.2 Give every subarray one owner

For each index `i`, count the subarrays in which `arr[i]` is the chosen minimum.

Suppose:

```text
arr = [3, 1, 2]
```

The subarrays are:

| Subarray | Minimum | Owner index |
|---|---:|---:|
| `[3]` | 3 | 0 |
| `[3, 1]` | 1 | 1 |
| `[3, 1, 2]` | 1 | 1 |
| `[1]` | 1 | 1 |
| `[1, 2]` | 1 | 1 |
| `[2]` | 2 | 2 |

The value at index `i` contributes:

\[
arr[i]\times \text{number of subarrays owned by }i
\]

So the total is the sum of all index contributions.

### 4.3 Find the boundaries around an index

For minimum ownership, find:

- `prev[i]`: previous index with a **strictly smaller** value.
- `next[i]`: next index with a **smaller or equal** value.

These boundaries tell us how far a subarray can extend while index `i` remains the uniquely assigned minimum under this tie-breaking convention.

The number of choices on the left is:

\[
L_i = i - prev[i]
\]

The number of choices on the right is:

\[
R_i = next[i] - i
\]

Every valid left endpoint can pair with every valid right endpoint:

\[
\text{count}_i = L_i \times R_i
\]

Therefore:

\[
\boxed{
\text{contribution}_i
=
arr[i]\times(i-prev[i])\times(next[i]-i)
}
\]

And the total sum is:

\[
\boxed{
\text{Answer}
=
\sum_{i=0}^{n-1}
arr[i]\times(i-prev[i])\times(next[i]-i)
}
\]

### 4.4 Why one strict boundary and one non-strict boundary?

Duplicates create an ownership problem.

Consider:

```text
arr = [2, 2]
```

The subarray `[2, 2]` has two equal minimum values. If both indices claim ownership, the subarray is counted twice. If neither claims it, it is missed.

We solve this by choosing a consistent tie-breaking rule:

| Boundary | Minimum convention |
|---|---|
| Previous boundary | Strictly smaller (`<`) |
| Next boundary | Smaller or equal (`<=`) |

This assigns a subarray containing equal minimums to one side consistently.

Equivalent stack-pop rules:

- Previous strictly smaller: while scanning left to right, pop while `arr[stack[-1]] >= arr[i]`.
- Next smaller-or-equal: while scanning right to left, pop while `arr[stack[-1]] > arr[i]`.

The asymmetry is intentional.

### 4.5 Work through a complete example

```text
arr = [3, 1, 2]
```

For each index:

| `i` | `arr[i]` | Previous smaller | Next smaller-or-equal | `L` | `R` | Contribution |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 3 | -1 | 1 | 1 | 1 | 3 |
| 1 | 1 | -1 | 3 | 2 | 2 | 4 |
| 2 | 2 | 1 | 3 | 1 | 1 | 2 |

Total:

\[
3+4+2=\boxed{9}
\]

Check by listing all subarray minimums:

```text
[3]       → 3
[3, 1]    → 1
[3, 1, 2] → 1
[1]       → 1
[1, 2]    → 1
[2]       → 2
Total     → 9
```

### 4.6 How to think about maximum contribution

The same ownership idea applies to subarray maximums. Reverse the comparisons:

- Previous strictly greater.
- Next greater-or-equal.

Then:

\[
\text{contribution}_i
=
arr[i]\times(i-prevGreater[i])\times(nextGreater[i]-i)
\]

For problems such as **Sum of Subarray Ranges**, compute:

\[
\text{sum of subarray maximums}
-
\text{sum of subarray minimums}
\]

### 4.7 Complexity

Each boundary array can be computed with a monotonic stack.

- Time: \(O(n)\), because each index is pushed and popped at most once per pass.
- Space: \(O(n)\), for the boundary arrays and stack.

### 4.8 Do not confuse these two monotonic-stack ideas

| Pattern | What are we calculating? | What does a pop mean? |
|---|---|---|
| Next Greater / Smaller | The nearest qualifying element | The current element answers the popped index |
| Contribution Counting | How many subarrays an index owns | The stack helps establish ownership boundaries |

Both use monotonic stacks, but the problem formulation and the meaning of the boundaries are different.

---

## 5. Monotonic stack extension: histogram boundaries

### 5.1 Understand the problem

Given bar heights, find the largest rectangle that can fit inside the histogram.

Example:

```text
heights = [2, 1, 5, 6, 2, 3]
```

The rectangle's height is limited by its shortest bar. Its width is the number of consecutive bars that are at least that tall.

### 5.2 Brute-force thinking

For each bar:

1. Treat its height as the rectangle height.
2. Expand left while bars are at least that high.
3. Expand right while bars are at least that high.
4. Calculate width and area.

The repeated left/right scanning is the bottleneck.

### 5.3 Build the boundary insight

For each bar `i`, find:

- The nearest smaller bar to the left.
- The nearest smaller bar to the right.

Those smaller bars stop the rectangle from extending further.

If the boundaries are `left` and `right`, then:

\[
\text{width}=right-left-1
\]

\[
\text{area}=heights[i]\times\text{width}
\]

The `-1` matters because the boundary bars themselves are smaller and cannot be included.

### 5.4 Example intuition

```text
heights = [2, 1, 5, 6, 2, 3]
```

For the bar of height `5` at index `2`:

```text
index:    0  1  2  3  4  5
height:   2  1  5  6  2  3
              ↑
            height 5
```

- First smaller bar on the left is index `1`.
- First smaller bar on the right is index `4`.
- Width = `4 - 1 - 1 = 2`.
- Area = `5 × 2 = 10`.

The bars of heights `5` and `6` form a rectangle of area `10`.

### 5.5 Why a monotonic stack?

Maintain indices of bars in increasing height order.

When a shorter bar arrives, it tells us that taller bars on the stack cannot extend any further to the right.

For each popped bar:

- The current index is its right smaller boundary.
- After popping, the new stack top is its left smaller boundary.

This gives both boundaries at the moment the bar is popped.

### 5.6 A useful implementation detail: sentinel

After processing all bars, some bars may still be in the stack. They have no smaller bar to their right.

A final sentinel height of `0` forces the remaining bars to be popped and processed.

```python
def largest_rectangle_area(heights):
    stack = []  # indices; heights are increasing
    best = 0
    extended = heights + [0]

    for i, height in enumerate(extended):
        while stack and extended[stack[-1]] > height:
            h = extended[stack.pop()]

            left_smaller = stack[-1] if stack else -1
            width = i - left_smaller - 1

            best = max(best, h * width)

        stack.append(i)

    return best
```

### 5.7 Complexity and invariant

- **Time:** \(O(n)\). Every index is pushed once and popped at most once.
- **Space:** \(O(n)\). The stack can hold up to `n` indices.

Invariant:

> The stack stores indices of bars in increasing height order. When a bar is popped, its maximal width is known.

### 5.8 Connection to other problems

- Maximal Rectangle in a Binary Matrix: treat each row as the base of a histogram and reuse the largest-rectangle solution.
- Trapping Rain Water: also has a monotonic-stack solution, but Two Pointers is its other major approach.

---

## 6. Pattern: Greedy decisions with a stack — Remove K Digits

### 6.1 Understand the problem

Given a number represented as a string, remove `k` digits so the remaining number is as small as possible.

Example:

```text
num = "1432219"
k = 3
Output = "1219"
```

### 6.2 Start with the decision

To make a number smaller, an earlier digit is more significant than a later digit.

Consider two adjacent digits:

```text
... 4 3 ...
```

If we are allowed to remove one digit, removing `4` is better than removing `3`, because the `4` makes the number larger at a more significant position.

This suggests a greedy rule:

> When a smaller digit arrives, remove larger digits immediately before it, as long as removals remain.

### 6.3 Why a stack helps

The most recent digit is the only digit that needs to be compared with the incoming digit first.

If the incoming digit is smaller, the previous digit may be a bad choice. Remove it and compare again with the new stack top.

That repeated “undo the previous choice” behaviour is LIFO.

### 6.4 Walkthrough

```text
num = "1432219", k = 3
```

| Incoming digit | Decision | Stack after decision | Removals left |
|---:|---|---|---:|
| 1 | Push | `1` | 3 |
| 4 | Push | `1 4` | 3 |
| 3 | Remove 4, then push 3 | `1 3` | 2 |
| 2 | Remove 3, then push 2 | `1 2` | 1 |
| 2 | Keep equal digit | `1 2 2` | 1 |
| 1 | Remove 2, then push 1 | `1 2 1` | 0 |
| 9 | Push | `1 2 1 9` | 0 |

Result: `1219`.

### 6.5 Python implementation

```python
def remove_k_digits(num: str, k: int) -> str:
    stack = []

    for digit in num:
        while k > 0 and stack and stack[-1] > digit:
            stack.pop()
            k -= 1

        stack.append(digit)

    # If removals remain, remove digits from the end.
    while k > 0:
        stack.pop()
        k -= 1

    result = "".join(stack).lstrip("0")
    return result if result else "0"
```

### 6.6 Why are leading zeros handled at the end?

The greedy process determines which digits to remove. It does not guarantee that the remaining string has no leading zeros.

For example:

```text
"10200" → after removals may produce "0200"
```

`lstrip("0")` removes leading zeros. If nothing remains, the answer is `"0"`.

### 6.7 Complexity

- **Time:** \(O(n)\). Each digit is pushed once and popped at most once.
- **Space:** \(O(n)\). The stack stores remaining digits.

### 6.8 Where this extends

This is a **greedy monotonic stack**: the stack stores a locally optimal prefix, and a new element can invalidate recent choices.

Related problems include:

- Remove K Digits
- Create Maximum Number (more involved greedy/stack reasoning)
- Smallest Subsequence of Distinct Characters

Do not treat every monotonic-stack problem as a boundary problem. Here, the goal is to construct an optimal sequence.

---

## 7. Pattern: Stack for collision and simulation

### 7.1 Understand the problem

In Asteroid Collision, each integer represents an asteroid:

- Absolute value = size.
- Positive = moving right.
- Negative = moving left.
- Asteroids moving in the same direction do not collide.
- A collision can happen when a right-moving asteroid is followed by a left-moving asteroid.

### 7.2 Identify the only possible collision

A collision is possible only when:

```text
previous asteroid moves right
current asteroid moves left
```

In signs:

```text
stack top > 0 and current < 0
```

Why?

- A positive asteroid moves toward increasing positions.
- A negative asteroid moves toward decreasing positions.
- If the positive asteroid is before the negative one, they move toward each other.

### 7.3 Why a stack?

The current asteroid can only collide with the most recent surviving asteroid in its path.

If that asteroid explodes, the current asteroid may then collide with the one before it. So we repeatedly inspect and possibly remove the stack top.

### 7.4 Collision outcomes

Let `top` be the right-moving asteroid and `current` the incoming left-moving asteroid.

| Comparison | Outcome |
|---|---|
| `abs(top) < abs(current)` | Top explodes; current may collide again |
| `abs(top) > abs(current)` | Current explodes |
| `abs(top) == abs(current)` | Both explode |

If the top is negative, or the current asteroid is positive, this collision condition does not apply.

### 7.5 Python implementation

```python
def asteroid_collision(asteroids):
    stack = []

    for current in asteroids:
        alive = True

        while alive and current < 0 and stack and stack[-1] > 0:
            if stack[-1] < -current:
                stack.pop()
            elif stack[-1] == -current:
                stack.pop()
                alive = False
            else:
                alive = False

        if alive:
            stack.append(current)

    return stack
```

### 7.6 Complexity

- **Time:** \(O(n)\). Each asteroid is pushed once and can be popped at most once.
- **Space:** \(O(n)\). In the worst case, no asteroids collide.

### 7.7 The invariant

> The stack contains the asteroids that have survived all collisions processed so far, in their original order.

### 7.8 Distinguish simulation from monotonic boundaries

| Monotonic boundary stack | Collision simulation stack |
|---|---|
| Pop when an ordering condition is violated | Pop when two objects physically collide |
| Pop often identifies a next/previous boundary | Pop represents an object being destroyed |
| Maintains increasing/decreasing values | Does not need to maintain sorted values |
| Example: Next Greater Element | Example: Asteroid Collision |

The shared idea is that the newest unresolved item interacts with the most recent surviving item first.

---

## 8. Pattern: Min Stack / Max Stack

### 8.1 Understand the design requirement

Design a stack that supports:

- `push(x)`
- `pop()`
- `top()`
- `getMin()`

All in \(O(1)\) time.

A normal stack can perform push, pop, and top in \(O(1)\). But finding the minimum by scanning all elements takes \(O(n)\).

### 8.2 Find the missing information

Suppose the stack contains:

```text
[5, 3, 7, 2, 4]
```

The current minimum is `2`.

If we pop `4`, the minimum remains `2`.

If we then pop `2`, the new minimum becomes `3`.

So we need to remember the **minimum at every stack depth**, not only the current minimum.

### 8.3 Use an auxiliary stack

Maintain two stacks:

1. `stack`: stores actual values.
2. `min_stack`: stores the minimum corresponding to each position in the main stack.

When pushing `x`:

\[
currentMin = \min(x, minStack.top())
\]

Push that running minimum to `min_stack`.

When popping:

- Pop from the main stack.
- Pop from `min_stack` as well.

The top of `min_stack` is always the current minimum.

### 8.4 Walkthrough

Push `5, 3, 7, 2, 4`, then pop once.

| Operation | Main stack | Min stack | Current minimum |
|---|---|---|---:|
| Push 5 | `[5]` | `[5]` | 5 |
| Push 3 | `[5, 3]` | `[5, 3]` | 3 |
| Push 7 | `[5, 3, 7]` | `[5, 3, 3]` | 3 |
| Push 2 | `[5, 3, 7, 2]` | `[5, 3, 3, 2]` | 2 |
| Push 4 | `[5, 3, 7, 2, 4]` | `[5, 3, 3, 2, 2]` | 2 |
| Pop | `[5, 3, 7, 2]` | `[5, 3, 3, 2]` | 2 |

Notice that `min_stack` repeats the minimum when a new value does not change it. That repetition is what allows both stacks to stay aligned.

### 8.5 Python implementation

```python
class MinStack:

    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val: int) -> None:
        self.stack.append(val)

        if not self.min_stack:
            self.min_stack.append(val)
        else:
            current_min = min(val, self.min_stack[-1])
            self.min_stack.append(current_min)

    def pop(self) -> None:
        self.stack.pop()
        self.min_stack.pop()

    def top(self) -> int:
        return self.stack[-1]

    def getMin(self) -> int:
        return self.min_stack[-1]
```

### 8.6 Complexity

| Operation | Time |
|---|---:|
| `push` | \(O(1)\) |
| `pop` | \(O(1)\) |
| `top` | \(O(1)\) |
| `getMin` | \(O(1)\) |

Auxiliary space is \(O(n)\) for the second stack.

### 8.7 The invariant

> At every depth, `min_stack[i]` stores the minimum of `stack[0:i+1]`.

This is why popping both stacks restores the previous minimum automatically.

---

## 9. Pattern: Stack for expression evaluation

### 9.1 Understand postfix notation

In infix notation, the operator is between operands:

```text
2 + 3 * 4
```

In postfix notation, the operator comes after its operands:

```text
2 3 4 * +
```

Postfix is convenient to evaluate with a stack because the operands are available before the operator is encountered.

### 9.2 Build the rule

Scan tokens from left to right:

- If the token is a number, push it.
- If the token is an operator:
  1. Pop the second operand, `b`.
  2. Pop the first operand, `a`.
  3. Compute `a operator b`.
  4. Push the result.

**Order matters for subtraction and division.**

For example, for `8 2 /`:

- First pop gives `b = 2`.
- Second pop gives `a = 8`.
- Calculate `8 / 2`, not `2 / 8`.

### 9.3 Walkthrough

Expression:

```text
2 3 4 * +
```

| Token | Action | Stack |
|---|---|---|
| `2` | Push 2 | `[2]` |
| `3` | Push 3 | `[2, 3]` |
| `4` | Push 4 | `[2, 3, 4]` |
| `*` | Pop 4 and 3; push 12 | `[2, 12]` |
| `+` | Pop 12 and 2; push 14 | `[14]` |

Result: `14`.

### 9.4 Python implementation

```python
def eval_rpn(tokens):
    stack = []

    for token in tokens:
        if token not in {"+", "-", "*", "/"}:
            stack.append(int(token))
            continue

        b = stack.pop()
        a = stack.pop()

        if token == "+":
            result = a + b
        elif token == "-":
            result = a - b
        elif token == "*":
            result = a * b
        else:
            # Truncate division toward zero.
            result = int(a / b)

        stack.append(result)

    return stack[-1]
```

### 9.5 Complexity

For `n` tokens:

- **Time:** \(O(n)\), each token is processed once.
- **Space:** \(O(n)\), for the operand stack.

### 9.6 Where this extends

- Evaluate Reverse Polish Notation
- Basic Calculator
- Infix-to-postfix conversion
- Infix-to-prefix conversion

For infix expressions, operator precedence and parentheses introduce additional rules. The central stack intuition remains: defer operations until the operands and precedence rules say they are ready.

---

# Part II — Queue and deque intuition

## 10. Queue fundamentals: why FIFO matters

A queue follows **First In, First Out (FIFO)**.

Think of a line at a coffee shop:

- New people join at the back.
- The person who has waited longest is served first.

| Operation | Meaning | Typical complexity |
|---|---|---:|
| `enqueue(x)` | Add to the back | \(O(1)\) |
| `dequeue()` | Remove from the front | \(O(1)\) |
| `front()` | Read the first item | \(O(1)\) |

A queue is useful when processing order must follow arrival order.

The key question is:

> Do I need to process the oldest pending item first?

If yes, a queue may be the right structure.

---

## 11. Pattern: BFS with a queue

### 11.1 Understand the problem

Breadth-First Search explores a graph or tree level by level.

For an unweighted graph, BFS can find the shortest path in terms of number of edges.

Why? It explores all nodes at distance `0`, then distance `1`, then distance `2`, and so on.

### 11.2 Why not use a stack?

A stack explores the most recently discovered node first, which leads to depth-first behaviour.

BFS needs the oldest discovered but not-yet-processed node first. That is FIFO behaviour.

### 11.3 Tree walkthrough

Consider:

```text
          1
        /   \
       2     3
      / \   / \
     4   5 6   7
```

Start with queue `[1]`.

| Step | Node processed | Nodes added | Queue after processing |
|---:|---:|---|---|
| 1 | 1 | 2, 3 | `[2, 3]` |
| 2 | 2 | 4, 5 | `[3, 4, 5]` |
| 3 | 3 | 6, 7 | `[4, 5, 6, 7]` |
| 4–7 | 4, 5, 6, 7 | None | `[]` |

BFS order:

```text
1 → 2 → 3 → 4 → 5 → 6 → 7
```

Level grouping:

```text
Level 0: [1]
Level 1: [2, 3]
Level 2: [4, 5, 6, 7]
```

### 11.4 Why mark visited when enqueuing?

In a graph, multiple nodes may point to the same neighbour.

If we wait until a node is removed from the queue to mark it visited, that node may be inserted multiple times by different parents.

Instead:

1. Mark the start node visited.
2. When discovering a neighbour for the first time, mark it visited immediately.
3. Enqueue it.

This ensures each node is enqueued at most once in the standard BFS traversal.

### 11.5 Python implementation — graph BFS

```python
from collections import deque

def bfs(graph, start):
    queue = deque([start])
    visited = {start}
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return order
```

### 11.6 Level-order traversal

To process one complete level at a time, capture the queue size before processing that level.

```python
from collections import deque

def level_order(root):
    if not root:
        return []

    queue = deque([root])
    result = []

    while queue:
        level_size = len(queue)
        level = []

        for _ in range(level_size):
            node = queue.popleft()
            level.append(node.val)

            if node.left:
                queue.append(node.left)

            if node.right:
                queue.append(node.right)

        result.append(level)

    return result
```

Why capture `level_size`?

Because children added during this loop belong to the next level. Processing exactly the queue size captured at the start prevents mixing levels.

### 11.7 Complexity

For a graph with \(V\) vertices and \(E\) edges:

- **Time:** \(O(V+E)\), each vertex is processed once and each edge is examined once (for an adjacency-list representation).
- **Space:** \(O(V)\), for the queue and visited set.

### 11.8 Multi-source BFS

Sometimes there are multiple starting points, all at distance zero.

Examples from the original pattern family:

- Rotten Oranges
- 0/1 Matrix

Instead of running BFS independently from each source:

1. Add every source to the queue initially.
2. Mark all sources as visited or distance zero.
3. Run one normal BFS.

The queue expands outward from all sources together. The first time a cell/node is reached, it has the minimum distance from the nearest source.

### 11.9 The invariant

> The queue contains discovered nodes that are waiting to be processed, in non-decreasing order of distance from the start.

This is the reason BFS finds shortest paths in unweighted graphs.

---

## 12. Pattern: Monotonic deque — Sliding Window Maximum

### 12.1 Understand the problem

Given an array and a window size `k`, return the maximum value in every contiguous window of size `k`.

Example:

```text
nums = [1, 3, -1, -3, 5, 3]
k = 3
```

Windows and their maximums:

| Window | Maximum |
|---|---:|
| `[1, 3, -1]` | 3 |
| `[3, -1, -3]` | 3 |
| `[-1, -3, 5]` | 5 |
| `[-3, 5, 3]` | 5 |

Output:

```text
[3, 3, 5, 5]
```

### 12.2 Brute-force approach

For every window:

1. Look at its `k` elements.
2. Find the maximum.
3. Move the window one step.

There are roughly `n` windows, and finding each maximum costs \(O(k)\).

Time complexity:

\[
O(nk)
\]

The bottleneck is that neighbouring windows overlap. We repeatedly inspect values that we have already considered.

### 12.3 Build the intuition: which values can never become maximum?

Suppose the current deque contains candidates in decreasing order:

```text
[5, 3, 1]
```

A new value `4` arrives.

Can `1` ever become the maximum of a future window while `4` is also in that window?

No. `4` is newer and larger. It will remain in the window at least as long as `1`, so `1` can never beat `4`.

The same reasoning removes `3`.

After processing `4`:

```text
[5, 4]
```

We discard values that are permanently dominated by a newer, larger value.

### 12.4 Why a deque instead of a stack?

We need to remove elements from both ends:

- **Front:** remove indices that have fallen outside the current window.
- **Back:** remove candidates dominated by the new value.

A deque supports both operations in \(O(1)\).

### 12.5 Store indices, not just values

Indices let us determine whether an element is outside the current window.

For a window ending at index `r`, its left boundary is:

\[
left = r-k+1
\]

Any index smaller than `left` has expired.

### 12.6 The three operations

For every index `r`:

1. **Expire old indices:** while the front index is outside the window, pop from the front.
2. **Remove dominated candidates:** while the current value is greater than the value at the back index, pop from the back.
3. **Add current index:** append `r` to the back.

Once the first full window is formed, the front index points to the maximum.

### 12.7 Walkthrough

```text
nums = [1, 3, -1, -3, 5, 3], k = 3
```

The deque stores indices; values are shown for readability.

| `r` | Value | Deque values after processing | Window maximum |
|---:|---:|---|---:|
| 0 | 1 | `[1]` | — |
| 1 | 3 | `[3]` | — |
| 2 | -1 | `[3, -1]` | 3 |
| 3 | -3 | `[3, -1, -3]` | 3 |
| 4 | 5 | `[5]` | 5 |
| 5 | 3 | `[5, 3]` | 5 |

At `r = 4`, the new value `5` dominates all smaller values at the back. They are removed because they cannot become the maximum while `5` remains in the window.

### 12.8 Python implementation

```python
from collections import deque

def max_sliding_window(nums, k):
    dq = deque()  # indices, values decrease from front to back
    result = []

    for r in range(len(nums)):

        # 1. Remove indices outside the current window.
        left = r - k + 1
        while dq and dq[0] < left:
            dq.popleft()

        # 2. Remove candidates dominated by nums[r].
        while dq and nums[dq[-1]] < nums[r]:
            dq.pop()

        # 3. Add the current index.
        dq.append(r)

        # 4. The first full window is now available.
        if r >= k - 1:
            result.append(nums[dq[0]])

    return result
```

### 12.9 Why is this \(O(n)\)?

Each index:

- Is appended to the deque once.
- Can be removed from the front once, or from the back once.
- Cannot be removed repeatedly after it has left.

So total deque operations are linear.

- **Time:** \(O(n)\)
- **Space:** \(O(k)\), because the deque contains at most the indices in the current window.

### 12.10 The invariant

> The deque stores indices in increasing index order, and their corresponding values are in decreasing order from front to back. All stored indices belong to the current window.

Therefore, the front is always the maximum candidate.

For a sliding-window minimum, reverse the value ordering: maintain an increasing deque.

---

# Part III — Connecting the patterns

## 13. Similar-looking patterns: how to choose

| If the problem asks… | Think about… | Core reason |
|---|---|---|
| Matching nested items | Stack | Most recent unresolved item closes first |
| Next/previous greater or smaller | Monotonic stack | A new value resolves earlier waiting values |
| Sum of minimums/maximums of all subarrays | Contribution counting | Count how many subarrays each index owns |
| Largest rectangle in a histogram | Histogram boundaries | Nearest smaller bars determine width |
| Remove digits to make a sequence smallest | Greedy stack | A new value can invalidate recent choices |
| Objects collide in sequence | Simulation stack | Current object interacts with the latest survivor |
| Retrieve current min/max in constant time | Auxiliary stack | Preserve historical min/max state |
| Evaluate postfix expression | Operand stack | Operators consume the latest operands |
| Level-by-level traversal / shortest unweighted path | Queue | Oldest discovered node is processed first |
| Maximum/minimum in each sliding window | Monotonic deque | Expire old candidates and discard dominated ones |

## 14. Stack vs Queue vs Deque

| Structure | Ends used | Ordering rule | Typical problem |
|---|---|---|---|
| Stack | One end | LIFO | Nested brackets |
| Queue | Add back, remove front | FIFO | BFS |
| Deque | Both ends | Depends on algorithm | Sliding window maximum |

## 15. Important cross-topic connections

Some problems can be solved with more than one technique. Keep one primary home for study, but understand the connection.

| Problem | Primary home | Connection |
|---|---|---|
| Trapping Rain Water | Two Pointers | Also has a monotonic-stack solution |
| Generate Parentheses | Backtracking | Brackets appear, but the main task is generating choices |
| LRU / LFU Cache | Hash Map + Doubly Linked List | A design problem; the linked list supports recency/frequency ordering |
| Maximal Rectangle | Histogram + Monotonic Stack | Each matrix row becomes a histogram |
| Sum of Subarray Ranges | Contribution Counting | Maximum contribution minus minimum contribution |

## 16. A final mental checklist

When you face a new problem, ask these questions in order:

1. **Is there a most-recent unresolved item?**  
   Consider a stack.

2. **Is each element waiting for the nearest greater/smaller element?**  
   Consider a monotonic stack.

3. **Does each index contribute to many subarrays?**  
   Consider contribution counting with previous/next boundaries.

4. **Does a new value make earlier choices permanently useless?**  
   Consider a greedy monotonic stack or deque.

5. **Must the oldest discovered item be processed first?**  
   Consider a queue.

6. **Do I need to remove expired items from the front and dominated items from the back?**  
   Consider a monotonic deque.

7. **Can I state the invariant in one sentence?**  
   If not, pause before coding. The invariant is usually the clearest explanation of why the pattern works.

---

# Suggested practice order

Use this sequence to build intuition progressively. Do not rush to the hardest variation before the basic invariant is clear.

| Order | Pattern | Start with |
|---:|---|---|
| 1 | Matching / nesting | Valid Parentheses |
| 2 | Next greater / smaller | Next Greater Element |
| 3 | Monotonic stack application | Stock Span |
| 4 | Histogram boundaries | Largest Rectangle in Histogram |
| 5 | Contribution counting | Sum of Subarray Minimums |
| 6 | Greedy stack | Remove K Digits |
| 7 | Collision simulation | Asteroid Collision |
| 8 | Auxiliary stack | Min Stack |
| 9 | Expression evaluation | Evaluate Reverse Polish Notation |
| 10 | Queue / BFS | Binary Tree Level Order Traversal |
| 11 | Multi-source BFS | Rotting Oranges |
| 12 | Monotonic deque | Sliding Window Maximum |

> **The objective is not to memorise twelve solutions.** It is to recognise a small number of underlying ideas, explain why they work, and adapt them when the problem changes.
