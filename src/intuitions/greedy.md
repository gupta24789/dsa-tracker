# Greedy Algorithms — Detailed Intuition Methodology

> **How to use these notes**
>
> Greedy is not simply “choose the best-looking option now.” A greedy algorithm is correct only when we can justify that a locally best choice can be part of a globally optimal solution.
>
> These notes preserve the five source patterns:
>
> 1. Interval Scheduling / Sorting by Endpoint
> 2. Greedy with Sorting
> 3. Jump Game (Reach-Based Greedy)
> 4. Greedy on Strings / Parentheses
> 5. Candy / Two-Pass Greedy
>
> They also retain the source's Greedy-vs-DP discussion and problem cross-references. Where a rule needs an assumption or belongs to a different specialised variant, that distinction is explained.

---

# 1. What Is a Greedy Algorithm?

## 1.1 The intuition

Imagine choosing one dish at a buffet when you can carry only one plate. A greedy decision picks what seems best at the current moment.

In algorithmic problems, the locally best choice might be:

- The interval that finishes earliest.
- The smallest cookie that satisfies a child.
- The farthest position reachable.
- The largest available bill needed to make change.
- The best value-to-weight ratio.

But a local choice is not automatically globally optimal.

**Greedy algorithm:**

1. Define a criterion for the best current choice.
2. Make that choice.
3. Update the remaining problem.
4. Repeat until complete.

The key challenge is proving that step 2 is safe.

## 1.2 When does greedy work?

Two important ideas are commonly used to justify greedy algorithms.

### Greedy-choice property

There exists an optimal solution that begins with the greedy choice.

This is the central safety condition. If we can make the greedy choice first without losing the possibility of an optimal final answer, we can reduce the remaining problem.

### Optimal substructure

After making a safe choice, the remaining part of the problem can be solved optimally as a smaller problem.

This is also useful in DP, so optimal substructure alone does **not** prove greedy correctness.

## 1.3 Greedy vs Dynamic Programming

The difference is not simply that greedy is faster and DP is slower.

| Greedy | Dynamic Programming |
|---|---|
| Commits to a locally safe choice | Evaluates multiple possible choices through states |
| Needs a proof that the choice is safe | Uses recurrence to compare valid subproblem outcomes |
| Often sorts or maintains a small amount of state | Often stores answers for many subproblems |
| Can be very efficient when the proof works | Handles cases where local choices may need to be reconsidered |
| Example: Activity Selection | Example: Weighted Job Scheduling |
| Example: Fractional Knapsack | Example: 0/1 Knapsack |

A greedy method may be O(n log n), while a DP method may be O(n²) or O(nW), but complexity is not the reason greedy is correct. Correctness comes first.

## 1.4 The key interview question

Before coding, ask:

> Can I prove that making this choice now never prevents an optimal overall solution?

If the answer is not clear, test small counterexamples.

A useful warning sign is when taking a locally attractive option can consume a resource needed by a later, more valuable combination. That often suggests DP or another global optimisation method.

## 1.5 How to prove a greedy algorithm

Three common proof styles are useful.

### 1. Exchange argument

Show that an optimal solution can be changed to include the greedy choice without making it worse.

Typical structure:

1. Take any optimal solution.
2. Compare its first choice with the greedy choice.
3. Replace the optimal solution's choice with the greedy one.
4. Show feasibility is preserved and the objective does not worsen.
5. The remaining problem has the same form, so repeat.

### 2. Stays-ahead argument

Show that after every step, the greedy solution is at least as good as any competing solution according to some progress measure.

Example: in interval scheduling, after selecting the same number of intervals, the greedy solution's last finishing time is no later than the competing solution's last finishing time.

### 3. Cut / safe-choice argument

Show that the current choice is safe because it crosses a boundary in a way that preserves an optimal solution.

This style appears in algorithms such as Kruskal's MST.

For the patterns in this document, exchange arguments and stays-ahead reasoning are especially useful.

---

# 2. Pattern 1 — Interval Scheduling / Sorting by Endpoint

## 2.1 Problem understanding

You are given intervals, each with a start and end time:

```text
[start, end]
```

You want to select the maximum number of mutually compatible (non-overlapping) intervals.

The important constraint is that selecting one interval prevents selecting another interval that overlaps it.

Example:

```text
[1,3], [2,4], [3,5], [4,6], [5,7]
```

The goal is to fit as many activities as possible.

## 2.2 The greedy idea: choose the interval that ends earliest

Sort intervals by their ending time.

Then:

1. Select the first interval.
2. For each next interval, select it if its start is compatible with the end of the last selected interval.
3. Update the last selected end.

Why sort by end time?

Because an interval that finishes earlier releases the shared resource sooner. That leaves at least as much remaining time for future intervals as an interval that finishes later.

The rule is not “choose the shortest interval.” An interval can be short but finish late. The correct criterion is the **earliest finishing time**.

## 2.3 Implementation

```python
def maxNonOverlappingIntervals(intervals):
    if not intervals:
        return 0

    # Sort by ending time; start time breaks ties consistently.
    intervals = sorted(intervals, key=lambda interval: (interval[1], interval[0]))

    count = 0
    last_end = float("-inf")

    for start, end in intervals:
        if start >= last_end:
            count += 1
            last_end = end

    return count
```

This uses the convention that intervals are compatible when the next interval starts at the previous end. That is appropriate for half-open intervals such as `[start, end)` or for scheduling where one activity may begin exactly when the previous one ends.

For closed intervals where sharing an endpoint counts as overlap, the compatibility condition may need to be `start > last_end`. Always follow the problem's interval convention.

## 2.4 Dry run

Input:

```text
[1,3], [2,4], [3,5], [4,6], [5,7]
```

They are already sorted by end time.

| Interval | Check | Decision | Last selected end |
|---|---|---|---:|
| `[1,3]` | `1 >= -∞` | Pick | 3 |
| `[2,4]` | `2 < 3` | Skip | 3 |
| `[3,5]` | `3 >= 3` | Pick | 5 |
| `[4,6]` | `4 < 5` | Skip | 5 |
| `[5,7]` | `5 >= 5` | Pick | 7 |

Selected:

```text
[1,3], [3,5], [5,7]
```

Maximum count = 3.

## 2.5 Why earliest finish is safe: exchange argument

Suppose the interval with the earliest finishing time is `g`.

Consider an optimal solution whose first selected interval is `o`.

Because `g` has the earliest finish:

\[
end(g) \le end(o)
\]

Replace `o` with `g`.

Why does this replacement remain feasible?

- `g` finishes no later than `o`.
- Every later interval that was compatible with `o` is also compatible with `g`, because `g` releases the resource no later.
- The number of selected intervals does not decrease.

So there is an optimal solution that starts with the greedy interval `g`.

After selecting `g`, the remaining problem is the same interval-selection problem restricted to intervals compatible with `g`. Applying the same argument repeatedly proves the greedy strategy.

This is the proof obligation that makes the algorithm trustworthy.

## 2.6 Why sorting by start time or shortest duration can fail

Sorting by start time can select an interval that begins early but blocks several later short intervals.

Example:

```text
[1,10], [2,3], [3,4], [4,5]
```

Choosing the first-starting interval `[1,10]` gives only one activity, while choosing `[2,3]`, `[3,4]`, and `[4,5]` gives three.

The interval finishing earliest is the safe choice for maximising the number of compatible activities.

## 2.7 Related interval problems that use different rules

The source mentions several related problems. They should not all be solved with the activity-selection rule.

### A. Minimum Meeting Rooms / Minimum Platforms

This asks for the maximum number of meetings that overlap at the same time, or equivalently the minimum number of rooms/platforms needed.

A min-heap of end times tracks rooms currently occupied.

```python
import heapq

def minMeetingRooms(intervals):
    if not intervals:
        return 0

    intervals = sorted(intervals, key=lambda x: x[0])
    min_heap = []

    for start, end in intervals:
        # Reuse every room whose meeting has finished.
        while min_heap and min_heap[0] <= start:
            heapq.heappop(min_heap)

        heapq.heappush(min_heap, end)

    return len(min_heap)
```

Why sort by start time? We process meetings in the order they begin. The heap tells us when the earliest currently occupied room becomes free.

Time: O(n log n). Space: O(n).

For platform problems, be careful about whether an arrival and departure at the same time can use the same platform. That determines whether equality is treated as free or occupied.

### B. Job Sequencing with Deadlines and Profits

This is not ordinary maximum-count activity selection.

In the usual unit-time Job Sequencing problem:

- Each job takes one time slot.
- Each job has a deadline.
- Each job has a profit.
- A job earns its profit only if completed by its deadline.
- At most one job can occupy a slot.

A common greedy method sorts jobs by descending profit and assigns each job to the latest available slot no later than its deadline.

The reason for using the latest slot is to preserve earlier slots for jobs with tighter deadlines.

A simple implementation using a slot array:

```python
def jobSequencing(jobs):
    # jobs: (job_id, deadline, profit)
    if not jobs:
        return 0, []

    jobs = sorted(jobs, key=lambda job: job[2], reverse=True)
    max_deadline = max(deadline for _, deadline, _ in jobs)

    slots = [None] * (max_deadline + 1)
    total_profit = 0
    selected = []

    for job_id, deadline, profit in jobs:
        for slot in range(min(deadline, max_deadline), 0, -1):
            if slots[slot] is None:
                slots[slot] = job_id
                total_profit += profit
                selected.append(job_id)
                break

    return total_profit, selected
```

This straightforward version can take O(nD) time, where `D` is the maximum deadline. Disjoint Set Union can optimise the “latest free slot” search.

**Important distinction:** activity selection sorts by end time to maximise the number of compatible intervals; unit-time job sequencing sorts by profit and places jobs into deadline slots to maximise profit.

### C. Merge Intervals

Merge Intervals usually sorts by start time and combines overlapping ranges. It is a different pattern from Activity Selection.

Keep it under sorting / array interval processing rather than applying the earliest-finish selection rule.

## 2.8 Complexity and invariant

For activity selection:

- Sorting: O(n log n).
- Scan: O(n).
- Total time: O(n log n).
- Extra space: depends on sorting implementation; the scan uses O(1) additional state beyond the sorted sequence.

**Invariant to remember:** after selecting an interval, `last_end` is the earliest possible finishing time among solutions with the selected number of intervals. This leaves the maximum remaining room for future choices.

---

# 3. Pattern 2 — Greedy with Sorting

## 3.1 Problem understanding

Some problems ask you to match two groups:

- Children and cookies.
- Workers and tasks.
- Buyers and items.
- Requirements and available resources.

A common goal is to maximise the number of successful matches while avoiding wasting larger resources on smaller requirements.

Sorting both groups can expose a safe order for matching.

## 3.2 Assign Cookies

Each child has a greed factor `g[i]`, the minimum cookie size that satisfies them. Each cookie has a size `s[j]`.

A cookie can satisfy a child only when:

\[
s[j] \ge g[i]
\]

Each child and each cookie can be used at most once. Maximise the number of satisfied children.

### Greedy idea

1. Sort children by increasing greed.
2. Sort cookies by increasing size.
3. Consider the least greedy unsatisfied child.
4. Give them the smallest cookie that satisfies them.
5. If the current cookie is too small, discard it and try the next cookie.

Why use the smallest sufficient cookie? It satisfies the current child while preserving larger cookies for children with larger requirements.

## 3.3 Implementation

```python
def findContentChildren(g, s):
    greed = sorted(g)
    cookies = sorted(s)

    child = 0
    cookie = 0
    satisfied = 0

    while child < len(greed) and cookie < len(cookies):
        if cookies[cookie] >= greed[child]:
            satisfied += 1
            child += 1

        # If the cookie was too small, it cannot satisfy this
        # child or any later child with equal/higher greed.
        cookie += 1

    return satisfied
```

## 3.4 Dry run

```text
greed  = [1, 2, 3]
cookies = [1, 1, 2]
```

| Child greed | Cookie | Decision |
|---:|---:|---|
| 1 | 1 | Assign; child satisfied |
| 2 | 1 | Too small; discard cookie |
| 2 | 2 | Assign; child satisfied |
| 3 | — | No cookie remains |

Maximum satisfied children = 2.

## 3.5 Why the matching is safe

Consider the least greedy child.

- If the smallest remaining cookie is too small, it cannot satisfy this child or any child with a larger greed factor, so discarding it cannot reduce the number of matches.
- If the cookie is sufficient, assigning it to the least greedy remaining child uses the smallest resource that can satisfy anyone still under consideration.
- Giving that child a larger cookie would not satisfy an additional child; it would only consume a resource that may be necessary later.

This exchange reasoning justifies the two-pointer matching strategy.

## 3.6 Fractional Knapsack

Each item has weight and value. Unlike 0/1 Knapsack, you may take a fraction of an item.

Define its value density:

\[
ratio = \frac{value}{weight}
\]

Greedily take the item with the highest value per unit weight first.

Why is this safe? If a solution takes some weight from a lower-density item while leaving a higher-density item partially unused, exchanging that weight for the higher-density item increases or preserves value. Therefore, an optimal solution can be arranged in descending value-density order.

```python
def fractionalKnapsack(items, capacity):
    # items: (value, weight)
    if capacity <= 0:
        return 0.0

    if any(weight <= 0 for value, weight in items):
        raise ValueError("Item weights must be positive")

    items = sorted(
        items,
        key=lambda item: item[0] / item[1],
        reverse=True
    )

    total_value = 0.0

    for value, weight in items:
        if capacity >= weight:
            total_value += value
            capacity -= weight
        else:
            total_value += value * (capacity / weight)
            break

    return total_value
```

This assumes positive item weights and divisible items. If items must be taken whole, this ratio-greedy strategy is not generally optimal.

### Why this differs from 0/1 Knapsack

For fractional knapsack, any portion can be taken, so value density gives a safe exchange rule.

For 0/1 knapsack, an item must be taken whole or not at all. A high value/weight ratio item can prevent a better combination of other items. DP is needed for the general problem.

## 3.7 Lemonade Change: make change greedily

Suppose each lemonade costs $5 and customers pay with $5, $10, or $20 bills. You must give correct change.

When a customer pays with $20, prefer to give:

```text
$10 + $5
```

rather than:

```text
$5 + $5 + $5
```

Why? The $5 bills are more flexible for future customers who pay with $10. Spending a $10 bill when possible preserves more $5 bills.

```python
def lemonadeChange(bills):
    five = 0
    ten = 0

    for bill in bills:
        if bill == 5:
            five += 1

        elif bill == 10:
            if five == 0:
                return False

            five -= 1
            ten += 1

        elif bill == 20:
            if ten > 0 and five > 0:
                ten -= 1
                five -= 1
            elif five >= 3:
                five -= 3
            else:
                return False

        else:
            raise ValueError("Unexpected bill denomination")

    return True
```

The rule “use the largest useful bill first” is justified by preserving smaller bills for future change.

## 3.8 Minimum coins: a crucial assumption

The source mentions sorting denominations descending for minimum coin change. This greedy rule works for some coin systems, but **not for arbitrary denominations**.

Counterexample:

```text
coins = [1, 3, 4]
amount = 6
```

Largest-first greedy chooses:

```text
4 + 1 + 1
```

That is 3 coins.

The optimal answer is:

```text
3 + 3
```

That is 2 coins.

So sorting coins descending does not solve general minimum-coin change. Use DP unless the denomination system is known to have the greedy-choice property (for example, certain canonical currency systems).

## 3.9 Complexity

Assign Cookies:

- Sorting: O(n log n + m log m).
- Two-pointer scan: O(n + m).
- Space: depends on whether sorted copies are created.

Fractional Knapsack:

- Sorting: O(n log n).
- Scan: O(n).
- Space: depends on sorting.

Lemonade Change:

- Time: O(n).
- Extra space: O(1).

**Invariant to remember:** sorting makes the remaining choices comparable. The greedy matching rule must preserve the most flexible resources or the highest-value opportunities for later steps.

---

# 4. Pattern 3 — Jump Game (Reach-Based Greedy)

## 4.1 Problem understanding

Each array value represents the maximum distance you can jump forward from that index.

Example:

```text
nums = [2, 3, 1, 1, 4]
```

From index 0, you can jump to index 1 or 2. From index 1, you can jump as far as index 4.

There are two distinct questions:

1. Can you reach the final index?
2. What is the minimum number of jumps required?

Both use a farthest-reach idea, but the state and stopping rule differ.

## 4.2 Jump Game I — can you reach the end?

Maintain:

> `farthest` = farthest index reachable using the positions processed so far.

At index `i`:

- If `i > farthest`, the current position is unreachable. We cannot proceed.
- Otherwise, update `farthest = max(farthest, i + nums[i])`.
- If `farthest` reaches the last index, success is possible.

```python
def canJump(nums):
    if not nums:
        return False

    farthest = 0

    for i, jump in enumerate(nums):
        if i > farthest:
            return False

        farthest = max(farthest, i + jump)

        if farthest >= len(nums) - 1:
            return True

    return True
```

For a one-element array, the last index is already reached, so the function returns `True`.

## 4.3 Why this greedy state is enough

You do not need to remember every path that got you to each position.

If some processed position gives a reach of 7, then all positions up to 7 are potentially reachable from the current frontier under the problem's jump rule. A smaller farthest reach is never more useful than a larger one.

Keeping only the maximum reach discards dominated possibilities.

## 4.4 Jump Game II — minimum number of jumps

Now the goal is to minimise the number of jumps.

The key intuition is to view all positions reachable with the same number of jumps as a **BFS-like layer**.

Maintain:

- `current_end`: the end of the range reachable using the current number of jumps.
- `farthest`: the farthest position reachable from any index in the current range.
- `jumps`: number of jumps used to reach the current layer.

When scanning reaches `current_end`, the current layer is exhausted. To continue, we must use one more jump, and the next layer ends at `farthest`.

This is similar to BFS, but because reachable positions form contiguous ranges, we can process each index once without a queue.

## 4.5 Implementation

```python
def jump(nums):
    n = len(nums)

    if n <= 1:
        return 0

    jumps = 0
    current_end = 0
    farthest = 0

    # The final index itself does not need to start another jump.
    for i in range(n - 1):
        if i > farthest:
            return -1  # unreachable

        farthest = max(farthest, i + nums[i])

        if i == current_end:
            # We have finished scanning the current jump layer.
            if farthest == current_end:
                return -1  # no progress is possible

            jumps += 1
            current_end = farthest

            if current_end >= n - 1:
                return jumps

    return -1
```

Many coding platforms guarantee that the end is reachable. In those problems, `-1` is not needed for valid input, but including it makes the implementation explicit for unreachable arrays.

## 4.6 Dry run

```text
nums = [2, 3, 1, 1, 4]
```

Start:

```text
jumps = 0
current_end = 0
farthest = 0
```

| Index | Value | Farthest after processing | Boundary reached? | Action |
|---:|---:|---:|---|---|
| 0 | 2 | 2 | Yes (`i == 0`) | Jump 1; `current_end = 2` |
| 1 | 3 | 4 | No | Keep scanning current layer |
| 2 | 1 | 4 | Yes (`i == 2`) | Jump 2; `current_end = 4` |

The end is reached in 2 jumps.

One optimal path is:

```text
0 → 1 → 4
```

The algorithm does not need to store that exact path to calculate the minimum number of jumps.

## 4.7 Why boundary crossing gives the minimum

Every index in the current range is reachable using the same number of jumps.

Before the current boundary, there may be multiple choices, but none requires another jump yet. Scanning the whole range finds the farthest endpoint obtainable with exactly one additional jump.

When the scan reaches the boundary, no position in the current layer remains to be considered. If the end has not been reached, the next jump is necessary.

Thus each boundary crossing advances exactly one BFS layer. The first layer that reaches the final index gives the minimum jump count.

## 4.8 Complexity

- Time: O(n), each index is scanned once.
- Auxiliary space: O(1).

**Invariant to remember:** `current_end` is the end of the current jump-count layer; `farthest` is the end of the next layer discovered while scanning it.

---

# 5. Pattern 4 — Greedy on Strings / Parentheses

This source pattern includes several string problems that share a left-to-right greedy style, but their exact state differs. The most important example is the wildcard-parentheses problem.

## 5.1 Valid Parenthesis String with `*`

Given a string containing:

- `(`: opening parenthesis.
- `)`: closing parenthesis.
- `*`: can represent `(`, `)`, or an empty string.

Determine whether some interpretation produces a valid parentheses string.

A valid parentheses string must satisfy:

1. Every prefix has at least as many opening parentheses as closing parentheses.
2. At the end, the number of opening and closing parentheses is equal.

## 5.2 Why one open-count is not enough

For an ordinary parentheses string, you can track one balance:

- `(` increments balance.
- `)` decrements balance.
- A negative balance means invalid.
- Final balance must be zero.

But `*` is ambiguous. At each star, there are multiple possible balances.

Instead of trying every interpretation, track a range:

- `low` = minimum possible number of unmatched open parentheses.
- `high` = maximum possible number of unmatched open parentheses.

The true possible balances are not necessarily every integer in this range in every formulation, but the bounds are sufficient for the validity test.

## 5.3 Derive the transitions

For `(`:

```text
low += 1
high += 1
```

For `)`:

```text
low -= 1
high -= 1
```

For `*`:

- It can be `)`, decreasing the minimum by one.
- It can be empty, leaving the balance unchanged.
- It can be `(`, increasing the maximum by one.

So:

```text
low -= 1
high += 1
```

A negative minimum can be clamped to zero because a negative number of unmatched opening parentheses is impossible in a valid interpretation.

If `high < 0`, even the most optimistic interpretation has too many closing parentheses. No future character can fix this prefix, so return `False`.

At the end, validity is possible exactly when `low == 0`.

## 5.4 Implementation

```python
def checkValidString(s):
    low = 0
    high = 0

    for char in s:
        if char == "(":
            low += 1
            high += 1

        elif char == ")":
            low -= 1
            high -= 1

        elif char == "*":
            low -= 1  # treat as ')'
            high += 1  # treat as '('

        else:
            raise ValueError("Unexpected character")

        if high < 0:
            return False

        low = max(low, 0)

    return low == 0
```

## 5.5 Dry run

```text
s = "(*))"
```

| Character | `low` before clamp | `high` | `low` after clamp |
|---|---:|---:|---:|
| `(` | 1 | 1 | 1 |
| `*` | 0 | 2 | 0 |
| `)` | -1 | 1 | 0 |
| `)` | -1 | 0 | 0 |

At the end:

```text
low = 0
```

A valid interpretation exists. For example, treat `*` as `(`:

```text
(())
```

## 5.6 Minimum bracket reversals

This is a related bracket-greedy problem, but it does not use the wildcard min/max state.

For a string containing only `{` and `}`, the minimum number of reversals required to balance it is impossible when its length is odd.

After removing already matched pairs:

- Let `open` be the number of unmatched `{`.
- Let `close` be the number of unmatched `}`.

The minimum reversals are:

\[
\left\lceil \frac{open}{2} \right\rceil +
\left\lceil \frac{close}{2} \right\rceil
\]

For non-negative integers:

```python
def minBracketReversals(s):
    if len(s) % 2:
        return -1

    open_count = 0
    close_count = 0

    for char in s:
        if char == "{":
            open_count += 1
        elif char == "}":
            if open_count > 0:
                open_count -= 1
            else:
                close_count += 1
        else:
            raise ValueError("Expected only '{' and '}'")

    return (open_count + 1) // 2 + (close_count + 1) // 2
```

This formula is for curly-bracket reversals where one bracket can be flipped. It should not be confused with minimum insertions or deletions.

## 5.7 Remove K Digits: monotonic stack + greedy

Remove exactly `k` digits from a numeric string to obtain the smallest possible number.

The greedy decision is:

> When the current digit is smaller than the previous kept digit, removing the previous larger digit makes the number smaller at the earliest differing position.

A monotonic increasing stack stores the digits kept so far.

```python
def removeKdigits(num, k):
    stack = []

    for digit in num:
        while k > 0 and stack and stack[-1] > digit:
            stack.pop()
            k -= 1

        stack.append(digit)

    # If digits are non-decreasing, remove from the end.
    while k > 0:
        stack.pop()
        k -= 1

    result = "".join(stack).lstrip("0")
    return result or "0"
```

Why remove from the end when `k` remains? If no descending pair was found, keeping an earlier smaller digit and removing later larger digits is the best remaining option.

This is a greedy algorithm implemented with a monotonic stack, rather than the min/max-open-count technique used for wildcard parentheses.

## 5.8 Complexity and invariant

For wildcard parentheses:

- Time: O(n).
- Space: O(1).

For Remove K Digits:

- Time: O(n), because each digit is pushed and popped at most once.
- Space: O(n) for the stack.

**Invariant to remember:** maintain only the range of feasible unmatched-open counts for wildcard parentheses; for Remove K Digits, keep a monotonic increasing sequence by removing a larger earlier digit when a smaller digit arrives.

---

# 6. Pattern 5 — Candy / Two-Pass Greedy

## 6.1 Problem understanding

There are children standing in a line. Each child has a rating.

Rules:

1. Every child must receive at least one candy.
2. A child with a higher rating than an immediate neighbour must receive more candies than that neighbour.

Minimise the total number of candies.

The challenge is that each child is constrained by both the left and right neighbours.

## 6.2 Why one left-to-right pass is insufficient

A left-to-right pass can enforce:

> If the current rating is higher than the left neighbour, give the current child more candies than the left neighbour.

But it does not yet know whether the current child must have more candies than the right neighbour.

A later decrease in ratings can impose a constraint backward on earlier decisions.

Therefore, use two directional passes.

## 6.3 Derive the two passes

Start by giving everyone one candy:

```python
candies = [1] * n
```

### Pass 1 — Left to right

If:

```text
ratings[i] > ratings[i - 1]
```

then:

```text
candies[i] = candies[i - 1] + 1
```

This guarantees the left-neighbour rule.

### Pass 2 — Right to left

If:

```text
ratings[i] > ratings[i + 1]
```

then child `i` must have more candies than the right neighbour.

But do not overwrite a larger value already assigned by the first pass. Use:

```text
candies[i] = max(candies[i], candies[i + 1] + 1)
```

This preserves the left constraint while enforcing the right constraint.

## 6.4 Implementation

```python
def candy(ratings):
    n = len(ratings)

    if n == 0:
        return 0

    candies = [1] * n

    # Enforce constraints relative to the left neighbour.
    for i in range(1, n):
        if ratings[i] > ratings[i - 1]:
            candies[i] = candies[i - 1] + 1

    # Enforce constraints relative to the right neighbour.
    for i in range(n - 2, -1, -1):
        if ratings[i] > ratings[i + 1]:
            candies[i] = max(
                candies[i],
                candies[i + 1] + 1
            )

    return sum(candies)
```

## 6.5 Dry run

```text
ratings = [1, 0, 2]
```

Initial:

```text
candies = [1, 1, 1]
```

Left-to-right:

- Rating 0 is not greater than rating 1: unchanged.
- Rating 2 is greater than rating 0: give it one more.

```text
candies = [1, 1, 2]
```

Right-to-left:

- Rating 0 (index 1) is not greater than rating 2: unchanged.
- Rating 1 (index 0) is greater than rating 0 (index 1): give it at least 2.

```text
candies = [2, 1, 2]
```

Total:

\[
2 + 1 + 2 = 5
\]

## 6.6 Why `max` is essential

Consider:

```text
ratings = [1, 2, 3, 2, 1]
```

The left-to-right pass gives:

```text
[1, 2, 3, 1, 1]
```

The right-to-left pass must increase the first descending child chain from the right:

```text
[1, 2, 3, 2, 1]
```

If the right-to-left pass simply assigned `candies[i + 1] + 1`, it could accidentally reduce a value already needed to satisfy the left-neighbour constraint. `max` combines both requirements.

## 6.7 Correctness intuition

The initial value 1 is the minimum possible for every child.

The left-to-right pass raises a child's candy count only as much as required by an increasing relation with its left neighbour.

The right-to-left pass raises a child's count only as much as required by an increasing relation with its right neighbour, without undoing the first pass.

At the end, every adjacent rating inequality is satisfied. Since the algorithm starts with the minimum possible baseline and raises counts only when a neighbour constraint requires it, the resulting assignment is minimal.

## 6.8 Complexity

- Time: O(n), two linear passes.
- Space: O(n) for the candies array.

**Invariant to remember:** the first pass satisfies every left-neighbour constraint; the second pass satisfies every right-neighbour constraint while preserving the first using `max`.

---

# 7. Greedy vs DP — How to Decide

## 7.1 A local choice can fail

Consider 0/1 Knapsack:

```text
capacity = 50

item A: weight 10, value 60
item B: weight 20, value 100
item C: weight 30, value 120
```

Value-to-weight ratios:

```text
A: 6
B: 5
C: 4
```

A greedy ratio strategy selects A and B:

```text
weight = 30
value = 160
```

Then C does not fit.

But selecting B and C gives:

```text
weight = 50
value = 220
```

So ratio-greedy is not optimal for 0/1 Knapsack.

Why does fractional Knapsack allow the ratio rule? Because fractions can be exchanged continuously. In 0/1 Knapsack, items are indivisible.

## 7.2 Weighted Job Scheduling: the interval counterexample

Activity Selection maximises the **number** of compatible intervals and is solved by earliest finish time.

Weighted Job Scheduling maximises the **total profit** of compatible jobs.

A long job may have a high profit, while several shorter compatible jobs may together be worth more. The earliest-finish rule does not generally solve the weighted version.

A common DP state sorts jobs by end time:

> `dp[i]` = maximum profit using the first `i` jobs.

For job `i`, compare:

- Skip it: `dp[i-1]`.
- Take it: its profit plus the best result among jobs ending before it starts.

This needs a predecessor search (often binary search), resulting in O(n log n) time.

```python
from bisect import bisect_right

def weightedJobScheduling(startTime, endTime, profit):
    jobs = sorted(zip(endTime, startTime, profit))
    ends = [job[0] for job in jobs]
    n = len(jobs)

    dp = [0] * (n + 1)

    for i, (end, start, value) in enumerate(jobs, start=1):
        # Number of earlier jobs whose end <= this start.
        previous_count = bisect_right(ends, start, 0, i - 1)

        take = value + dp[previous_count]
        skip = dp[i - 1]

        dp[i] = max(take, skip)

    return dp[n]
```

This is a useful contrast:

- Unweighted Activity Selection → greedy.
- Weighted Job Scheduling → DP in the general case.

## 7.3 Practical decision checklist

Before committing to greedy, ask:

1. What is the local choice?
2. What makes that choice better than the alternatives?
3. Can I exchange a non-greedy choice in an optimal solution for the greedy choice?
4. Does the exchange preserve feasibility?
5. Does it preserve or improve the objective?
6. After the greedy choice, is the remaining problem structurally the same?
7. Can I produce a small counterexample?

If the proof is missing, do not assume greedy works because the code looks simple.

---

# 8. How the Five Patterns Connect

| Pattern | Local decision | Why it can be safe |
|---|---|---|
| Interval Scheduling | Pick the compatible interval that ends earliest | Leaves at least as much room for all future intervals |
| Greedy with Sorting | Match the smallest sufficient resource / use highest density when divisible | Preserves larger resources or permits an exchange by density |
| Jump Game | Keep the farthest reachable frontier | A smaller reach is dominated by a larger reach |
| Parentheses / Strings | Maintain feasible balance bounds or remove a harmful earlier digit | The state captures all relevant feasible balances / monotonic order |
| Candy | Satisfy one directional neighbour constraint, then the other | Two passes combine the minimum requirements from both directions |

These patterns look different, but every one relies on a carefully selected summary of the decisions made so far.

---

# 9. Problem → Pattern Cross-References

This table follows the source notes and separates related problems that use different greedy rules.

| Problem | Home pattern | Why it belongs there / related idea |
|---|---|---|
| Activity Selection | Interval Scheduling | Sort by finish time and take the earliest compatible interval |
| Maximum Non-overlapping Intervals | Interval Scheduling | Greedy maximum-count interval selection |
| N Meetings in One Room | Interval Scheduling | Same earliest-finish rule |
| Minimum Meeting Rooms / Minimum Platforms | Interval Scheduling family | Sort by start/arrival and track active end/departure times with a min-heap or two pointers |
| Job Sequencing with Deadlines and Profits | Greedy with Sorting (specialised scheduling) | Sort by profit and place each unit-time job in the latest free slot |
| Assign Cookies | Greedy with Sorting | Sort requirements and resources; smallest sufficient match |
| Fractional Knapsack | Greedy with Sorting | Descending value-to-weight ratio; items are divisible |
| Lemonade Change | Greedy with Sorting / Resource Preservation | Prefer spending larger useful bills to preserve smaller bills |
| Jump Game I | Jump Game | Maintain maximum reachable index |
| Jump Game II | Jump Game | Treat reachable ranges as BFS-like layers |
| Minimum Taps | Jump Game / Reach-Based Greedy | Extend the covered frontier with the available interval reaches |
| Valid Parenthesis String | Greedy on Strings | Track minimum and maximum possible open counts |
| Minimum Bracket Reversals | Greedy on Strings / Counting | Match pairs, then count unmatched open and close brackets |
| Remove K Digits | Greedy + Monotonic Stack | Remove a larger previous digit when a smaller digit arrives |
| Candy | Two-Pass Greedy | Enforce left and right neighbour constraints separately |

## 9.1 Cross-topic home retained from the source

| Problem | Primary home | Why |
|---|---|---|
| Merge Intervals | Array / Sorting-Based | Sort by start and merge overlapping ranges; this is different from selecting the maximum number of non-overlapping intervals |
| 0/1 Knapsack | Dynamic Programming | Indivisible items can make local ratio choices suboptimal |
| Weighted Job Scheduling | Dynamic Programming | Maximise total profit; earliest-finish activity selection is not sufficient |
| Coin Change (general denominations) | Dynamic Programming | Largest-denomination-first can fail unless the coin system is known to be canonical |

---

# 10. Greedy Decision Flow

Use this after identifying the objective and constraints.

```mermaid
flowchart TD
    A([Greedy Candidate]) --> B{What structure?}
    B -->|Intervals| C{Objective?}
    C -->|Max compatible count| D[Sort by end time]
    C -->|Min rooms/resources| E[Sort by start + min-heap]
    C -->|Max profit with deadlines| F[Sort by profit + latest free slot]
    B -->|Two groups to match| G[Sort both + two pointers]
    B -->|Reach / minimum jumps| H[Track farthest reach and jump boundary]
    B -->|Wildcard parentheses| I[Track min/max possible open count]
    B -->|Neighbour constraints| J[Two directional passes]
    B -->|String minimisation| K[Monotonic stack + greedy removal]
    D --> L{Can the local choice be proven safe?}
    E --> L
    F --> L
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L
    L -->|Yes, exchange/stays-ahead proof| M[Use greedy]
    L -->|No / counterexample exists| N[Consider DP or another method]
```

---

# 11. A Repeatable Method for Solving Greedy Problems

## Step 1 — Understand the objective exactly

Are you maximising count, maximising profit, minimising resources, minimising jumps, or constructing the smallest sequence?

A small change in objective can change the correct greedy rule.

Example:

- Maximum number of non-overlapping intervals → sort by end.
- Minimum rooms for overlapping intervals → sort by start and use active end times.
- Maximum profit with job deadlines → sort by profit and place jobs into slots.
- Maximum profit with arbitrary job durations and compatibility → weighted interval DP.

## Step 2 — Identify the resource or constraint

What gets consumed by a choice?

- Time interval.
- Cookie or resource.
- Reachable index.
- Open-parenthesis balance.
- Candy count imposed by neighbours.

The safe choice usually preserves the most useful remaining resource.

## Step 3 — State the greedy rule in one sentence

Examples:

- “Choose the compatible interval with the earliest finish.”
- “Give the least greedy child the smallest cookie that satisfies them.”
- “Keep the farthest reachable position.”
- “Use the largest bill that still makes valid change.”
- “Remove a previous larger digit when a smaller digit arrives.”
- “Satisfy the left-neighbour rule and then the right-neighbour rule.”

If the rule is vague, the proof will be vague too.

## Step 4 — Prove the choice is safe

Try an exchange argument:

- Take an optimal solution.
- Replace its choice with the greedy choice.
- Show the replacement does not make the result worse.
- Show the remaining problem still has the same form.

Or use a stays-ahead invariant.

## Step 5 — Test against counterexamples

Try examples where a locally attractive choice might block future options.

For instance:

- A long interval with an early start.
- A high-ratio but large 0/1 item.
- A coin system such as `[1, 3, 4]`.
- A jump array with a zero before the destination.
- A long descending rating slope in Candy.
- A wildcard at the beginning or end of a parentheses string.

## Step 6 — Choose the data structure

Greedy often becomes efficient because the right data structure makes the local choice cheap:

| Need | Data structure |
|---|---|
| Process intervals by end | Sorted list |
| Track earliest room to become free | Min-heap |
| Match two sorted groups | Two pointers |
| Maintain farthest reach | Scalar variable |
| Remove digits while preserving monotonic order | Stack |
| Track feasible parenthesis balances | Two integers |
| Enforce neighbour constraints | Array + directional scans |

## Step 7 — Analyse complexity

Separate:

- Sorting cost.
- Scanning cost.
- Heap operations.
- Stack pushes and pops.
- Auxiliary storage.

A greedy scan may be O(n), but sorting can make the full algorithm O(n log n).

---

# 12. Final Mental Models

1. **Greedy is a proof, not a hunch:** locally best must be globally safe.
2. **Earliest finish is the safe interval choice** when maximising the number of compatible activities.
3. **Different scheduling objectives need different rules:** activity selection, meeting rooms, and job sequencing are not interchangeable.
4. **Sorting creates a useful order:** match the smallest sufficient resource or take the highest density when fractional selection is allowed.
5. **Greedy reach discards dominated states:** a farther reachable frontier is never worse than a shorter one.
6. **Jump Game II is BFS-like:** each current boundary represents one jump layer.
7. **Wildcard parentheses need a range:** track minimum and maximum feasible unmatched opening counts.
8. **Monotonic stack decisions are greedy:** remove an earlier larger digit when a smaller digit improves the number at the first differing position.
9. **Candy needs both directions:** one pass handles left constraints; the reverse pass handles right constraints without undoing the first.
10. **When the proof fails, reconsider the model:** DP may be needed because combinations of choices matter.

> **The unifying move for greedy problems:** identify what a choice consumes, define the locally safe decision, and prove that an optimal solution can be made to contain that decision. If that proof cannot be established, do not rely on greedy intuition alone.
