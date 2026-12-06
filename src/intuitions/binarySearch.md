# Binary Search — Detailed Intuition Playbook

> **Learning goal:** Understand binary search as a way to eliminate impossible parts of a search space. The goal is not to memorise pointer templates, but to know exactly why each half can be discarded.
>
> **Study sequence:** Understand the search space → identify the monotonic property → decide what `mid` tells us → discard the impossible region → preserve the answer boundary → implement → analyse.

---

# How to use these notes

Every pattern follows the same learning path.

| Step | What to understand |
|---|---|
| 1. Problem understanding | What are we searching for: a value, a boundary, a peak, or an answer? |
| 2. Search space | What are the possible positions or answers? |
| 3. Monotonic property | What lets us eliminate half the search space? |
| 4. Brute force | What would a linear scan or direct approach cost? |
| 5. Pointer reasoning | What does the middle element tell us? |
| 6. Boundary walkthrough | How do `left`, `right`, and `mid` change? |
| 7. Invariant | What must remain true after every iteration? |
| 8. Implementation | Why are we using `left <= right` or `left < right`? |
| 9. Complexity | How many times can the search space be halved? |
| 10. Variations | How does the same reasoning solve related problems? |

**Reading rule:** Never update a pointer just because a template says so. Be able to explain why the discarded region cannot contain the answer.

---

# Part I — Understand binary search

## 1. What is Binary Search?

Think of finding a word in a dictionary.

You do not read every page from the beginning. You open the middle:

- If the word you need comes later, discard the earlier pages.
- If it comes earlier, discard the later pages.
- Repeat until you find the word or there is no search space left.

This is binary search.

### 1.1 Linear search vs Binary Search

Suppose:

```text
arr = [1, 2, 3, 4, 5, 6, 7, 8]
target = 7
```

**Linear search:** inspect elements one by one.

```text
1 → no
2 → no
3 → no
4 → no
5 → no
6 → no
7 → found
```

**Binary search:** inspect the middle and repeatedly discard half.

```text
[1, 2, 3, 4, 5, 6, 7, 8]
          mid = 4
          4 < 7 → search right

[5, 6, 7, 8]
      mid = 6
      6 < 7 → search right

[7, 8]
  mid = 7 → found
```

The key difference is how much work each comparison eliminates.

| Approach | Work per decision | Time |
|---|---|---:|
| Linear search | Removes one candidate | \(O(n)\) |
| Binary search | Removes roughly half the candidates | \(O(\log n)\) |

### 1.2 The golden rule: monotonicity

Binary search works when the search space has a property that lets us decide which region can be discarded.

For a sorted array:

```text
arr[i] < target       arr[i] >= target
      False      |         True
```

For a minimum-feasible-answer problem:

```text
answer:       too small       feasible
                  False  |  True
```

The important property is that the condition changes in one direction and never changes back.

This is called a **monotonic property**.

### 1.3 The main question to ask

> After checking the middle, can I prove that the answer cannot be in one of the two halves?

If yes, binary search may apply.

The collection does not always need to be a sorted array. It may be:

- A sorted array of values.
- A sorted answer space.
- A range of indices with a monotonic condition.
- A sequence that has a peak or a rotated sorted structure.

### 1.4 Why is the time complexity \(O(\log n)\)?

Each iteration reduces the search space approximately by half:

\[
n,\quad \frac n2,\quad \frac n4,\quad \frac n8,\dots
\]

After `t` iterations:

\[
\frac{n}{2^t}\approx 1
\]

Therefore:

\[
2^t\approx n
\]

Taking logarithms:

\[
\boxed{t=O(\log n)}
\]

---

# Part II — Binary Search patterns

## 2. Pattern: Classic Binary Search

### 2.1 Understand the problem

Given a sorted array, find the index of a target value. If it does not exist, return `-1`.

Example:

```text
arr = [1, 3, 5, 7, 9, 11, 13]
target = 11
```

Because the array is sorted, if the middle value is smaller than the target, every value to its left is also too small.

That is the reason we can discard the left half.

### 2.2 Start with the brute-force approach

A linear scan checks each value:

```python
for i, num in enumerate(nums):
    if num == target:
        return i
```

Worst-case time: \(O(n)\).

The array is sorted, so scanning values that are already known to be too small or too large is unnecessary.

### 2.3 Define the search space

Use two pointers:

- `left`: first index still under consideration.
- `right`: last index still under consideration.

We use a **closed interval**:

\[
[left,right]
\]

Initially:

```python
left = 0
right = len(nums) - 1
```

The key invariant is:

> If the target exists, its index must be inside the current interval `[left, right]`.

### 2.4 What does `mid` tell us?

Calculate:

\[
mid=left+\left\lfloor\frac{right-left}{2}\right\rfloor
\]

There are three possibilities:

| Comparison | Meaning | Safe update |
|---|---|---|
| `nums[mid] == target` | Found the target | Return `mid` |
| `nums[mid] < target` | Target must be to the right | `left = mid + 1` |
| `nums[mid] > target` | Target must be to the left | `right = mid - 1` |

Why do we use `mid + 1` and `mid - 1`?

Because we have already checked `mid`. If it is not the target, it cannot remain a candidate.

### 2.5 Walkthrough

```text
arr = [1, 3, 5, 7, 9, 11, 13]
target = 11
```

| Iteration | `left` | `right` | `mid` | `arr[mid]` | Decision |
|---:|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 3 | 7 | 7 < 11 → `left = 4` |
| 2 | 4 | 6 | 5 | 11 | Found |

Visual search-space reduction:

```text
Initial:    [1, 3, 5, 7, 9, 11, 13]
                      ↑ mid = 7
Discard:    [1, 3, 5, 7]

Remaining:                 [9, 11, 13]
                                ↑ mid = 11
Found.
```

### 2.6 Python implementation

```python
def binary_search(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return mid

        elif nums[mid] < target:
            left = mid + 1

        else:
            right = mid - 1

    return -1
```

### 2.7 Why `while left <= right`?

We are using a closed interval `[left, right]`.

When `left == right`, there is still one candidate index to inspect. Therefore, the loop must include equality.

When `left > right`, the interval is empty and the target cannot be present.

### 2.8 Why use `left + (right - left) // 2`?

The common expression:

```python
mid = (left + right) // 2
```

can overflow in languages with fixed-width integers when `left + right` is too large.

The alternative:

```python
mid = left + (right - left) // 2
```

avoids that addition overflow. Python integers do not have this practical overflow issue, but this is a useful general habit.

### 2.9 Complexity

- **Time:** \(O(\log n)\), because the search interval is halved each iteration.
- **Extra space:** \(O(1)\), for the iterative implementation.

### 2.10 Common mistakes

| Mistake | Why it is wrong |
|---|---|
| `left = mid` | May not shrink the interval when `mid == left` |
| `right = mid` | May not shrink the interval when `mid == right` |
| Using `left < right` with this exact closed-interval template | Can skip the final remaining candidate |
| Forgetting `mid` after a failed equality check | Causes an infinite loop in some boundary configurations |

**Remember:** Classic binary search finds an exact value. Use a closed interval, inspect the middle, and remove the middle when it is not the answer.

---

## 3. Pattern: Lower Bound and Upper Bound

### 3.1 Understand the problem

Sometimes we do not want to find just any occurrence of a target.

We want a **boundary**:

- First occurrence.
- Last occurrence.
- First position where a value can be inserted.
- Count of occurrences.
- Floor or ceiling in a sorted array.

Example:

```text
arr = [1, 3, 3, 3, 5, 7]
target = 3
```

Classic binary search may return index `2`, `3`, or `1` depending on the implementation and data. But if the question asks for the first `3`, we need a boundary search.

### 3.2 The key idea: find the first position where a condition becomes true

For a sorted array and target `3`:

Condition:

```python
nums[i] >= 3
```

The condition across the array is:

```text
Value:       1   3   3   3   5   7
Condition:   F   T   T   T   T   T
                  ↑
             first True
```

The lower bound is the first index where `nums[i] >= target`.

Upper bound uses a slightly different condition:

```python
nums[i] > 3
```

```text
Value:       1   3   3   3   5   7
Condition:   F   F   F   F   T   T
                          ↑
                     first True
```

### 3.3 Definitions

| Boundary | Meaning |
|---|---|
| Lower bound | First index where `nums[i] >= target` |
| Upper bound | First index where `nums[i] > target` |

Both are **first-true binary searches**.

### 3.4 Why use a half-open interval `[left, right)`?

For boundary search, it is convenient to use:

```python
left = 0
right = len(nums)
```

The interval includes `left` but excludes `right`.

This allows `right = len(nums)` to represent the boundary after the final element. That is useful when the target is larger than every array value.

The loop is:

```python
while left < right:
```

At each step:

- If the condition is true at `mid`, the first true position is at `mid` or to its left: `right = mid`.
- If the condition is false at `mid`, the first true position must be to its right: `left = mid + 1`.

Notice that we do **not** use `mid - 1`. We are keeping a boundary, not searching for an exact value.

### 3.5 Lower bound walkthrough

```text
arr = [1, 3, 3, 3, 5, 7]
target = 3
```

Search condition:

```python
arr[mid] >= target
```

| Iteration | `left` | `right` | `mid` | `arr[mid]` | Is `>= 3`? | Update |
|---:|---:|---:|---:|---:|---|---|
| 1 | 0 | 6 | 3 | 3 | True | `right = 3` |
| 2 | 0 | 3 | 1 | 3 | True | `right = 1` |
| 3 | 0 | 1 | 0 | 1 | False | `left = 1` |

Now `left == right == 1`.

Lower bound:

\[
\boxed{1}
\]

### 3.6 Python implementation — lower bound

```python
def lower_bound(nums: list[int], target: int) -> int:
    left, right = 0, len(nums)

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] >= target:
            right = mid
        else:
            left = mid + 1

    return left
```

The returned index can be `len(nums)` when every element is smaller than the target.

### 3.7 Upper bound

The only change is the condition:

- Lower bound: `nums[mid] >= target`
- Upper bound: `nums[mid] > target`

```python
def upper_bound(nums: list[int], target: int) -> int:
    left, right = 0, len(nums)

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] > target:
            right = mid
        else:
            left = mid + 1

    return left
```

### 3.8 Count occurrences

All occurrences of a target occupy the range:

```text
[lower_bound(target), upper_bound(target))
```

Therefore:

\[
\boxed{
count(target)=upperBound(target)-lowerBound(target)
}
\]

For the example:

```text
lower_bound(3) = 1
upper_bound(3) = 4

count = 4 - 1 = 3
```

### 3.9 First and last occurrence

```python
def first_last_position(nums: list[int], target: int) -> tuple[int, int]:
    first = lower_bound(nums, target)

    if first == len(nums) or nums[first] != target:
        return -1, -1

    last = upper_bound(nums, target) - 1
    return first, last
```

Why subtract `1` from upper bound?

Upper bound is the first position strictly greater than the target. The last occurrence is immediately before that position.

### 3.10 Floor and ceil

For a sorted array:

- **Ceil:** smallest value greater than or equal to target → value at lower bound, if it exists.
- **Floor:** largest value less than or equal to target → value just before upper bound, if it exists.

| Operation | Boundary idea |
|---|---|
| Ceil | `lower_bound(target)` |
| Floor | `upper_bound(target) - 1` |

Always check that the returned index is within array bounds.

### 3.11 The invariant

> The first true boundary always remains inside the current half-open interval `[left, right]`.

At termination, `left == right`, so the interval has collapsed to the first true position (or `n` if no true position exists).

### 3.12 Complexity

- **Time:** \(O(\log n)\)
- **Extra space:** \(O(1)\)

### 3.13 The important difference: exact search vs boundary search

| Classic Binary Search | Lower / Upper Bound |
|---|---|
| Finds any exact occurrence | Finds a specific boundary |
| Stops when equality is found | Does not stop on a match |
| Closed interval `[left, right]` | Commonly half-open `[left, right)` |
| `left <= right` | `left < right` |
| On equality, return | On condition true, preserve `mid` as a boundary candidate |

**Remember:** Lower and upper bound are not “classic binary search with a small tweak.” They solve a different question: find the first position where a monotonic condition becomes true.

---

## 4. Pattern: Binary Search in a Rotated Sorted Array

### 4.1 Understand the problem

A sorted array is rotated at some pivot.

Example:

```text
Original:
[1, 2, 4, 5, 6, 7, 9]

Rotated:
[6, 7, 9, 1, 2, 4, 5]
```

The entire array is no longer sorted, so classic binary search cannot be applied directly.

But there is still useful structure:

> At every midpoint, at least one of the two halves is sorted (assuming distinct values).

That lets us decide which half may contain the target.

### 4.2 Find the sorted half

Consider:

```text
arr = [6, 7, 9, 1, 2, 4, 5]
```

At `mid = 3`:

```text
left half:  [6, 7, 9]
right half: [1, 2, 4, 5]
```

The right half is sorted.

If the target lies inside the value range of that sorted half, search there. Otherwise, search the other half.

### 4.3 How do we identify the sorted half?

For a rotated sorted array with distinct values:

- If `nums[left] <= nums[mid]`, the left half is sorted.
- Otherwise, the right half is sorted.

Why?

The rotation creates one break in ascending order. The midpoint cannot make both halves unsorted at the same time.

### 4.4 How do we know whether the target is inside the sorted half?

Suppose the left half is sorted:

```text
[6, 7, 9]
```

The target is inside it only when:

\[
nums[left]\leq target<nums[mid]
\]

If that is true, keep the left half. Otherwise, the target must be in the other half.

If the right half is sorted:

\[
nums[mid]<target\leq nums[right]
\]

If true, keep the right half. Otherwise, keep the left.

### 4.5 Walkthrough

```text
arr = [6, 7, 9, 1, 2, 4, 5]
target = 4
```

| Iteration | `left` | `right` | `mid` | `arr[mid]` | Sorted half / decision |
|---:|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 3 | 1 | Right half `[1, 2, 4, 5]` is sorted; target 4 is inside it → `left = 4` |
| 2 | 4 | 6 | 5 | 4 | Target found at index 5 |

### 4.6 Python implementation — distinct values

```python
def search_rotated(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return mid

        # Left half is sorted.
        if nums[left] <= nums[mid]:
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1

        # Right half is sorted.
        else:
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1

    return -1
```

### 4.7 What if duplicates are allowed?

Duplicates can make it impossible to identify which half is sorted by comparing only the endpoints.

Example:

```text
[3, 1, 3, 3, 3]
```

If:

```python
nums[left] == nums[mid] == nums[right]
```

we cannot determine which half is sorted from those values.

A safe adjustment is to shrink both ends:

```python
left += 1
right -= 1
```

This may degrade the worst-case time complexity to \(O(n)\), because many equal values can prevent us from eliminating half the search space.

### 4.8 Find minimum in a rotated sorted array

A related problem asks for the minimum value.

The key observation:

- If `nums[mid] > nums[right]`, the minimum must be to the right of `mid`.
- Otherwise, the minimum is at `mid` or to its left.

```python
def find_min_rotated(nums: list[int]) -> int:
    if not nums:
        raise ValueError("Array must not be empty")

    left, right = 0, len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] > nums[right]:
            left = mid + 1
        else:
            right = mid

    return nums[left]
```

The loop uses `left < right` because we are narrowing the interval until one candidate remains. We use `right = mid` because `mid` may itself be the minimum.

### 4.9 Find the rotation count

For a rotated strictly increasing array, the index of the minimum element is the number of right rotations.

For example:

```text
[6, 7, 9, 1, 2, 4, 5]
```

The minimum `1` is at index `3`, so the array was rotated three positions to the right.

### 4.10 Complexity

For distinct values:

- **Time:** \(O(\log n)\)
- **Extra space:** \(O(1)\)

With duplicates, worst-case time may become \(O(n)\).

### 4.11 The invariant

> At every iteration, the target (if present) remains inside the current search interval. At least one half is sorted when values are distinct.

**Remember:** First identify the sorted half. Then use its value range to decide whether the target belongs there.

---

## 5. Pattern: Binary Search on Answer

### 5.1 Understand the problem

Sometimes the array is not sorted, but the answer itself lies inside a numeric range.

Examples:

- Minimum eating speed.
- Minimum shipping capacity.
- Allocate books while minimising the maximum pages per student.
- Aggressive Cows while maximising the minimum distance.
- Split Array Largest Sum.

Instead of searching for a value in the input array, we search for the optimal answer.

### 5.2 The key question

Ask:

> If I guess an answer `x`, can I write a function that tells me whether `x` is feasible?

Call it:

```python
can_achieve(x)
```

Then ask:

> If `x` is feasible, are larger or smaller values also feasible?

If feasibility changes in only one direction, it is monotonic, and binary search can find the boundary.

### 5.3 Two common monotonic shapes

**Find the minimum feasible answer:**

```text
Answer:       1  2  3  4  5  6  7  8
Feasible:     F  F  F  T  T  T  T  T
                     ↑
                first True
```

- Too small → infeasible.
- Large enough → feasible.
- We need the first `True`.

**Find the maximum feasible answer:**

```text
Answer:       1  2  3  4  5  6  7  8
Feasible:     T  T  T  T  F  F  F  F
                        ↑
                 last True
```

- Small enough → feasible.
- Too large → infeasible.
- We need the last `True`.

### 5.4 Example: Koko Eating Bananas

Problem:

```text
piles = [3, 6, 7, 11]
h = 8 hours
```

Koko eats at a fixed speed `k` bananas per hour.

For each pile:

- If the pile contains 11 bananas and speed is 4, she needs 3 hours.
- A partially eaten pile still consumes a full hour.

Hours for one pile:

\[
\left\lceil\frac{pile}{k}\right\rceil
\]

Total hours:

\[
hours(k)=\sum_{pile\in piles}\left\lceil\frac{pile}{k}\right\rceil
\]

We need the **minimum speed** for which total hours are at most `h`.

### 5.5 Why is feasibility monotonic?

Suppose speed `k = 4` is feasible.

Then speed `5`, `6`, and larger speeds are also feasible, because eating faster cannot increase the number of hours required.

So the answer space looks like:

```text
Speed:       1  2  3  4  5  6  7  8  9  10 11
Feasible:    F  F  F  T  T  T  T  T  T   T  T
                      ↑
                 minimum speed
```

We are searching for the first feasible speed.

### 5.6 Define the answer range

Minimum possible speed:

```text
1
```

Maximum useful speed:

```text
max(piles)
```

Why is `max(piles)` sufficient? At that speed, the largest pile can be finished in one hour, so every non-empty pile takes one hour.

```python
left = 1
right = max(piles)
```

### 5.7 Build the feasibility function

For a guessed speed `k`, calculate the required hours.

Instead of using floating-point `ceil`, use integer arithmetic:

\[
\left\lceil\frac{x}{k}\right\rceil
=
\frac{x+k-1}{k}\text{ using integer division}
\]

In Python:

```python
hours = (pile + k - 1) // k
```

The speed is feasible when:

```python
total_hours <= h
```

### 5.8 Walkthrough

```text
piles = [3, 6, 7, 11]
h = 8
search speed = [1..11]
```

| Speed | Hours required | Feasible? | Decision |
|---:|---:|---|---|
| 6 | 1 + 1 + 2 + 2 = 6 | Yes | Try smaller speed |
| 3 | 1 + 2 + 3 + 4 = 10 | No | Need faster speed |
| 5 | 1 + 2 + 2 + 3 = 8 | Yes | Try smaller speed |
| 4 | 1 + 2 + 2 + 3 = 8 | Yes | Try smaller speed |
| — | — | — | Minimum feasible speed = 4 |

### 5.9 Python implementation

```python
def min_eating_speed(piles: list[int], h: int) -> int:
    def can_finish(speed: int) -> bool:
        hours = 0

        for pile in piles:
            hours += (pile + speed - 1) // speed

            if hours > h:
                return False

        return True

    left = 1
    right = max(piles)

    while left < right:
        mid = left + (right - left) // 2

        if can_finish(mid):
            right = mid
        else:
            left = mid + 1

    return left
```

### 5.10 Why does this use `right = mid` when feasible?

We need the **minimum feasible speed**.

If `mid` is feasible, the answer could be `mid` or something smaller. We must keep `mid` as a candidate:

```python
right = mid
```

If `mid` is infeasible, all smaller speeds are also infeasible. We can discard them:

```python
left = mid + 1
```

At termination, `left == right`, which is the first feasible value.

### 5.11 Example: Ship Packages Within D Days

We need the minimum ship capacity that can transport all packages within `days`.

Search range:

- Minimum capacity = largest single package.
- Maximum capacity = sum of all package weights.

Feasibility check:

- Scan packages in order.
- Add each package to the current day's load if it fits.
- Otherwise, start a new day.
- Capacity is feasible if required days are at most the allowed number.

This creates the same first-true pattern:

```text
Capacity:     too small ... feasible ... larger
Feasible:          F F F T T T T T
```

### 5.12 Maximise the minimum: Aggressive Cows

Not every answer-space problem searches for first `True`.

Suppose we place cows in stalls and want to maximise the minimum distance between any two cows.

For a guessed distance `d`:

- Check whether we can place all cows with at least distance `d` between them.
- If distance `d` is feasible, smaller distances are also feasible.
- If `d` is infeasible, larger distances are also infeasible.

Feasibility shape:

```text
Distance:    1  2  3  4  5  6  7
Feasible:    T  T  T  T  F  F  F
                        ↑
                   last True
```

We need the **last feasible distance**.

A common implementation uses an upper midpoint to avoid getting stuck:

```python
while left < right:
    mid = left + (right - left + 1) // 2

    if can_place(mid):
        left = mid
    else:
        right = mid - 1
```

Why add `1` before dividing? When `left` and `right` are adjacent, the upper midpoint is `right`. If it is feasible, setting `left = mid` makes progress.

### 5.13 Minimum feasible vs maximum feasible

| Search goal | Feasibility shape | If `mid` is feasible | If `mid` is infeasible |
|---|---|---|---|
| Minimum feasible | `F F F T T T` | `right = mid` | `left = mid + 1` |
| Maximum feasible | `T T T F F F` | `left = mid` with upper midpoint | `right = mid - 1` |

### 5.14 How to recognise Binary Search on Answer

Look for problem wording such as:

- Minimise the maximum.
- Maximise the minimum.
- Smallest capacity such that…
- Minimum speed to finish within…
- Maximum distance that can be maintained.
- Split / allocate / distribute under a limit.

The wording is a clue, not proof. You still need a monotonic feasibility function.

### 5.15 Complexity

If the answer range has size `R` and one feasibility check costs `C`:

\[
\boxed{O(C\log R)}
\]

The complexity is based on the number of candidate answers, not necessarily the length of the input array.

### 5.16 The invariant

For minimum feasible search:

> The answer remains inside `[left, right]`, and values below `left` are known to be infeasible while values at or above the feasible boundary are candidates.

For maximum feasible search, the roles reverse.

**Remember:** First derive `canAchieve(x)`. Then prove whether feasibility changes from false to true or true to false. Only then write the binary search.

---

## 6. Pattern: Peak Element

### 6.1 Understand the problem

A peak element is greater than its neighbouring elements.

For an interior index `i`:

\[
nums[i]>nums[i-1]
\quad\text{and}\quad
nums[i]>nums[i+1]
\]

For a boundary element, the missing neighbour can be treated as negative infinity.

Example:

```text
nums = [1, 3, 5, 4, 2]
```

The peak is `5` at index `2`.

The surprising part:

> The array does not need to be sorted for binary search to find a peak.

### 6.2 Why can we use binary search without a sorted array?

We use the local slope around `mid`.

Compare:

```python
nums[mid] and nums[mid + 1]
```

There are two cases.

**Case 1: The array is rising at `mid`**

\[
nums[mid]<nums[mid+1]
\]

The next element is higher. Moving right follows an uphill direction. Continuing in that direction must eventually reach a peak, because the array is finite and either:

- The slope eventually turns downward, creating a peak.
- We reach the right boundary, which is a peak under the boundary convention.

So we can discard the left side through `mid`:

```python
left = mid + 1
```

**Case 2: The array is falling at `mid`**

\[
nums[mid]>nums[mid+1]
\]

A peak must exist at `mid` or somewhere to its left. Keep `mid`:

```python
right = mid
```

### 6.3 Visual intuition

```text
nums = [1, 3, 5, 4, 2]

                5  ← peak
              /   \
            3       4
          /           \
         1              2
```

At a rising slope, move right. At a falling slope, keep the left side including `mid`.

### 6.4 Walkthrough

| Iteration | `left` | `right` | `mid` | Compare | Decision |
|---:|---:|---:|---:|---|---|
| 1 | 0 | 4 | 2 | 5 > 4 | Peak at `mid` or left → `right = 2` |
| 2 | 0 | 2 | 1 | 3 < 5 | Peak must be right → `left = 2` |
| 3 | 2 | 2 | — | One index remains | Peak at index 2 |

### 6.5 Python implementation

```python
def find_peak_element(nums: list[int]) -> int:
    left, right = 0, len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] > nums[mid + 1]:
            right = mid
        else:
            left = mid + 1

    return left
```

The function returns an index. The peak value is `nums[index]`.

### 6.6 Why `while left < right`?

We compare `nums[mid]` with `nums[mid + 1]`, so `mid` must always be less than `right`.

Using `left < right` guarantees that `mid + 1` is a valid index.

The updates also preserve a possible peak:

- `right = mid` keeps `mid`.
- `left = mid + 1` discards `mid` and everything before it.

The interval shrinks until one index remains.

### 6.7 Do we always find the global maximum?

No. The question asks for **a local peak**, not necessarily the global maximum.

An array can contain multiple peaks. The algorithm is allowed to return any one of them.

### 6.8 Complexity

- **Time:** \(O(\log n)\)
- **Extra space:** \(O(1)\)

### 6.9 The invariant

> The current interval always contains at least one peak.

The slope tells us which half is guaranteed to contain a peak.

**Remember:** For peak search, do not ask whether the array is sorted. Ask whether the slope is rising or falling at the midpoint.

---

## 7. Pattern: Binary Search in a 2D Matrix

### 7.1 First clarify what “sorted matrix” means

There are two different matrix properties, and they require different algorithms.

**Type A — Fully sorted in row-major order**

- Each row is sorted.
- The first element of a row is greater than the last element of the previous row.

Example:

```text
1   3   5
7   9  11
13 15  17
```

If we read row by row, the entire matrix is one sorted sequence.

**Type B — Rows and columns are independently sorted**

- Each row is sorted left to right.
- Each column is sorted top to bottom.
- But the first value of a row is not necessarily greater than the last value of the previous row.

Example:

```text
1  4  7
2  5  8
3  6  9
```

This is not globally sorted in row-major order:

```text
1, 4, 7, 2, 5, 8, ...
```

Do not use the same algorithm for both.

---

### 7.2 Type A: Fully sorted matrix — treat it as a 1D array

#### Build the intuition

For an `m × n` matrix, there are `m * n` elements.

Because the matrix is globally sorted row by row, we can pretend they form a single sorted array.

Instead of converting the matrix into a new array, map a one-dimensional index back to row and column.

For a virtual 1D index `mid`:

\[
row=mid//cols
\]

\[
col=mid\%cols
\]

Then the matrix value is:

```python
matrix[row][col]
```

### 7.3 Walkthrough

```text
matrix =
[
  [1,  3,  5],
  [7,  9, 11],
  [13, 15, 17]
]

target = 9
cols = 3
```

There are 9 virtual positions, indexed `0..8`.

| Virtual index | Row | Column | Value |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 3 |
| 2 | 0 | 2 | 5 |
| 3 | 1 | 0 | 7 |
| 4 | 1 | 1 | 9 |
| 5 | 1 | 2 | 11 |
| 6 | 2 | 0 | 13 |
| 7 | 2 | 1 | 15 |
| 8 | 2 | 2 | 17 |

Binary search checks virtual index `4`:

\[
row=4//3=1
\]

\[
col=4\%3=1
\]

So:

```python
matrix[1][1] == 9
```

Found.

### 7.4 Python implementation — fully sorted matrix

```python
def search_matrix(matrix: list[list[int]], target: int) -> bool:
    if not matrix or not matrix[0]:
        return False

    rows = len(matrix)
    cols = len(matrix[0])

    left = 0
    right = rows * cols - 1

    while left <= right:
        mid = left + (right - left) // 2

        row = mid // cols
        col = mid % cols

        value = matrix[row][col]

        if value == target:
            return True
        elif value < target:
            left = mid + 1
        else:
            right = mid - 1

    return False
```

Complexity:

\[
O(\log(mn))
\]

Extra space:

\[
O(1)
\]

---

### 7.5 Type B: Rows and columns sorted — staircase search

This is not ordinary binary search over a single sorted sequence. It is a **monotonic staircase search** that eliminates a row or column at each step.

Start at the top-right corner.

Why?

At the top-right cell:

- Everything to the left is smaller.
- Everything below is larger.

Therefore:

- If current value is too large, move left.
- If current value is too small, move down.

Example:

```text
1  4  7
2  5  8
3  6  9

target = 5
```

| Position | Value | Comparison | Move |
|---|---:|---|---|
| `(0, 2)` | 7 | Too large | Left |
| `(0, 1)` | 4 | Too small | Down |
| `(1, 1)` | 5 | Equal | Found |

### 7.6 Python implementation — row and column sorted

```python
def search_row_col_sorted(matrix: list[list[int]], target: int) -> bool:
    if not matrix or not matrix[0]:
        return False

    rows = len(matrix)
    cols = len(matrix[0])

    row = 0
    col = cols - 1

    while row < rows and col >= 0:
        value = matrix[row][col]

        if value == target:
            return True

        elif value > target:
            col -= 1

        else:
            row += 1

    return False
```

At every step, one full row or column is eliminated.

- **Time:** \(O(m+n)\)
- **Extra space:** \(O(1)\)

### 7.7 Compare the two matrix types

| Property | Fully row-major sorted | Rows and columns sorted |
|---|---|---|
| Entire matrix is one sorted sequence? | Yes | Not necessarily |
| Technique | 1D binary search mapping | Top-right staircase |
| Time | \(O(\log(mn))\) | \(O(m+n)\) |
| Coordinates | `row = mid // cols`, `col = mid % cols` | Move row/column pointers |
| Main clue | First element of each row follows previous row's last | Each row and each column sorted independently |

**Remember:** Before searching a matrix, clarify which sorted property is guaranteed. Fully sorted row-major and row/column sorted are different problems.

---

# Part III — Important binary-search variations

## 8. Other problems that use the same reasoning

The original notes include several problems that are not separate core patterns here, but are useful extensions of the same binary-search methodology.

| Problem | Related pattern | What is being searched? |
|---|---|---|
| Single Element in a Sorted Array | Index-parity binary search | The side where pair alignment breaks |
| Kth Missing Positive Number | Binary Search on Answer / boundary | First index where missing-count reaches K |
| Median of Two Sorted Arrays | Advanced partition binary search | A partition point, not a value |
| Aggressive Cows | Binary Search on Answer | Maximum feasible minimum distance |
| Book Allocation | Binary Search on Answer | Minimum feasible maximum pages |
| Painter's Partition | Binary Search on Answer | Minimum feasible maximum workload |
| Split Array Largest Sum | Binary Search on Answer | Minimum feasible largest subarray sum |
| 2D Peak Element | 2D binary-search variation | A column containing a peak |

### 8.1 Single Element in a Sorted Array — parity insight

In a sorted array where every element appears twice except one:

- Before the single element, pairs begin at even indices.
- After the single element, this alignment shifts.

Binary search can check whether `mid` is aligned with its pair and determine which side contains the single element.

The monotonic property is not the values themselves; it is the **pair-index alignment**.

### 8.2 Kth Missing Positive Number — count boundary

For a sorted positive array, at index `i`, the number of missing positive integers before `arr[i]` is:

\[
missing(i)=arr[i]-(i+1)
\]

This count is non-decreasing as `i` moves right.

We can binary search for the first index where the number of missing values is at least `k`.

This is another first-true boundary search over a monotonic function.

### 8.3 Median of Two Sorted Arrays — advanced partition

This problem binary-searches a partition position in one array.

The goal is to split both arrays so that:

- The left partition contains half the total elements (or one extra).
- Every value in the left partition is less than or equal to every value in the right partition.

The median can then be determined from the boundary values.

This is an advanced variation; its core idea is still preserving a valid partition while binary-searching a monotonic boundary.

---

# Part IV — Choosing the right binary search

## 9. Classic vs Boundary vs Answer Search

| Pattern | Search space | Question | Typical loop |
|---|---|---|---|
| Classic Binary Search | Sorted indices | Is the target at `mid`? | `left <= right` |
| Lower Bound | Sorted indices | Where is the first `>= target`? | `left < right` |
| Upper Bound | Sorted indices | Where is the first `> target`? | `left < right` |
| Rotated Array | Sorted-but-rotated indices | Which half is sorted, and where can target be? | `left <= right` |
| Binary Search on Answer | Numeric answer range | Is this guessed answer feasible? | Depends on first/last boundary |
| Peak Element | Index range | Which direction contains a peak? | `left < right` |
| 2D Fully Sorted | Virtual flattened indices | Where is the target in row-major order? | `left <= right` |
| 2D Row/Column Sorted | Matrix staircase | Which row or column can be eliminated? | Not standard binary search |

## 10. The most important boundary distinction

Many binary-search bugs come from mixing two different interval styles.

### Closed interval: `[left, right]`

Used in classic exact search.

```python
left = 0
right = n - 1

while left <= right:
    mid = left + (right - left) // 2

    if nums[mid] == target:
        return mid
    elif nums[mid] < target:
        left = mid + 1
    else:
        right = mid - 1
```

When the target is not found, the interval becomes empty when `left > right`.

### Half-open interval: `[left, right)`

Often used for lower and upper bound.

```python
left = 0
right = n

while left < right:
    mid = left + (right - left) // 2

    if condition(mid):
        right = mid
    else:
        left = mid + 1
```

When the boundary is found, `left == right`.

### Why does boundary search keep `mid`?

In lower bound, when `condition(mid)` is true, `mid` may be the first true position.

So we cannot discard it:

```python
right = mid
```

In classic search, when `nums[mid]` is not equal to the target, `mid` cannot be the answer:

```python
right = mid - 1
# or
left = mid + 1
```

This is the reasoning behind the different updates.

---

## 11. Common mistakes and how to reason through them

| Mistake | Why it happens | Correct reasoning |
|---|---|---|
| Using `left < right` for every problem | Loop templates are memorised without interval meaning | Decide whether the interval is closed or half-open |
| Using `left = mid` with lower midpoint | Can fail to make progress when `mid == left` | Use `left = mid + 1` for first-true false branch; use upper midpoint for last-true search |
| Returning immediately on equality in lower bound | Confuses exact search with boundary search | A match is only a candidate; keep searching for the first boundary |
| Using binary search on unsorted data | Assumes all binary search needs a sorted array | A different monotonic property must justify elimination |
| Ignoring duplicates in rotated arrays | Equal endpoints may hide which half is sorted | Shrink both ends when values give no direction |
| Mixing up `>=` and `>` | Lower and upper bound sound similar | Lower is first `>=`; upper is first `>` |
| Searching the wrong answer range | Feasibility is correct but bounds exclude the answer | Prove minimum and maximum possible answers before coding |
| Wrong feasibility direction | Confuses minimum-feasible and maximum-feasible | Draw the `False → True` or `True → False` array first |
| Using row-major binary search on a staircase matrix | Assumes the whole matrix is globally sorted | Clarify the matrix's exact sorted property |
| Accessing `mid + 1` when `mid == right` | Wrong interval condition | Peak search uses `left < right` |

### 11.1 A five-question check before coding

1. What exactly am I searching: value, first/last boundary, peak, or answer?
2. What is the search interval and does it include `right`?
3. What monotonic property lets me discard one side?
4. If the condition is true at `mid`, should I keep `mid` or discard it?
5. What condition makes the loop terminate with the correct answer?

If you can answer these five questions, the code usually becomes straightforward.

---

# Part V — Pattern navigation and practice

## 12. Decision flowchart

```mermaid
flowchart TD
    A([Binary Search Problem]) --> B{What is the search space?}

    B -->|Sorted array| C{What do you need?}
    C -->|Exact value| D[Classic Binary Search]
    C -->|First / last / insertion boundary| E[Lower / Upper Bound]
    C -->|Sorted but rotated| F[Rotated Array Search]
    C -->|Peak / local maximum| G[Peak Element Search]
    C -->|2D matrix| H{Which sorted property?}

    H -->|Fully row-major sorted| I[Flatten virtually and binary search]
    H -->|Rows and columns sorted| J[Top-right staircase search]

    B -->|Numeric answer range| K{Can you define a monotonic feasibility check?}
    K -->|Yes| L{Find minimum or maximum?}
    L -->|Minimum feasible| M[First True: F F F T T T]
    L -->|Maximum feasible| N[Last True: T T T F F F]
    K -->|No| O[Binary search may not apply]

    B -->|Unsorted index range| P{Does a monotonic property exist?}
    P -->|Yes| Q[Identify what each side guarantees]
    P -->|No| O
```

---

## 13. Suggested practice order

Build the concepts in this order. Each step introduces one new reason for eliminating part of the search space.

| Order | Pattern | Suggested starting problem |
|---:|---|---|
| 1 | Classic Binary Search | Binary Search |
| 2 | Lower Bound | Search Insert Position |
| 3 | Upper Bound / occurrence range | Find First and Last Position of Element |
| 4 | Rotated Array | Search in Rotated Sorted Array |
| 5 | Rotated Minimum | Find Minimum in Rotated Sorted Array |
| 6 | Binary Search on Answer | Koko Eating Bananas |
| 7 | Binary Search on Answer | Capacity to Ship Packages Within D Days |
| 8 | Maximum Feasible Answer | Aggressive Cows |
| 9 | Peak Element | Find Peak Element |
| 10 | Fully Sorted 2D Matrix | Search a 2D Matrix |
| 11 | Row/Column Sorted Matrix | Search a 2D Matrix II |
| 12 | Index-Parity Variation | Single Element in a Sorted Array |
| 13 | Missing-Count Boundary | Kth Missing Positive Number |
| 14 | Advanced Partition | Median of Two Sorted Arrays |

> **The objective is not to memorise fourteen binary-search solutions.** It is to understand what makes a search space monotonic, preserve the correct boundary, and prove that every discarded region cannot contain the answer.
