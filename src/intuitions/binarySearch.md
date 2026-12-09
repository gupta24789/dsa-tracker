# Binary Search — Detailed Intuition Notes
## One consistent convention: inclusive interval and `while left <= right`

> **Learning goal:** Understand binary search as a way to eliminate impossible parts of a search space. Use one consistent interval convention throughout these notes: `left` and `right` are both valid candidates, and every binary-search loop uses `while left <= right`.
>
> **Core idea:** When a midpoint is a possible answer, save it in `ans` before moving past it. This lets us use the same inclusive-interval loop for exact search, first/last boundaries, answer-space search, and other variations.

---

# How to use these notes

Every pattern follows this learning path:

1. Understand what the problem is asking.
2. Define the search space.
3. Identify the monotonic property or structure that allows elimination.
4. Understand what the midpoint tells us.
5. Update the boundaries without losing a possible answer.
6. Dry-run the algorithm.
7. State the invariant.
8. Implement with Python.
9. Analyse time and space complexity.
10. Connect the pattern to related problems.

The most important habit is to explain **why the discarded region cannot contain the answer**.

---

# Part I — The common binary-search foundation

## 1. What is Binary Search?

Think about finding a word in a dictionary.

You do not read every page from the beginning. You open a page near the middle:

- If the word you need comes later, discard the earlier pages.
- If it comes earlier, discard the later pages.
- Repeat until you find the word or there are no pages left to inspect.

Binary search applies the same idea to an ordered search space.

### 1.1 Linear search vs binary search

Suppose:

```text
nums = [1, 2, 3, 4, 5, 6, 7, 8]
target = 7
```

**Linear search** checks elements one by one:

```text
1 → no
2 → no
3 → no
4 → no
5 → no
6 → no
7 → found
```

**Binary search** repeatedly removes approximately half of the candidates:

```text
[1, 2, 3, 4, 5, 6, 7, 8]
          mid = 4
          4 < 7 → keep the right side

[5, 6, 7, 8]
      mid = 6
      6 < 7 → keep the right side

[7, 8]
  mid = 7 → found
```

| Approach | What one comparison eliminates | Time |
|---|---|---:|
| Linear search | Usually one candidate | \(O(n)\) |
| Binary search | Approximately half the candidates | \(O(\log n)\) |

### 1.2 The real requirement: a way to eliminate a half

A sorted array is the most familiar binary-search example, but binary search is not limited to sorted arrays.

The search space might be:

- Indices of a sorted array.
- A numeric answer range, such as a speed or capacity.
- A range of indices where a condition changes in one direction.
- A rotated sorted array with useful sorted structure.
- A partition position in two sorted arrays.

Ask this question:

> After checking the middle, can I prove that the answer cannot be in one of the two halves?

If the answer is yes, binary search may apply.

### 1.3 Monotonicity

A condition is monotonic when it changes in one direction and does not change back.

For example, in a sorted array:

```text
nums:       1   3   3   3   5   7
nums[i]>=3: F   T   T   T   T   T
                ↑
             first True
```

For a minimum feasible speed:

```text
Speed:       1   2   3   4   5   6   7
Feasible:    F   F   F   T   T   T   T
                        ↑
                  first feasible
```

The values or answers are different, but the searchable structure is similar: all the false values are on one side, and all the true values are on the other.

### 1.4 Why is the time complexity \(O(\log n)\)?

Each iteration approximately halves the search space:

\[
n,\quad \frac n2,\quad \frac n4,\quad \frac n8,\dots
\]

After \(t\) iterations:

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

## 2. Our standard coding pattern

From now on, use the same two-line structure for every binary-search solution:

```python
left, right = 0, len(nums) - 1

while left <= right:
    mid = left + (right - left) // 2
```

For a search over indices in `nums`, write the initialization exactly this way:

```python
left, right = 0, len(nums) - 1
```

Then always use:

`while left <= right:`

The interval is closed / inclusive:

\[
[left,\ right]
\]

Both `left` and `right` are valid candidates. When `left == right`, one candidate remains and must still be checked. The search is complete only when `left > right`.

### 2.1 One important clarification: bounds depend on the search space

The **loop structure stays the same**, but the initial values must describe the candidates we are actually searching.

| What are we searching? | Initialization |
|---|---|
| Index in `nums` | `left, right = 0, len(nums) - 1` |
| Virtual flattened index in a matrix | `left, right = 0, rows * cols - 1` |
| Column index in a matrix | `left, right = 0, cols - 1` |
| Numeric answer such as speed | `left, right = minimum_speed, maximum_speed` |
| Numeric answer such as capacity | `left, right = minimum_capacity, maximum_capacity` |

Do not use `len(nums) - 1` for a numeric answer range just to make the code look identical. For example, Koko's answer is an eating speed, not an index into `piles`. Its bounds must be speeds, such as `1` through `max(piles)`.

So the rule is:

> **Same `while left <= right` pattern every time. Use `0` and `len(nums) - 1` whenever the search space is the indices of `nums`; otherwise, initialise the endpoints from the actual answer space.**


### 2.2 Why must the condition be `left <= right`?

Consider:

```text
nums = [10, 20, 30, 40, 50]
left = 2
right = 2
```

There is still one candidate:

```text
             30
              ↑
          left, right
```

The algorithm must inspect it. That is why equality is included:

`while left <= right:`

The search is finished only when:

```python
left > right
```

At that point, the inclusive interval is empty.

### 2.3 Three templates that cover most binary-search problems

We use the same loop condition in all three templates. The difference is what we are trying to find.

#### Template A — Find an exact value

Use this when the question asks whether a target exists.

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

When the midpoint is not the target, it can be discarded.

#### Template B — Find the first position where a condition is true

Use this for lower bound, first occurrence, minimum feasible answer, and similar problems.

```python
def first_true(n: int, condition) -> int:
    left, right = 0, n - 1
    ans = n  # Sentinel: no valid index found yet

    while left <= right:
        mid = left + (right - left) // 2

        if condition(mid):
            ans = mid
            right = mid - 1
        else:
            left = mid + 1

    return ans
```

Why do we save `mid`?

When the condition is true, `mid` may be the first true position. We save it, then search the left side for an earlier valid position.

#### Template C — Find the last position where a condition is true

Use this for uppermost feasible values, maximum distance, and similar problems.

```python
def last_true(n: int, condition) -> int:
    left, right = 0, n - 1
    ans = -1  # Sentinel: no valid index found yet

    while left <= right:
        mid = left + (right - left) // 2

        if condition(mid):
            ans = mid
            left = mid + 1
        else:
            right = mid - 1

    return ans
```

Again, we save `mid` before moving past it.

### 2.4 Why does `ans` make the inclusive convention work?

Suppose the condition looks like this:

```text
Index:       0   1   2   3   4   5
Condition:   F   F   T   T   T   T
                    ↑
               first True
```

When we find a true midpoint, we know it is a valid candidate. But there may be an earlier true position.

So we:

1. Save the midpoint.
2. Move `right` to `mid - 1`.
3. Continue searching for an earlier true position.
4. Return the best saved candidate.

The same logic works in the opposite direction for the last true position.

### 2.5 The rules to remember

| Goal | When the condition succeeds | When it fails | Saved answer |
|---|---|---|---|
| Exact value | Return immediately | Discard the midpoint and wrong half | Not needed |
| First true | `ans = mid`, then `right = mid - 1` | `left = mid + 1` | Smallest valid index |
| Last true | `ans = mid`, then `left = mid + 1` | `right = mid - 1` | Largest valid index |

**Our convention:** Every binary-search implementation in these notes uses `while left <= right`. Boundary searches use `ans` so that a candidate is not lost when the interval moves past it.

---

# Part II — Core binary-search patterns

## 3. Pattern: Classic Binary Search

### 3.1 Understand the problem

Given a sorted array, find the index of a target value. If it does not exist, return `-1`.

Example:

```text
nums = [1, 3, 5, 7, 9, 11, 13]
target = 11
```

Because the array is sorted, if the middle value is smaller than the target, every value to its left is also too small.

That is why the left part can be discarded.

### 3.2 Brute-force approach

```python
def linear_search(nums: list[int], target: int) -> int:
    for i, num in enumerate(nums):
        if num == target:
            return i

    return -1
```

- Time: \(O(n)\)
- Extra space: \(O(1)\)

The sorted order gives us a way to eliminate multiple elements at once.

### 3.3 Define the search space

Use a closed interval:

```python
left, right = 0, len(nums) - 1
```

- `left`: first index still under consideration.
- `right`: last index still under consideration.

Invariant:

> If the target exists, its index must be inside `[left, right]`.

### 3.4 What does `mid` tell us?

\[
mid=left+\left\lfloor\frac{right-left}{2}\right\rfloor
\]

| Comparison | Meaning | Safe update |
|---|---|---|
| `nums[mid] == target` | Found the target | Return `mid` |
| `nums[mid] < target` | Target must be to the right | `left = mid + 1` |
| `nums[mid] > target` | Target must be to the left | `right = mid - 1` |

We use `mid + 1` and `mid - 1` because `mid` has already been checked and is not the target.

### 3.5 Dry run

```text
nums = [1, 3, 5, 7, 9, 11, 13]
target = 11
```

| Iteration | `left` | `right` | `mid` | `nums[mid]` | Decision |
|---:|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 3 | 7 | `7 < 11`, so `left = 4` |
| 2 | 4 | 6 | 5 | 11 | Found |

### 3.6 Python implementation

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

### 3.7 Why does this terminate?

Every unsuccessful comparison removes `mid` and at least one side of the interval:

- Move right: `left = mid + 1`.
- Move left: `right = mid - 1`.

Eventually `left > right`, meaning no candidates remain.

### 3.8 Complexity

- Time: \(O(\log n)\)
- Extra space: \(O(1)\)

### 3.9 Common mistakes

| Mistake | Why it is wrong |
|---|---|
| `left = mid` | Can leave the interval unchanged |
| `right = mid` | Can leave the interval unchanged |
| Forgetting to move past `mid` | Can cause an infinite loop |
| Using a loop that excludes the one-element interval | Can skip the final candidate |

---

## 4. Pattern: Lower Bound and Upper Bound

### 4.1 Understand the problem

Sometimes we do not want any occurrence of a target. We want a specific boundary.

For example:

```text
nums = [1, 3, 3, 3, 5, 7]
target = 3
```

Possible questions:

- Where does the target first appear?
- Where does the target stop appearing?
- Where should the target be inserted?
- How many times does the target occur?
- What is the floor or ceiling?

Classic binary search may return any matching `3`. Boundary search must find the correct position.

### 4.2 Lower bound

**Lower bound** is the first index where:

```python
nums[i] >= target
```

For target `3`:

```text
Value:       1   3   3   3   5   7
Condition:   F   T   T   T   T   T
                 ↑
             lower bound
```

### 4.3 Upper bound

**Upper bound** is the first index where:

```python
nums[i] > target
```

For target `3`:

```text
Value:       1   3   3   3   5   7
Condition:   F   F   F   F   T   T
                         ↑
                     upper bound
```

### 4.4 Lower bound using `while left <= right`

```python
def lower_bound(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1
    ans = len(nums)

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] >= target:
            ans = mid
            right = mid - 1
        else:
            left = mid + 1

    return ans
```

Why initialize `ans = len(nums)`?

If every element is smaller than the target, no array index satisfies the condition. Returning `len(nums)` represents the insertion position after the final element.

### 4.5 Lower-bound dry run

```text
nums = [1, 3, 3, 3, 5, 7]
target = 3
```

| Iteration | `left` | `right` | `mid` | Value | `>= target`? | Update |
|---:|---:|---:|---:|---:|---|---|
| 1 | 0 | 5 | 2 | 3 | Yes | Save 2; move `right = 1` |
| 2 | 0 | 1 | 0 | 1 | No | `left = 1` |
| 3 | 1 | 1 | 1 | 3 | Yes | Save 1; move `right = 0` |

Now `left = 1` and `right = 0`. The search is complete.

\[
\boxed{lower\_bound(3)=1}
\]

### 4.6 Upper bound using the same convention

Only the condition changes.

```python
def upper_bound(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1
    ans = len(nums)

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] > target:
            ans = mid
            right = mid - 1
        else:
            left = mid + 1

    return ans
```

For the example:

```text
lower_bound(3) = 1
upper_bound(3) = 4
```

### 4.7 Count occurrences

All occurrences of the target lie in:

```text
[lower_bound(target), upper_bound(target))
```

Therefore:

\[
\boxed{count(target)=upper\_bound(target)-lower\_bound(target)}
\]

For the example:

\[
4-1=3
\]

### 4.8 First and last occurrence

```python
def first_last_position(
    nums: list[int],
    target: int
) -> tuple[int, int]:
    first = lower_bound(nums, target)

    if first == len(nums) or nums[first] != target:
        return -1, -1

    last = upper_bound(nums, target) - 1
    return first, last
```

Why subtract one from upper bound?

Upper bound points to the first position strictly greater than the target. The last occurrence is the position immediately before it.

### 4.9 Search Insert Position

Search Insert Position asks for the first position where `nums[i] >= target`.

That is exactly lower bound:

```python
def search_insert(nums: list[int], target: int) -> int:
    return lower_bound(nums, target)
```

### 4.10 Floor and ceiling

For a sorted array:

- **Ceil:** smallest value greater than or equal to target.
- **Floor:** largest value less than or equal to target.

```python
def ceil_value(nums: list[int], target: int):
    idx = lower_bound(nums, target)

    if idx == len(nums):
        return None

    return nums[idx]


def floor_value(nums: list[int], target: int):
    idx = upper_bound(nums, target) - 1

    if idx < 0:
        return None

    return nums[idx]
```

### 4.11 Complexity

Each boundary search takes:

- Time: \(O(\log n)\)
- Extra space: \(O(1)\)

### 4.12 Remember the distinction

| Classic search | Boundary search |
|---|---|
| Finds an exact value | Finds a specific boundary |
| Returns as soon as equality is found | Continues after finding a valid candidate |
| Does not need an `ans` variable | Saves the best candidate in `ans` |
| Uses `left <= right` | Uses `left <= right` |

---

## 5. Pattern: Search in a Rotated Sorted Array

### 5.1 Understand the problem

A sorted array is rotated around a pivot.

```text
Original:
[1, 2, 4, 5, 6, 7, 9]

Rotated:
[6, 7, 9, 1, 2, 4, 5]
```

The entire array is no longer sorted, so ordinary binary search cannot be applied directly.

But there is still useful structure:

> With distinct values, at least one of the two halves around the midpoint is sorted.

### 5.2 Identify the sorted half

For:

```text
nums = [6, 7, 9, 1, 2, 4, 5]
```

At `mid = 3`:

```text
Left half:   [6, 7, 9]
Right half:  [1, 2, 4, 5]
```

The right half is sorted.

If the target lies within the value range of the sorted half, search there. Otherwise, search the other half.

### 5.3 How to identify the sorted half

For distinct values:

- If `nums[left] <= nums[mid]`, the left half is sorted.
- Otherwise, the right half is sorted.

If the left half is sorted, the target belongs there when:

\[
nums[left]\leq target<nums[mid]
\]

If the right half is sorted, the target belongs there when:

\[
nums[mid]<target\leq nums[right]
\]

### 5.4 Implementation for distinct values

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

### 5.5 Dry run

```text
nums = [6, 7, 9, 1, 2, 4, 5]
target = 4
```

| Iteration | `left` | `right` | `mid` | Value | Reason | Update |
|---:|---:|---:|---:|---:|---|---|
| 1 | 0 | 6 | 3 | 1 | Right side is sorted; 4 lies there | `left = 4` |
| 2 | 4 | 6 | 5 | 4 | Target found | Return 5 |

### 5.6 What if duplicates are allowed?

Duplicates can make it impossible to identify the sorted half.

Example:

```text
nums = [3, 1, 3, 3, 3]
```

When:

```python
nums[left] == nums[mid] == nums[right]
```

the endpoints do not reveal which half is sorted.

In this situation, safely remove the two equal endpoints:

```python
left += 1
right -= 1
```

### 5.7 Implementation with duplicates

```python
def search_rotated_with_duplicates(
    nums: list[int],
    target: int
) -> bool:
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return True

        # Cannot identify the sorted half.
        if nums[left] == nums[mid] == nums[right]:
            left += 1
            right -= 1
            continue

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

    return False
```

With many duplicates, the worst-case time can degrade to \(O(n)\), because an iteration may remove only one element from each side.

### 5.8 Complexity

- Distinct values: \(O(\log n)\) time.
- Duplicates: worst-case \(O(n)\) time.
- Extra space: \(O(1)\).

---

## 6. Pattern: Find Minimum in a Rotated Sorted Array

### 6.1 Understand the problem

Example:

```text
nums = [4, 5, 6, 7, 0, 1, 2]
```

The minimum is `0`.

The key observation is the relationship between the midpoint and the rightmost value.

- If `nums[mid] > nums[right]`, the minimum must be to the right of `mid`.
- If `nums[mid] <= nums[right]`, `mid` may be the minimum, or the minimum may be to its left.

### 6.2 Use an answer variable

When `nums[mid] <= nums[right]`, save `mid` as a candidate and continue searching left.

When `nums[mid] > nums[right]`, discard the left side through `mid`.

```python
def find_min_rotated(nums: list[int]) -> int:
    if not nums:
        raise ValueError("Array must not be empty")

    left, right = 0, len(nums) - 1
    ans = len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] > nums[right]:
            left = mid + 1
        else:
            ans = mid
            right = mid - 1

    return nums[ans]
```

This version assumes distinct values, as in the classic minimum-in-rotated-array problem.

### 6.3 Why save `mid`?

If `nums[mid] <= nums[right]`, the minimum could be at `mid`.

If we simply move `right = mid - 1`, we would discard that candidate. Saving its index first ensures it is not lost.

### 6.4 Rotation count

For a strictly increasing array rotated to the right, the index of the minimum is the number of right rotations.

```python
def rotation_count(nums: list[int]) -> int:
    if not nums:
        raise ValueError("Array must not be empty")

    left, right = 0, len(nums) - 1
    ans = len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] > nums[right]:
            left = mid + 1
        else:
            ans = mid
            right = mid - 1

    return ans
```

### 6.5 Complexity

- Time: \(O(\log n)\) for distinct values.
- Extra space: \(O(1)\).

### 6.6 Duplicates

When duplicates are permitted, equal values at `mid` and `right` may hide the rotation pivot. One safe approach is to shrink `right` by one when they are equal. This can degrade to \(O(n)\).

```python
def find_min_rotated_with_duplicates(nums: list[int]) -> int:
    if not nums:
        raise ValueError("Array must not be empty")

    left, right = 0, len(nums) - 1
    ans = float("inf")

    while left <= right:
        # If the remaining interval is sorted, its first value is smallest.
        if nums[left] < nums[right]:
            ans = min(ans, nums[left])
            break

        mid = left + (right - left) // 2

        if nums[mid] > nums[right]:
            left = mid + 1
        elif nums[mid] < nums[right]:
            ans = min(ans, nums[mid])
            right = mid - 1
        else:
            ans = min(ans, nums[mid])
            right -= 1

    return int(ans)
```

---

# Part III — Binary Search on Answer

## 7. Pattern: Binary Search on Answer

### 7.1 Understand the idea

Sometimes the input array is not sorted, but the answer lies inside a numeric range.

Examples:

- Minimum eating speed.
- Minimum shipping capacity.
- Minimum maximum pages per student.
- Maximum minimum distance between cows.
- Minimum possible largest subarray sum.

Instead of searching for a value in the input, we search for the optimal answer.

Ask:

> If I guess an answer `x`, can I write a function that tells me whether `x` is feasible?

For example:

```python
can_achieve(x)
```

Then ask:

> If `x` is feasible, are larger or smaller values also feasible?

If the answer is monotonic, binary search can locate the boundary.

### 7.2 Two monotonic patterns

**Find the minimum feasible answer:**

```text
Answer:       1   2   3   4   5   6   7
Feasible:     F   F   F   T   T   T   T
                          ↑
                    first True
```

When an answer is feasible, smaller answers may still be feasible, so save it and search left.

**Find the maximum feasible answer:**

```text
Answer:       1   2   3   4   5   6   7
Feasible:     T   T   T   T   F   F   F
                          ↑
                     last True
```

When an answer is feasible, larger answers may still be feasible, so save it and search right.

### 7.3 Generic template: minimum feasible answer

```python
def minimum_feasible_answer(low: int, high: int) -> int:
    ans = -1

    while low <= high:
        mid = low + (high - low) // 2

        if can_achieve(mid):
            ans = mid
            high = mid - 1
        else:
            low = mid + 1

    return ans
```

### 7.4 Generic template: maximum feasible answer

```python
def maximum_feasible_answer(low: int, high: int) -> int:
    ans = -1

    while low <= high:
        mid = low + (high - low) // 2

        if can_achieve(mid):
            ans = mid
            low = mid + 1
        else:
            high = mid - 1

    return ans
```

The variable names `low` and `high` play the same role as `left` and `right`. The important part is that both endpoints are included and the loop uses `<=`.

---

## 8. Example: Koko Eating Bananas

### 8.1 Understand the problem

```text
piles = [3, 6, 7, 11]
h = 8
```

Koko eats at a fixed speed `k` bananas per hour.

If a pile contains 11 bananas and the speed is 4, she needs 3 hours for that pile. A partially eaten pile still consumes a full hour.

Hours needed for one pile:

\[
\left\lceil\frac{pile}{k}\right\rceil
\]

Total hours:

\[
hours(k)=\sum_{pile\in piles}\left\lceil\frac{pile}{k}\right\rceil
\]

We need the minimum speed for which:

\[
hours(k)\leq h
\]

### 8.2 Why is feasibility monotonic?

If speed `k = 4` is feasible, speed 5, 6, and higher are also feasible.

Eating faster cannot increase the number of hours required.

```text
Speed:       1   2   3   4   5   6   7   8   9  10  11
Feasible:    F   F   F   T   T   T   T   T   T   T   T
                        ↑
                 minimum feasible speed
```

### 8.3 Define the answer range

- Minimum possible speed: `1`.
- Maximum useful speed: `max(piles)`.

At the maximum speed, each non-empty pile takes one hour.

```python
left = 1
right = max(piles)
```

### 8.4 Build the feasibility function

For a guessed speed `k`:

\[
\left\lceil\frac{x}{k}\right\rceil
=
\left\lfloor\frac{x+k-1}{k}\right\rfloor
\]

In Python:

```python
hours = (pile + k - 1) // k
```

The speed is feasible when total hours are at most `h`.

### 8.5 Dry run

```text
piles = [3, 6, 7, 11]
h = 8
search speed = [1..11]
```

| Speed | Hours required | Feasible? |
|---:|---:|---|
| 6 | 1 + 1 + 2 + 2 = 6 | Yes |
| 3 | 1 + 2 + 3 + 4 = 10 | No |
| 5 | 1 + 2 + 2 + 3 = 8 | Yes |
| 4 | 1 + 2 + 2 + 3 = 8 | Yes |

The minimum feasible speed is `4`.

### 8.6 Python implementation using `while left <= right`

```python
def min_eating_speed(piles: list[int], h: int) -> int:
    if not piles:
        raise ValueError("Piles must not be empty")

    if h < len(piles):
        raise ValueError("It is impossible to finish within h hours")

    def can_finish(speed: int) -> bool:
        hours = 0

        for pile in piles:
            hours += (pile + speed - 1) // speed

            if hours > h:
                return False

        return True

    left = 1
    right = max(piles)
    ans = right

    while left <= right:
        mid = left + (right - left) // 2

        if can_finish(mid):
            ans = mid
            right = mid - 1
        else:
            left = mid + 1

    return ans
```

### 8.7 Why do we use `right = mid - 1` when feasible?

We need the **minimum** feasible speed.

If `mid` is feasible:

- It is a valid answer.
- A smaller speed might also be feasible.
- Save `mid`.
- Continue searching left.

```python
ans = mid
right = mid - 1
```

If `mid` is infeasible, every smaller speed is also infeasible. Search right:

```python
left = mid + 1
```

### 8.8 Complexity

Let:

- `n` be the number of piles.
- `R = max(piles)` be the answer range size.

One feasibility check costs \(O(n)\).

The total complexity is:

\[
\boxed{O(n\log R)}
\]

Extra space: \(O(1)\).

---

## 9. Example: Ship Packages Within D Days

### 9.1 Understand the problem

Given package weights in their original order, find the minimum ship capacity required to ship all packages within `days`.

The order cannot be changed.

### 9.2 Define the answer range

The ship must be able to carry the heaviest package:

\[
left=\max(weights)
\]

It can always ship all packages in one day if its capacity is the sum:

\[
right=\sum weights
\]

### 9.3 Feasibility function

For a guessed capacity:

1. Start with one day and an empty load.
2. Add the next package if it fits.
3. Otherwise, start a new day.
4. If the number of days exceeds the allowed number, the capacity is infeasible.

### 9.4 Python implementation

```python
def ship_within_days(weights: list[int], days: int) -> int:
    if not weights:
        raise ValueError("Weights must not be empty")

    def can_ship(capacity: int) -> bool:
        used_days = 1
        current_load = 0

        for weight in weights:
            if current_load + weight > capacity:
                used_days += 1
                current_load = weight
            else:
                current_load += weight

            if used_days > days:
                return False

        return True

    left = max(weights)
    right = sum(weights)
    ans = right

    while left <= right:
        mid = left + (right - left) // 2

        if can_ship(mid):
            ans = mid
            right = mid - 1
        else:
            left = mid + 1

    return ans
```

### 9.5 Why does this work?

If a capacity is feasible, any larger capacity is also feasible. Increasing capacity cannot force us to use more days.

Therefore, feasibility follows:

```text
Too small capacity → False
Large enough       → True
```

We search for the first true value.

### 9.6 Complexity

- Feasibility check: \(O(n)\).
- Binary search: \(O(\log(\sum weights))\).
- Total: \(O(n\log(\sum weights))\).
- Extra space: \(O(1)\).

---

## 10. Example: Allocate Books / Split Array Largest Sum

### 10.1 Understand the problem

Given an array of non-negative page counts, divide it into contiguous groups while minimising the maximum sum assigned to any group.

For book allocation, each student gets a contiguous sequence of books and each book must be assigned exactly once.

The goal is:

\[
\min \left(\max(\text{pages assigned to one student})\right)
\]

### 10.2 Define the answer range

- Minimum possible maximum load: `max(books)`.
- Maximum possible maximum load: `sum(books)`.

### 10.3 Feasibility function

For a guessed page limit:

- Greedily place books into the current student's allocation.
- If the next book exceeds the limit, assign it to a new student.
- Count the students required.
- The limit is feasible when the required students are at most the allowed students.

### 10.4 Python implementation

```python
def allocate_books(books: list[int], students: int) -> int:
    if not books or students <= 0:
        return -1

    if students > len(books):
        return -1

    def can_allocate(limit: int) -> bool:
        used_students = 1
        current_pages = 0

        for pages in books:
            if current_pages + pages > limit:
                used_students += 1
                current_pages = pages
            else:
                current_pages += pages

            if used_students > students:
                return False

        return True

    left = max(books)
    right = sum(books)
    ans = right

    while left <= right:
        mid = left + (right - left) // 2

        if can_allocate(mid):
            ans = mid
            right = mid - 1
        else:
            left = mid + 1

    return ans
```

### 10.5 Why is greedy used inside the feasibility function?

For a fixed maximum page limit, placing as many consecutive books as possible with the current student minimises the number of students required.

If even this greedy allocation needs too many students, no valid allocation can fit within the limit.

### 10.6 Related problems

The same structure appears in:

- Book Allocation.
- Painter's Partition.
- Split Array Largest Sum.

The feasibility function changes slightly, but the outer binary search is the same.

---

## 11. Example: Aggressive Cows — Maximise the Minimum Distance

### 11.1 Understand the problem

Given stall positions, place `cows` cows so that the minimum distance between any two placed cows is as large as possible.

This is a **maximum feasible answer** problem.

### 11.2 Sort the positions

```text
stalls = [1, 2, 4, 8, 9]
```

Sorting allows us to greedily place each next cow at the earliest possible stall that maintains the required distance.

### 11.3 Feasibility function

For a guessed distance `d`:

1. Place the first cow at the first stall.
2. Move from left to right.
3. Place the next cow at the first stall at least `d` away from the previous cow.
4. Continue until all cows are placed or stalls run out.

If all cows can be placed, `d` is feasible.

If a distance is feasible, every smaller distance is also feasible.

```text
Distance:    1   2   3   4   5   6   7
Feasible:    T   T   T   T   F   F   F
                        ↑
                   last True
```

### 11.4 Python implementation using `while left <= right`

```python
def aggressive_cows(stalls: list[int], cows: int) -> int:
    if cows <= 0 or cows > len(stalls):
        return -1

    stalls = sorted(stalls)

    def can_place(distance: int) -> bool:
        count = 1
        last_position = stalls[0]

        for position in stalls[1:]:
            if position - last_position >= distance:
                count += 1
                last_position = position

                if count >= cows:
                    return True

        return count >= cows

    left = 0
    right = stalls[-1] - stalls[0]
    ans = -1

    while left <= right:
        mid = left + (right - left) // 2

        if can_place(mid):
            ans = mid
            left = mid + 1
        else:
            right = mid - 1

    return ans
```

### 11.5 Why do we move right when feasible?

We want the **maximum** feasible distance.

If `mid` is feasible:

- Save it.
- Try a larger distance.
- Use `left = mid + 1`.

If it is infeasible, larger distances will also be infeasible. Move left.

### 11.6 Complexity

- Sorting: \(O(n\log n)\).
- One feasibility check: \(O(n)\).
- Binary search: \(O(\log R)\), where \(R\) is the coordinate range.
- Total: \(O(n\log n+n\log R)\).
- Extra space depends on the sorting implementation.

---

## 12. Minimum feasible vs maximum feasible

| Search goal | Feasibility pattern | If `mid` is feasible | If `mid` is infeasible |
|---|---|---|---|
| Minimum feasible | `F F F T T T` | Save; `right = mid - 1` | `left = mid + 1` |
| Maximum feasible | `T T T F F F` | Save; `left = mid + 1` | `right = mid - 1` |

The most common mistake is writing the wrong direction after a feasibility check.

Before coding, draw the shape of the condition.

---

# Part IV — Other binary-search structures

## 13. Pattern: Find a Peak Element

### 13.1 Understand the problem

A peak element is greater than its neighbouring elements.

For an interior index `i`:

\[
nums[i]>nums[i-1]
\quad\text{and}\quad
nums[i]>nums[i+1]
\]

At a boundary, the missing neighbour is treated as negative infinity.

Example:

```text
nums = [1, 3, 5, 4, 2]

            5
          /   \
        3       4
      /           \
     1              2
```

The peak is `5` at index `2`.

The array does not need to be globally sorted.

### 13.2 Use the slope around the midpoint

Compare:

```python
nums[mid] and nums[mid + 1]
```

There are two cases.

**Case 1: Rising slope**

\[
nums[mid]<nums[mid+1]
\]

The next element is higher. A peak must exist to the right, so discard the left part through `mid`.

```python
left = mid + 1
```

**Case 2: Falling slope**

\[
nums[mid]>nums[mid+1]
\]

A peak exists at `mid` or somewhere to its left.

We save `mid` as a candidate, then search left. If `mid` itself is not a peak, a peak is guaranteed to exist earlier in the interval.

### 13.3 Inclusive-interval implementation

This version assumes adjacent values are distinct, as in the standard peak-element problem.

```python
def find_peak_element(nums: list[int]) -> int:
    if not nums:
        return -1

    left, right = 0, len(nums) - 1
    ans = -1
    n = len(nums)

    while left <= right:
        mid = left + (right - left) // 2

        right_value = nums[mid + 1] if mid + 1 < n else float("-inf")

        if nums[mid] > right_value:
            ans = mid
            right = mid - 1
        else:
            left = mid + 1

    return ans
```

### 13.4 Why save `mid` on a falling slope?

A falling slope guarantees a peak at `mid` or to its left.

- If `mid` is itself a peak, saving it preserves the answer.
- If `mid` is not a peak, a peak exists earlier, and the search continues there.

### 13.5 Complexity

- Time: \(O(\log n)\).
- Extra space: \(O(1)\).

---

## 14. Pattern: Search in a 2D Matrix

First identify which sorted property the matrix guarantees. There are two different problem types.

### 14.1 Type A — Fully sorted in row-major order

Every row is sorted, and the first value of each row is greater than the last value of the previous row.

Example:

```text
1   3   5
7   9  11
13 15  17
```

Reading row by row produces one globally sorted sequence:

```text
1, 3, 5, 7, 9, 11, 13, 15, 17
```

We can perform binary search on a virtual one-dimensional array without physically creating it.

For a virtual index `mid`:

\[
row=mid//cols
\]

\[
col=mid\%cols
\]

The matrix value is:

```python
matrix[row][col]
```

### 14.2 Python implementation — fully sorted matrix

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

### 14.3 Dry run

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

At virtual index `4`:

\[
row=4//3=1
\]

\[
col=4\%3=1
\]

Therefore:

```python
matrix[1][1] == 9
```

Found.

### 14.4 Complexity

- Time: \(O(\log(mn))\).
- Extra space: \(O(1)\).

### 14.5 Type B — Rows and columns sorted independently

Example:

```text
1  4  7
2  5  8
3  6  9
```

Each row is sorted left to right, and each column is sorted top to bottom. However, the entire matrix is not necessarily sorted in row-major order.

This problem is not a standard binary search over one continuous interval. It uses a **staircase search**.

Start at the top-right cell:

- Everything to the left is smaller.
- Everything below is larger.

Therefore:

- If the current value is too large, move left.
- If it is too small, move down.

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

This is the intentional exception to the binary-search loop convention: it is not binary search, and its two pointers represent a matrix position rather than the endpoints of one candidate interval.

Complexity:

- Time: \(O(m+n)\).
- Extra space: \(O(1)\).

### 14.6 Compare the matrix types

| Property | Fully row-major sorted | Rows and columns sorted |
|---|---|---|
| One globally sorted sequence? | Yes | Not necessarily |
| Technique | Virtual 1D binary search | Top-right staircase |
| Time | \(O(\log(mn))\) | \(O(m+n)\) |
| Main clue | Each row follows the previous row | Every row and every column is sorted |

---

# Part V — Important variations

## 15. Single Element in a Sorted Array

### 15.1 Understand the pattern

In a sorted array, every value appears exactly twice except one value.

Example:

```text
nums = [1, 1, 2, 3, 3, 4, 4, 8, 8]
```

The single element is `2`.

### 15.2 The pair-alignment observation

Before the single element:

- The first element of each pair is at an even index.
- The second element is at an odd index.

After the single element, this alignment shifts.

```text
Index:   0  1  2  3  4  5  6  7  8
Value:   1  1  2  3  3  4  4  8  8
Pair:   [1, 1]  [3, 3]  [4, 4]  [8, 8]
                 ↑
          alignment changes
```

We can search the pair positions for the first pair that does not match.

### 15.3 Implementation

```python
def single_non_duplicate(nums: list[int]) -> int:
    n = len(nums)

    if n == 1:
        return nums[0]

    left = 0
    right = n // 2 - 1
    ans = -1

    while left <= right:
        mid = left + (right - left) // 2

        first = 2 * mid
        second = first + 1

        if nums[first] == nums[second]:
            # This pair is valid; the single element is after it.
            left = mid + 1
        else:
            # The first mismatched pair is here or earlier.
            ans = first
            right = mid - 1

    if ans == -1:
        return nums[-1]

    return nums[ans]
```

### 15.4 Complexity

- Time: \(O(\log n)\).
- Extra space: \(O(1)\).

---

## 16. Kth Missing Positive Number

### 16.1 Understand the problem

Given a sorted array of positive integers, find the `k`th positive number that is missing.

Example:

```text
arr = [2, 3, 4, 7, 11]
k = 5
```

Missing values:

```text
1, 5, 6, 8, 9, 10, ...
```

The fifth missing positive number is `9`.

### 16.2 Count missing numbers before an index

At index `i`, if the array contained no missing values, the expected value would be `i + 1`.

Therefore:

\[
missing(i)=arr[i]-(i+1)
\]

For the example:

| Index `i` | `arr[i]` | Missing count |
|---:|---:|---:|
| 0 | 2 | \(2-1=1\) |
| 1 | 3 | \(3-2=1\) |
| 2 | 4 | \(4-3=1\) |
| 3 | 7 | \(7-4=3\) |
| 4 | 11 | \(11-5=6\) |

The missing count is non-decreasing, so we search for the first index where it becomes at least `k`.

### 16.3 Implementation with an inclusive interval

```python
def kth_missing_positive(arr: list[int], k: int) -> int:
    left = 0
    right = len(arr) - 1
    ans = len(arr)

    while left <= right:
        mid = left + (right - left) // 2

        missing = arr[mid] - (mid + 1)

        if missing >= k:
            ans = mid
            right = mid - 1
        else:
            left = mid + 1

    return ans + k
```

### 16.4 Why does `ans + k` give the answer?

The first index where the missing count reaches `k` tells us how many array elements appear before the answer.

If the boundary index is `ans`, then the answer is:

\[
\boxed{ans+k}
\]

If no array index reaches the required missing count, `ans` remains `len(arr)`, and the same formula works.

### 16.5 Complexity

- Time: \(O(\log n)\).
- Extra space: \(O(1)\).

---

## 17. Median of Two Sorted Arrays — Advanced Partition Search

### 17.1 Understand the problem

Given two sorted arrays, find their median without merging them.

The important idea is to find a partition in both arrays such that:

- The left partition contains half the elements, or one extra element when the total count is odd.
- Every value in the left partition is less than or equal to every value in the right partition.

We binary-search the partition position in the smaller array.

### 17.2 Partition representation

Suppose:

```text
A = [1, 3, 8]
B = [2, 7, 10, 11]
```

A valid partition may look like:

```text
A: [1, 3 | 8]
B: [2, 7 | 10, 11]

Left side:  [1, 3, 2, 7]
Right side: [8, 10, 11]
```

The largest value on the left must not exceed the smallest value on the right.

### 17.3 Conditions for a valid partition

Let:

- `left_a` be the final value on A's left side.
- `right_a` be the first value on A's right side.
- `left_b` be the final value on B's left side.
- `right_b` be the first value on B's right side.

A valid partition satisfies:

\[
left_a\leq right_b
\]

and

\[
left_b\leq right_a
\]

Use negative and positive infinity when a partition is at an array boundary.

### 17.4 Implementation using `while left <= right`

```python
def find_median_sorted_arrays(
    nums1: list[int],
    nums2: list[int]
) -> float:
    # Binary-search the smaller array.
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1

    m, n = len(nums1), len(nums2)

    left = 0
    right = m
    half = (m + n + 1) // 2

    while left <= right:
        i = left + (right - left) // 2
        j = half - i

        left_a = float("-inf") if i == 0 else nums1[i - 1]
        right_a = float("inf") if i == m else nums1[i]

        left_b = float("-inf") if j == 0 else nums2[j - 1]
        right_b = float("inf") if j == n else nums2[j]

        if left_a <= right_b and left_b <= right_a:
            if (m + n) % 2 == 1:
                return float(max(left_a, left_b))

            return (
                max(left_a, left_b) + min(right_a, right_b)
            ) / 2

        elif left_a > right_b:
            right = i - 1

        else:
            left = i + 1

    raise ValueError("Input arrays must be sorted")
```

### 17.5 Complexity

If `m` is the length of the smaller array:

- Time: \(O(\log m)\).
- Extra space: \(O(1)\).

This is an advanced example of binary-searching a valid partition rather than searching for a value.

---

## 18. 2D Peak Element

### 18.1 Understand the problem

A 2D peak is a cell greater than its up, down, left, and right neighbours. Missing neighbours at matrix boundaries are treated as negative infinity.

The standard approach binary-searches columns.

For a chosen middle column:

1. Find the maximum element in that column.
2. Compare it with its left and right neighbours.
3. If it is greater than both, it is a 2D peak.
4. If the right neighbour is greater, move right.
5. Otherwise, move left.

### 18.2 Implementation

This version assumes adjacent cells are distinct, as in the standard 2D peak problem.

```python
def find_peak_grid(matrix: list[list[int]]) -> list[int]:
    if not matrix or not matrix[0]:
        return [-1, -1]

    rows = len(matrix)
    cols = len(matrix[0])

    left = 0
    right = cols - 1

    while left <= right:
        mid = left + (right - left) // 2

        # Find the maximum element in the middle column.
        max_row = 0

        for row in range(1, rows):
            if matrix[row][mid] > matrix[max_row][mid]:
                max_row = row

        value = matrix[max_row][mid]

        left_value = (
            matrix[max_row][mid - 1]
            if mid > 0
            else float("-inf")
        )

        right_value = (
            matrix[max_row][mid + 1]
            if mid + 1 < cols
            else float("-inf")
        )

        if value > left_value and value > right_value:
            return [max_row, mid]

        if value < right_value:
            left = mid + 1
        else:
            right = mid - 1

    return [-1, -1]
```

### 18.3 Complexity

For `m` rows and `n` columns:

- Finding the maximum in one column: \(O(m)\).
- Binary search over columns: \(O(\log n)\).
- Total: \(O(m\log n)\).
- Extra space: \(O(1)\).

---

# Part VI — Choosing and debugging the right pattern

## 19. Pattern comparison

| Pattern | What is searched? | Search rule |
|---|---|---|
| Classic binary search | Exact value in sorted array | Compare equality and value |
| Lower bound | First value `>= target` | First true |
| Upper bound | First value `> target` | First true |
| First occurrence | First matching position | Lower bound |
| Last occurrence | Last matching position | Upper bound minus one |
| Rotated array | Target in rotated sorted array | Identify sorted half |
| Minimum in rotated array | Pivot / minimum index | Compare middle with right endpoint |
| Binary search on answer | Feasible numeric answer | First true or last true |
| Peak element | Local maximum | Follow rising/falling slope |
| Fully sorted 2D matrix | Virtual flattened index | Ordinary binary search |
| Row/column sorted matrix | Matrix row/column position | Staircase elimination, not binary search |
| Single element | Pair alignment boundary | Search first mismatched pair |
| Kth missing positive | Missing-count boundary | First index with missing count `>= k` |
| Median of two arrays | Valid partition | Search a partition index |
| 2D peak | Column containing a peak | Search based on neighbouring columns |

## 20. Common mistakes

| Mistake | Why it happens | Correct reasoning |
|---|---|---|
| Using different loop conditions without understanding why | Multiple templates are memorised | Use a closed interval and `while left <= right` in the binary-search patterns here |
| Writing `left = mid` | The interval may not shrink | Move past a checked midpoint with `mid + 1` |
| Writing `right = mid` | The interval may not shrink | Move past a checked midpoint with `mid - 1` after saving a candidate |
| Forgetting `ans = mid` | A valid boundary candidate gets discarded | Save a candidate before searching for a better one |
| Returning immediately on equality in lower bound | Confuses exact search with boundary search | Continue searching for an earlier valid position |
| Mixing lower and upper bound | Their names sound similar | Lower is first `>=`; upper is first `>` |
| Searching an unsorted array with classic binary search | Assumes every array problem is ordered | Identify another monotonic property first |
| Ignoring duplicates in rotated arrays | Equal endpoints hide the sorted half | Shrink equal endpoints safely |
| Choosing incorrect answer bounds | Feasibility may be correct but the answer is excluded | Prove the smallest and largest possible answers |
| Reversing feasibility updates | Confuses minimum and maximum feasible | Draw the false/true pattern first |
| Using row-major search on a staircase matrix | Assumes the matrix is globally sorted | Identify the exact matrix ordering guarantee |
| Accessing `mid + 1` at the final index | Does not handle the boundary | Use a boundary check or a sentinel value |

## 21. Five questions before writing code

1. What exactly am I searching: an exact value, a first/last boundary, a peak, a partition, or an answer?
2. What are the smallest and largest valid candidates?
3. What does the midpoint tell me?
4. If the midpoint is a valid candidate, do I save it before moving past it?
5. What condition proves the interval has no candidates left?

If you can answer these questions, the implementation becomes much easier.

---

# Part VII — Decision flow and practice

## 22. Decision flowchart

```mermaid
flowchart TD
    A["Binary Search Problem"] --> B{"What is being searched?"}

    B --> C["Exact value in sorted array"]
    B --> D["First or last boundary"]
    B --> E["Rotated sorted array"]
    B --> F["Numeric answer range"]
    B --> G["Peak element"]
    B --> H["Two-dimensional matrix"]
    B --> I["Advanced partition or index pattern"]

    C --> C1["Classic binary search"]
    D --> D1["Save ans and find first or last true"]
    E --> E1["Identify the sorted half"]
    F --> F1["Build a monotonic feasibility check"]
    G --> G1["Follow the local slope"]
    H --> H1{"What is sorted?"}
    I --> I1["Preserve the partition or pair invariant"]

    H1 --> H2["Fully row-major sorted"]
    H1 --> H3["Rows and columns sorted"]
    H2 --> H4["Flatten virtually and binary search"]
    H3 --> H5["Use staircase search"]
```

## 23. Suggested practice order

Build the concepts in this order. Each problem adds one new reason for eliminating part of the search space.

| Order | Pattern | Suggested problem |
|---:|---|---|
| 1 | Classic Binary Search | Binary Search |
| 2 | Lower Bound | Search Insert Position |
| 3 | Upper Bound / occurrence range | Find First and Last Position of Element |
| 4 | Rotated Array | Search in Rotated Sorted Array |
| 5 | Rotated Minimum | Find Minimum in Rotated Sorted Array |
| 6 | Binary Search on Answer | Koko Eating Bananas |
| 7 | Binary Search on Answer | Capacity to Ship Packages Within D Days |
| 8 | Maximum Feasible Answer | Aggressive Cows |
| 9 | Book Allocation | Allocate Books |
| 10 | Peak Element | Find Peak Element |
| 11 | Fully Sorted 2D Matrix | Search a 2D Matrix |
| 12 | Row/Column Sorted Matrix | Search a 2D Matrix II |
| 13 | Pair Alignment | Single Element in a Sorted Array |
| 14 | Missing-Count Boundary | Kth Missing Positive Number |
| 15 | Advanced Partition | Median of Two Sorted Arrays |
| 16 | 2D Peak | Find a Peak Element II |

---

# Final rule to remember

For the binary-search patterns in these notes:

```python
left = smallest_candidate
right = largest_candidate

while left <= right:
    mid = left + (right - left) // 2
```

Then choose the correct decision rule:

- **Exact search:** return when found; otherwise discard the midpoint and the impossible half.
- **First true:** save `mid`, then search left.
- **Last true:** save `mid`, then search right.
- **Rotated / peak / partition problems:** use the structural property to decide which region can still contain a valid answer.

The most important idea is not the syntax by itself. It is the invariant:

> Every candidate that could still be the answer remains represented by the current search interval or by the saved `ans`.

The staircase search for a matrix whose rows and columns are independently sorted is deliberately kept separate because it is not binary search over one inclusive interval.
