# Array — Detailed Intuition Playbook

> **Learning goal:** Learn to recognise the structure hidden inside array problems and derive the right technique instead of memorising isolated solutions.
>
> **Study sequence:** Understand the requirement → build a brute-force idea → identify repeated work → derive the pattern → dry run → implement → analyse.

---

# How to use these notes

Each pattern follows the same learning path.

| Step | What to understand |
|---|---|
| 1. Problem understanding | What exactly is the problem asking us to return? |
| 2. Pattern recognition | What property of the array or question is useful? |
| 3. Brute-force thinking | What would the straightforward solution do? |
| 4. Bottleneck analysis | Which work is repeated unnecessarily? |
| 5. Building intuition | What information should we maintain as we scan? |
| 6. Visual walkthrough | How do pointers, windows, or maps change? |
| 7. Invariant | What must remain true during the algorithm? |
| 8. Implementation | How does each reasoning step translate into Python? |
| 9. Complexity | Why is the time and space complexity correct? |
| 10. Variations | How does the idea extend to related problems? |

**Reading rule:** Before looking at the implementation, try to explain why the pointer moves, why the map stores a particular value, or why the current state can safely be discarded.

---

# Part I — Understand arrays

## 1. What is an array?

Think of an array as a row of lockers. Every locker has an index, and the lockers are arranged next to each other in memory.

The important property is **direct access by index**.

```text
Values:     3     7     1     9     4
Index:      0     1     2     3     4
          ┌───┬───┬───┬───┬───┐
          │ 3 │ 7 │ 1 │ 9 │ 4 │
          └───┴───┴───┴───┴───┘
```

If the address of the first element is known and every element occupies the same amount of memory, the address of index `i` can be calculated directly.

\[
address(i)=baseAddress+i\times elementSize
\]

That is why accessing an element by index is \(O(1)\).

### 1.1 Why insertion in the middle is expensive

Suppose we insert `5` at index `1`:

```text
Before: [3, 7, 1, 9, 4]
After:  [3, 5, 7, 1, 9, 4]
```

The elements from index `1` onward must shift right to make room.

This is why inserting or deleting in the middle of an array generally takes \(O(n)\).

### 1.2 Complexity reference

| Operation | Typical time | Reason |
|---|---:|---|
| Access by index | \(O(1)\) | Direct index calculation |
| Search in unsorted array | \(O(n)\) | May inspect every element |
| Search in sorted array | \(O(\log n)\) | Binary search can discard half the range |
| Append to dynamic array | \(O(1)\) amortized | Occasional resizing is spread over many appends |
| Insert at an index | \(O(n)\) | Elements may need to shift |
| Delete at an index | \(O(n)\) | Elements may need to shift |
| Delete from the end | \(O(1)\) | No shifting required |

Space to store `n` elements is \(O(n)\).

### 1.3 The key question when solving array problems

Arrays are often combined with other ideas. The array itself gives us:

- Indices and positions.
- A left-to-right or right-to-left traversal.
- Contiguous ranges.
- Sorting order, when the input is sorted or we choose to sort it.
- A way to modify values in place.

The pattern comes from the question we ask about those properties.

---

# Part II — Array problem-solving patterns

## 2. Pattern: Linear scan

### 2.1 Understand the problem

Some problems only require us to walk through the array once while maintaining a small amount of information.

Examples:

- Find the maximum or minimum.
- Count elements satisfying a condition.
- Calculate a running sum.
- Check whether the array is sorted.
- Find the longest run of consecutive ones.
- Find a suffix-based value such as the greatest element to the right.

The important clue is that we do not need to repeatedly revisit previous elements.

### 2.2 Start with the natural approach

Suppose:

```text
arr = [3, 7, 1, 9, 4]
```

To find the maximum, we could sort the array, but sorting is unnecessary. We only need to remember the largest value seen so far.

### 2.3 Build the intuition

Walk from left to right and maintain one variable:

```text
max_so_far
```

At each index:

1. Compare the current value with `max_so_far`.
2. Update the variable if the current value is larger.
3. Continue to the next element.

We never need to store the entire history. The current maximum summarises everything we have processed.

### 2.4 Walkthrough

```text
arr = [3, 7, 1, 9, 4]
```

| Index | Current value | Maximum before | Maximum after |
|---:|---:|---:|---:|
| 0 | 3 | — | 3 |
| 1 | 7 | 3 | 7 |
| 2 | 1 | 7 | 7 |
| 3 | 9 | 7 | 9 |
| 4 | 4 | 9 | 9 |

Answer:

\[
\max(arr)=9
\]

### 2.5 Python implementation

```python
def find_max(nums: list[int]) -> int:
    if not nums:
        raise ValueError("Array must not be empty")

    maximum = nums[0]

    for num in nums[1:]:
        if num > maximum:
            maximum = num

    return maximum
```

### 2.6 The invariant

> After processing index `i`, `maximum` equals the largest value in the prefix `nums[0:i+1]`.

This explains why the algorithm never needs to go backwards.

### 2.7 Complexity

- **Time:** \(O(n)\), because every element is visited once.
- **Extra space:** \(O(1)\), because only one running variable is maintained.

### 2.8 A right-to-left scan: suffix maximum

Some problems ask for the greatest value to the right of each element.

Example:

```text
arr = [17, 18, 5, 4, 6, 1]
```

Instead of scanning right from every index, scan once from right to left:

```python
def replace_with_greatest_on_right(nums: list[int]) -> list[int]:
    result = [-1] * len(nums)
    greatest = float("-inf")

    for i in range(len(nums) - 1, -1, -1):
        if i < len(nums) - 1:
            result[i] = greatest

        greatest = max(greatest, nums[i])

    return result
```

The direction matters: when processing index `i`, the running `greatest` already contains information about elements strictly to its right.

### 2.9 When to use

- Find max/min/count/sum in one pass.
- Check whether an array is sorted.
- Track a best-so-far value.
- Build prefix or suffix information.
- Solve a problem where each element can be processed once using a compact state.

**Remember:** Identify the smallest amount of information from the processed prefix (or suffix) that is sufficient to make the next decision.

---

## 3. Pattern: Two pointers

### 3.1 Understand the two pointer families

Two pointers means maintaining two indices and moving them according to the problem's structure.

There are two common forms:

| Type | Pointer movement | Typical use |
|---|---|---|
| Opposite direction | One starts at the left, one at the right | Pair sum in a sorted array, container problems |
| Same direction | Both move forward, often at different speeds | Remove duplicates, remove elements, partitioning |

Do not treat these as the same algorithm. Their pointer movement is justified by different invariants.

---

### 3.2 Opposite-direction pointers: pair sum in a sorted array

#### Understand the problem

Given a sorted array, find two values whose sum equals a target.

```text
arr = [2, 4, 5, 7, 11]
target = 11
```

A brute-force solution checks every pair:

- Fix one element.
- Check all elements to its right.
- Repeat.

That takes \(O(n^2)\) time.

#### The key property: the array is sorted

Because values increase from left to right, the two endpoints tell us something about every pair we could still consider.

Start:

```text
L                         R
↓                         ↓
[2, 4, 5, 7, 11]
```

Calculate:

\[
arr[L]+arr[R]=2+11=13
\]

The sum is too large.

Since `arr[L]` is the smallest remaining value, keeping `R` fixed and moving `L` right would only make the sum larger. So that cannot help.

Instead, move `R` left to reduce the sum.

This is the essential reasoning behind opposite-direction two pointers.

#### Pointer movement rules

| Comparison | What it tells us | Move |
|---|---|---|
| `arr[L] + arr[R] == target` | Found the pair | Return |
| Sum is too small | Need a larger value | `L += 1` |
| Sum is too large | Need a smaller value | `R -= 1` |

#### Walkthrough

```text
arr = [2, 4, 5, 7, 11], target = 11
```

| `L` | `R` | Values | Sum | Decision |
|---:|---:|---|---:|---|
| 0 | 4 | 2 + 11 | 13 | Too large → `R--` |
| 0 | 3 | 2 + 7 | 9 | Too small → `L++` |
| 1 | 3 | 4 + 7 | 11 | Found |

#### Python implementation

```python
def pair_sum_sorted(nums: list[int], target: int) -> tuple[int, int] | None:
    left, right = 0, len(nums) - 1

    while left < right:
        current_sum = nums[left] + nums[right]

        if current_sum == target:
            return left, right

        if current_sum < target:
            left += 1
        else:
            right -= 1

    return None
```

#### Why is this \(O(n)\)?

Every iteration moves one pointer inward. Neither pointer ever moves backwards.

There can be at most `n - 1` pointer moves.

- **Time:** \(O(n)\)
- **Extra space:** \(O(1)\)

#### The invariant

> If a pair exists in the remaining search range, the pointer movement does not discard that pair.

The sorted order is what makes this safe. Without sorted data (or another monotonic property), these movement rules are not justified.

---

### 3.3 Same-direction pointers: slow and fast

#### Understand the problem

Suppose we need to remove duplicates from a sorted array **in place**, keeping one copy of each value.

Example:

```text
arr = [1, 1, 2, 3, 3]
```

Expected unique prefix:

```text
[1, 2, 3]
```

A simple approach would create another array and copy unique values into it. But the problem asks for an in-place modification.

#### Build the two pointer roles

Use two pointers with different responsibilities:

- `fast` scans every element.
- `slow` marks the end of the unique portion that has been built.

Think of it this way:

```text
[ unique values already written | unprocessed / scanning values ]
 0                         slow                         fast
```

When `fast` finds a value different from the last unique value:

1. Move `slow` one position forward.
2. Copy `nums[fast]` into `nums[slow]`.

If it is a duplicate, do not write anything. Just keep scanning.

#### Walkthrough

```text
arr = [1, 1, 2, 3, 3]
```

| `fast` | `nums[fast]` | `slow` before | Action | Array after |
|---:|---:|---:|---|---|
| 0 | 1 | — | First unique value; `slow = 0` | `[1, 1, 2, 3, 3]` |
| 1 | 1 | 0 | Duplicate; skip | `[1, 1, 2, 3, 3]` |
| 2 | 2 | 0 | Advance `slow`, write 2 | `[1, 2, 2, 3, 3]` |
| 3 | 3 | 1 | Advance `slow`, write 3 | `[1, 2, 3, 3, 3]` |
| 4 | 3 | 2 | Duplicate; skip | `[1, 2, 3, 3, 3]` |

The first `slow + 1` elements contain the unique values:

```text
[1, 2, 3]
```

#### Python implementation

```python
def remove_duplicates(nums: list[int]) -> int:
    if not nums:
        return 0

    slow = 0

    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]

    return slow + 1
```

The returned value is the logical length. Elements beyond that length do not matter.

#### Complexity

- **Time:** \(O(n)\), because `fast` scans once.
- **Extra space:** \(O(1)\), because values are rewritten in the same array.

#### The invariant

> The prefix from index `0` through `slow` contains exactly the unique values encountered so far, in sorted order.

### 3.4 Other same-direction applications

The same slow/fast structure is useful when:

- Removing a particular value in place.
- Moving valid elements to the front.
- Partitioning an array into a processed prefix and an unprocessed suffix.
- Merging or writing values into an output region.

For `removeElement`, for example, `slow` marks the next position where a value not equal to `val` should be written.

### 3.5 Sorting first + two pointers

For unsorted pair/triplet problems, sorting may make two pointers possible.

Typical strategy for 3Sum:

1. Sort the array.
2. Fix one element at index `i`.
3. Use left and right pointers on the remaining suffix to find the complementary pair.
4. Skip duplicates to avoid duplicate triplets.

Sorting costs \(O(n\log n)\), and the two-pointer sweeps cost \(O(n^2)\) overall.

### 3.6 When to use

- Sorted array + pair/triplet target.
- In-place removal or compaction.
- Partitioning by a condition.
- Merging sorted sequences.
- Problems where the pointer movement can be justified by sorted order or a processed/unprocessed region.

**Remember:** Opposite-direction pointers use order to eliminate impossible pairs. Same-direction pointers use separate roles for scanning and writing.

---

## 4. Pattern: Sliding Window

### 4.1 Understand the problem

A sliding window is a contiguous range of an array, usually represented by two boundaries:

```text
left                     right
  ↓                         ↓
[  elements inside window  ]
```

The window moves through the array:

- Expand by moving `right`.
- Shrink by moving `left`.

The central idea is to maintain information about the current range instead of recalculating it from scratch every time.

### 4.2 Why brute force can be expensive

Suppose we need the maximum sum of any subarray of fixed size `k`.

A brute-force solution:

1. Start at every possible index.
2. Sum the next `k` elements.
3. Keep the maximum.

That takes \(O(nk)\) time.

But neighbouring windows overlap almost completely. When the window moves one step:

- One element leaves from the left.
- One new element enters from the right.

We should update the previous window's sum instead of summing all `k` elements again.

### 4.3 Fixed-size window

For window size `k`:

1. Calculate the sum of the first `k` elements.
2. Move the window one position at a time.
3. Subtract the element leaving from the left.
4. Add the new element entering from the right.
5. Update the answer.

The update is:

\[
newWindowSum
=
oldWindowSum
-
nums[left]
+
nums[right]
\]

#### Python implementation — maximum sum of size K

```python
def max_sum_fixed_window(nums: list[int], k: int) -> int:
    if k <= 0 or k > len(nums):
        raise ValueError("k must be between 1 and len(nums)")

    window_sum = sum(nums[:k])
    best = window_sum

    for right in range(k, len(nums)):
        window_sum += nums[right]
        window_sum -= nums[right - k]
        best = max(best, window_sum)

    return best
```

- **Time:** \(O(n)\)
- **Extra space:** \(O(1)\)

### 4.4 Dynamic-size window

A dynamic window changes size based on a condition.

Example:

> Find the longest subarray whose sum is at most 7.

```text
arr = [2, 1, 5, 2, 3, 2]
limit = 7
```

The window expands while it is valid. When its sum becomes too large, move `left` forward until the condition is valid again.

#### Why this works for non-negative values

If all values are non-negative:

- Expanding right can only keep or increase the sum.
- Shrinking left can only keep or decrease the sum.

That monotonic behaviour lets us repair an invalid window by moving `left`.

With negative numbers, this reasoning breaks. Removing a negative value can increase the sum, and adding a negative value can decrease it. For target-sum questions with negatives, Prefix Sum + Hashing is generally the better pattern.

#### Walkthrough

```text
arr = [2, 1, 5, 2, 3, 2]
limit = 7
```

| `right` | Added value | Window before shrinking | Sum | Shrinking / valid window |
|---:|---:|---|---:|---|
| 0 | 2 | `[2]` | 2 | `[2]`, length 1 |
| 1 | 1 | `[2, 1]` | 3 | `[2, 1]`, length 2 |
| 2 | 5 | `[2, 1, 5]` | 8 | Remove 2 → `[1, 5]`, sum 6 |
| 3 | 2 | `[1, 5, 2]` | 8 | Remove 1 → `[5, 2]`, sum 7 |
| 4 | 3 | `[5, 2, 3]` | 10 | Remove 5 → `[2, 3]`, sum 5 |
| 5 | 2 | `[2, 3, 2]` | 7 | Valid, length 3 |

The longest valid window is `[2, 3, 2]`, of length `3`.

#### Python implementation — longest subarray with sum at most K

```python
def longest_subarray_sum_at_most_k(nums: list[int], k: int) -> int:
    left = 0
    window_sum = 0
    best = 0

    for right, value in enumerate(nums):
        window_sum += value

        while left <= right and window_sum > k:
            window_sum -= nums[left]
            left += 1

        best = max(best, right - left + 1)

    return best
```

This implementation assumes the values are non-negative.

### 4.5 Why do we use `while`, not `if`?

One removal may not be enough to restore validity.

Example:

```text
nums = [2, 5, 4]
limit = 6
```

When `4` enters, the sum becomes `11`.

- Remove `2`: sum becomes `9`, still invalid.
- Remove `5`: sum becomes `4`, valid.

So we must shrink repeatedly until the condition is restored.

### 4.6 Four common sliding-window goals

| Goal | What to update |
|---|---|
| Longest valid window | Update best after shrinking until valid |
| Smallest valid window | While valid, update best and shrink further |
| Count windows with at most K | Add `right - left + 1` after restoring validity |
| Count windows with exactly K | `at_most(K) - at_most(K - 1)` |

Why does `right - left + 1` count valid windows?

For a fixed `right`, when the window is valid and the condition is monotonic under removing elements from the left, every start position from `left` through `right` gives a valid subarray ending at `right`.

That gives:

\[
right-left+1
\]

valid windows ending at the current `right`.

### 4.7 At most K distinct values

A frequency map allows us to maintain the number of distinct elements inside the current window.

```python
from collections import defaultdict

def count_subarrays_at_most_k_distinct(nums: list[int], k: int) -> int:
    if k < 0:
        return 0

    freq = defaultdict(int)
    left = 0
    distinct = 0
    count = 0

    for right, value in enumerate(nums):
        if freq[value] == 0:
            distinct += 1
        freq[value] += 1

        while distinct > k:
            outgoing = nums[left]
            freq[outgoing] -= 1

            if freq[outgoing] == 0:
                distinct -= 1

            left += 1

        count += right - left + 1

    return count
```

Exactly K distinct:

\[
exactly(K)=atMost(K)-atMost(K-1)
\]

This subtraction technique is useful whenever “exactly K” can be derived as the difference between two “at most” counts.

### 4.8 The invariant

> After the shrinking loop, the current window satisfies the required condition.

The exact condition depends on the problem: sum limit, distinct count, number of odd values, or another constraint.

### 4.9 Complexity

In a standard sliding window:

- `right` moves forward at most `n` times.
- `left` also moves forward at most `n` times.
- Each element enters and leaves the window at most once.

Therefore, the total time is \(O(n)\), not \(O(n^2)\).

- **Time:** \(O(n)\) average, assuming constant-time map operations when a frequency map is used.
- **Extra space:** \(O(1)\) for a simple sum window; \(O(k)\) or \(O(n)\) for a frequency map, depending on the number of distinct values tracked.

### 4.10 When to use

- Contiguous subarray or substring.
- Fixed-size range.
- Longest/shortest range satisfying a condition.
- Count subarrays with at most K distinct/odd elements.
- Sum-based window conditions when values are non-negative.

**Remember:** Expand right to include new elements; shrink left only as much as needed to restore the window condition.

---

## 5. Pattern: Prefix Sum + Hashing

### 5.1 Understand the problem family

Prefix Sum + Hashing is useful when a question asks about a contiguous subarray and the condition depends on its sum.

Common questions:

- Find any subarray with sum `k`.
- Find the longest subarray with sum `k`.
- Count subarrays with sum `k`.
- Find subarrays with sum zero.
- Find subarrays whose sum is divisible by `k`.
- Handle sum conditions when negative numbers are present.

The central idea is to turn a subarray sum into a difference of two prefix sums.

### 5.2 Build the prefix-sum idea

For an array:

```text
nums = [2, 3, 1, 4]
```

Prefix sums are cumulative sums:

```text
Array:         [2, 3, 1, 4]
Prefix sum:     2  5  6  10
```

It is often clearer to include the empty prefix:

```text
Boundary:       0  1  2  3  4
Prefix sum:     0  2  5  6  10
```

Boundary `0` is before the first element. Boundary `i + 1` is after array index `i`.

Define:

\[
prefix[j]=nums[0]+nums[1]+\dots+nums[j-1]
\]

Then the sum from index `left` through `right` is:

\[
\boxed{
sum(left,right)=prefix[right+1]-prefix[left]
}
\]

### 5.3 The bank-balance analogy

Suppose:

- Your balance was 20 at an earlier point.
- Your balance is 35 now.

The change between those points is:

\[
35-20=15
\]

Subarray sums work the same way. If the current prefix sum is `P`, and an earlier prefix sum was `P - k`, then the values between those two boundaries sum to `k`.

Rearrange:

\[
P-previousPrefix=k
\]

Therefore:

\[
\boxed{requiredPrefix=P-k}
\]

This is the key equation.

### 5.4 Why use a hash map?

As we scan the array, we want to quickly answer:

> Have I seen the prefix sum `current_prefix - k` before?

A hash map gives average \(O(1)\) lookup.

The map's value depends on what the question asks us to return.

There are three important versions:

| Goal | Map meaning | Initial value |
|---|---|---|
| Find any subarray | Prefix sum → an index | `{0: -1}` |
| Find longest subarray | Prefix sum → earliest index | `{0: -1}` |
| Count subarrays | Prefix sum → frequency | `{0: 1}` |

Do not mix up the initial values:

- `-1` is a virtual index before the array.
- `1` is the frequency of the empty prefix.

---

### 5.5 Version 1: Find any subarray with sum K

#### Reasoning

At index `i`, let the current prefix sum be `prefix`.

We need an earlier prefix sum equal to:

\[
prefix-k
\]

If the map contains it at index `j`, then:

\[
sum(j+1,i)=k
\]

Store an index for each prefix sum.

#### Python implementation

```python
def find_subarray_sum_k(nums: list[int], k: int) -> tuple[int, int] | None:
    prefix = 0
    seen = {0: -1}

    for i, num in enumerate(nums):
        prefix += num
        required = prefix - k

        if required in seen:
            return seen[required] + 1, i

        # Keep an occurrence for future lookups.
        if prefix not in seen:
            seen[prefix] = i

    return None
```

The earliest occurrence is safe to retain. For finding any subarray, it gives a valid left boundary; for longest subarray, it is essential to maximise the length.

### 5.6 Version 2: Longest subarray with sum K

#### Why keep the earliest occurrence?

Suppose the same prefix sum occurs at index `2` and then again at index `5`.

If the current prefix needs that value:

- Using index `2` gives a longer subarray.
- Using index `5` gives a shorter subarray.

Therefore, store the first occurrence and never overwrite it.

#### Walkthrough

```text
nums = [2, -1, 2]
k = 3
```

| Index | Value | Prefix | Required prefix | Map lookup | Best length |
|---:|---:|---:|---:|---|---:|
| — | — | 0 | — | Initialise `{0: -1}` | 0 |
| 0 | 2 | 2 | -1 | Not found | 0 |
| 1 | -1 | 1 | -2 | Not found | 0 |
| 2 | 2 | 3 | 0 | Found at `-1` | 3 |

The subarray is:

```text
[2, -1, 2]
```

#### Python implementation

```python
def longest_subarray_sum_k(nums: list[int], k: int) -> int:
    prefix = 0
    earliest = {0: -1}
    best = 0

    for i, num in enumerate(nums):
        prefix += num
        required = prefix - k

        if required in earliest:
            best = max(best, i - earliest[required])

        if prefix not in earliest:
            earliest[prefix] = i

    return best
```

### 5.7 Version 3: Count subarrays with sum K

#### Why do we need frequencies instead of indices?

The same prefix sum may occur multiple times.

Every earlier occurrence of `prefix - k` creates a different valid subarray ending at the current index.

Therefore, the map must store the **number of times** each prefix sum has appeared.

At each element:

1. Update the current prefix.
2. Find `prefix - k`.
3. Add its frequency to the answer.
4. Record the current prefix frequency.

The lookup must happen before adding the current prefix. Otherwise, for `k = 0`, we could count an empty subarray.

#### Python implementation

```python
def subarray_sum_count(nums: list[int], k: int) -> int:
    prefix = 0
    freq = {0: 1}
    count = 0

    for num in nums:
        prefix += num

        required = prefix - k
        count += freq.get(required, 0)

        freq[prefix] = freq.get(prefix, 0) + 1

    return count
```

### 5.8 Walkthrough: count subarrays

```text
nums = [1, 1, 1]
k = 2
```

| Value | Prefix | Required (`prefix - 2`) | Frequency found | Count so far |
|---:|---:|---:|---:|---:|
| — | 0 | — | — | 0 |
| 1 | 1 | -1 | 0 | 0 |
| 1 | 2 | 0 | 1 | 1 |
| 1 | 3 | 1 | 1 | 2 |

The two valid subarrays are:

```text
[1, 1] at indices 0..1
[1, 1] at indices 1..2
```

The answer is `2`. At the third value, the current prefix is `3`, so the required earlier prefix is `1`. That prefix has appeared once, which adds one more valid subarray.

### 5.9 Why Prefix Sum handles negative numbers

Consider:

```text
nums = [3, -2, 5, -1]
```

A sliding window cannot reliably decide whether to move `left` based on the current sum:

- Adding a negative value can decrease the sum.
- Removing a negative value can increase the sum.

Prefix sums do not rely on the sum moving in one direction. They rely only on the equation:

\[
subarraySum=currentPrefix-previousPrefix
\]

So Prefix Sum + Hashing works with positive, zero, and negative values.

### 5.10 Complexity

For all three common versions:

- **Time:** \(O(n)\) average, because each element triggers a constant number of hash-map operations.
- **Extra space:** \(O(n)\), because there may be up to `n + 1` distinct prefix sums.

### 5.11 When to use

- Find/count subarrays with a target sum.
- Find the longest subarray with a target sum.
- The array can contain negative values.
- Repeated cumulative sums matter.
- Subarray sum, balance, or difference conditions can be expressed using prefix differences.

**Remember:** `required = current_prefix - k`. Choose whether the map stores an index, earliest index, or frequency based on the required output.

---

## 6. Pattern: Hashing — frequency and lookup

### 6.1 Understand the problem

Sometimes the problem repeatedly asks:

- Have I seen this value before?
- Does the complement exist?
- How many times has this value appeared?
- Which values share the same signature?
- Is a value present in the array?

Searching the entire array repeatedly can lead to \(O(n^2)\) time.

A hash map or hash set lets us perform average \(O(1)\) lookup and insertion.

### 6.2 Build the intuition: Two Sum

Problem:

```text
nums = [2, 7, 11, 4]
target = 9
```

For each value `x`, the value we need is:

\[
complement=target-x
\]

Instead of searching the rest of the array, remember the values already seen in a hash map.

At each index:

1. Calculate the complement.
2. Check whether it exists in the map.
3. If it exists, return the pair.
4. Otherwise, store the current value and index.

### 6.3 Walkthrough

| Index | Value | Required complement | Map before lookup | Decision |
|---:|---:|---:|---|---|
| 0 | 2 | 7 | `{}` | Not found; store `2: 0` |
| 1 | 7 | 2 | `{2: 0}` | Found; return `[0, 1]` |

### 6.4 Python implementation

```python
def two_sum(nums: list[int], target: int) -> list[int]:
    seen = {}

    for i, num in enumerate(nums):
        complement = target - num

        if complement in seen:
            return [seen[complement], i]

        seen[num] = i

    return []
```

### 6.5 Why store after the lookup?

This prevents using the same array element twice.

For example:

```text
nums = [3], target = 6
```

If we inserted `3` before checking for its complement, the map could incorrectly match the current element with itself.

### 6.6 HashSet example: Longest Consecutive Sequence

A set provides fast membership checks.

The key insight is to start counting only at the beginning of a sequence.

For a value `x`:

- If `x - 1` exists, `x` is not the beginning of the sequence.
- If `x - 1` does not exist, `x` is a sequence start.
- Count `x, x + 1, x + 2, ...` while the next value exists.

```python
def longest_consecutive(nums: list[int]) -> int:
    values = set(nums)
    best = 0

    for num in values:
        if num - 1 not in values:
            length = 1
            current = num

            while current + 1 in values:
                current += 1
                length += 1

            best = max(best, length)

    return best
```

Why is this linear on average? A sequence is expanded only from its smallest element. Values in the middle do not start another full scan.

### 6.7 Frequency counting

For frequency questions, a hash map stores:

```text
value → count
```

Python's `Counter` is a convenient implementation:

```python
from collections import Counter

nums = [1, 2, 2, 3, 3, 3]
freq = Counter(nums)

# {1: 1, 2: 2, 3: 3}
```

### 6.8 Complexity

For standard hash-based approaches:

- **Time:** \(O(n)\) average.
- **Extra space:** \(O(n)\).

Worst-case hash-table behaviour can be worse, but average constant-time operations are the usual interview complexity assumption.

### 6.9 When to use

- Complement lookup / Two Sum.
- Detect duplicates.
- Frequency counting.
- Group anagrams by a character-count signature.
- Longest consecutive sequence.
- Membership checks where repeated linear scans would be expensive.

**Remember:** Use a map when you need a relationship such as value → index, value → frequency, or signature → group. Use a set when you mainly need fast membership.

---

## 7. Pattern: Kadane's Algorithm — maximum subarray sum

### 7.1 Understand the problem

Find the contiguous subarray with the largest possible sum.

Example:

```text
nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
```

The maximum-sum subarray is:

```text
[4, -1, 2, 1]
```

Its sum is:

\[
4-1+2+1=6
\]

### 7.2 Start with brute force

One direct approach considers every possible subarray and calculates its sum.

There are \(O(n^2)\) possible subarrays. If each sum is calculated by scanning its elements, the total can become \(O(n^3)\).

Prefix sums can reduce the sum calculation to \(O(1)\) per subarray, giving \(O(n^2)\) overall.

But we can do better by asking a local question at each index.

### 7.3 The key question

Suppose we are at the current value `x`.

Should we:

1. Extend the subarray we were already building?
2. Start a new subarray from `x`?

The only information we need from the previous subarray is its best sum ending at the previous index.

Let:

- `current` = maximum subarray sum that must end at the current position.
- `best` = maximum subarray sum seen anywhere so far.

At each value:

\[
\boxed{
current=\max(nums[i],current+nums[i])
}
\]

Why these two choices?

- `nums[i]`: discard the previous subarray and start fresh.
- `current + nums[i]`: extend the previous best subarray ending immediately before `i`.

Then update:

\[
best=\max(best,current)
\]

### 7.4 Walkthrough

```text
nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
```

| Index | Value | Extend previous | Start fresh | `current` | `best` |
|---:|---:|---:|---:|---:|---:|
| 0 | -2 | — | -2 | -2 | -2 |
| 1 | 1 | -1 | 1 | 1 | 1 |
| 2 | -3 | -2 | -3 | -2 | 1 |
| 3 | 4 | 2 | 4 | 4 | 4 |
| 4 | -1 | 3 | -1 | 3 | 4 |
| 5 | 2 | 5 | 2 | 5 | 5 |
| 6 | 1 | 6 | 1 | 6 | 6 |
| 7 | -5 | 1 | -5 | 1 | 6 |
| 8 | 4 | 5 | 4 | 5 | 6 |

The best sum is `6`.

### 7.5 Python implementation

```python
def max_subarray(nums: list[int]) -> int:
    if not nums:
        raise ValueError("Array must not be empty")

    current = best = nums[0]

    for num in nums[1:]:
        current = max(num, current + num)
        best = max(best, current)

    return best
```

### 7.6 Why initialise with the first element?

Do not initialise both variables to zero if the problem requires a non-empty subarray.

Example:

```text
nums = [-5, -2, -8]
```

The correct answer is `-2`, not `0`.

Initialising with the first element ensures we choose a real non-empty subarray.

### 7.7 The invariant

> `current` is the maximum sum of any subarray that ends exactly at the current index. `best` is the maximum sum across all subarrays processed so far.

This is why retaining only these two values is sufficient.

### 7.8 Complexity

- **Time:** \(O(n)\), one pass.
- **Extra space:** \(O(1)\).

### 7.9 Maximum product subarray: important variation

For maximum product, tracking only the maximum-so-far product is not enough.

A negative value can turn a large negative product into a large positive product.

Example:

```text
nums = [-2, 3, -4]
```

The product of all three values is `24`.

So we track both:

- `current_max`
- `current_min`

At each value, the previous minimum may become the new maximum after multiplying by a negative number.

```python
def max_product_subarray(nums: list[int]) -> int:
    if not nums:
        raise ValueError("Array must not be empty")

    current_max = current_min = best = nums[0]

    for num in nums[1:]:
        if num < 0:
            current_max, current_min = current_min, current_max

        current_max = max(num, current_max * num)
        current_min = min(num, current_min * num)

        best = max(best, current_max)

    return best
```

- **Time:** \(O(n)\)
- **Extra space:** \(O(1)\)

### 7.10 When to use

- Maximum subarray sum.
- Maximum subarray product (with both max and min states).
- Problems asking for the best contiguous segment under an additive or multiplicative objective.

**Remember:** For maximum sum, at every index choose between extending the best subarray ending before it or starting fresh.

---

## 8. Pattern: Sorting-based approach

### 8.1 Understand the idea

Sometimes an array looks difficult because its elements are unordered.

Sorting can reveal a structure that makes the problem easier.

Common examples:

- Merge overlapping intervals.
- 3Sum / 4Sum.
- Duplicate detection.
- Sort + greedy sweep problems.

Sorting is not the answer by itself. It is a preprocessing step that makes a simpler invariant possible.

### 8.2 Example: Merge overlapping intervals

Input:

```text
intervals = [[1, 3], [2, 6], [8, 10], [15, 18]]
```

We need to combine intervals that overlap.

### 8.3 Why sort by start time?

Without sorting, a later interval might overlap with an earlier interval that we have not processed yet.

After sorting by start:

```text
[1, 3], [2, 6], [8, 10], [15, 18]
```

we can process intervals from left to right.

The key question becomes:

> Does the next interval start before or at the end of the last merged interval?

If yes, merge them. If not, append a new interval.

### 8.4 The merge condition

Let the last interval in the result be:

```text
[last_start, last_end]
```

The next interval is:

```text
[start, end]
```

They overlap when:

\[
start\leq lastEnd
\]

The merged interval becomes:

\[
[lastStart,\max(lastEnd,end)]
\]

If `start > lastEnd`, the intervals are separate.

### 8.5 Walkthrough

| Current interval | Comparison | Action | Result |
|---|---|---|---|
| `[1, 3]` | First interval | Append | `[[1, 3]]` |
| `[2, 6]` | `2 <= 3` | Merge; new end is 6 | `[[1, 6]]` |
| `[8, 10]` | `8 > 6` | Append | `[[1, 6], [8, 10]]` |
| `[15, 18]` | `15 > 10` | Append | `[[1, 6], [8, 10], [15, 18]]` |

### 8.6 Python implementation

```python
def merge_intervals(intervals: list[list[int]]) -> list[list[int]]:
    if not intervals:
        return []

    intervals.sort(key=lambda interval: interval[0])

    merged = [intervals[0]]

    for start, end in intervals[1:]:
        last_end = merged[-1][1]

        if start <= last_end:
            merged[-1][1] = max(last_end, end)
        else:
            merged.append([start, end])

    return merged
```

### 8.7 Complexity

For `n` intervals:

- Sorting: \(O(n\log n)\).
- Merging pass: \(O(n)\).
- Output: \(O(n)\) in the worst case.

Overall time:

\[
O(n\log n)
\]

### 8.8 Sorting + two pointers: 3Sum

Sorting is also useful when searching for triplets.

After sorting:

1. Fix one element.
2. Search for two values whose sum is the negative of the fixed value.
3. Use opposite-direction pointers.
4. Skip duplicate values to avoid repeated triplets.

The overall time is \(O(n^2)\), after \(O(n\log n)\) sorting.

### 8.9 When to use

- Interval overlap and merging.
- 3Sum / 4Sum.
- Pair problems where sorting unlocks two pointers.
- Problems where order is not important but relative sorted order is useful.
- Greedy algorithms that process elements in sorted order.

**Remember:** Ask whether sorting first makes the remaining problem monotonic or allows a one-pass greedy sweep.

---

## 9. Pattern: Matrix traversal

### 9.1 Understand the structure

A matrix is a two-dimensional array.

Each cell is identified by:

```text
matrix[row][column]
```

Many matrix problems are not fundamentally new algorithms. They are array traversal problems with two coordinates and boundary management.

Common tasks:

- Rotate a matrix.
- Traverse in spiral order.
- Search a row-and-column sorted matrix.
- Traverse rows or columns systematically.

### 9.2 Search in a row-and-column sorted matrix

Suppose every row is sorted from left to right and every column is sorted from top to bottom.

Example:

```text
1  4  7
2  5  8
3  6  9
```

Target:

```text
5
```

### 9.3 Why start at the top-right corner?

At the top-right cell, two directions give useful information:

- Moving left gives smaller values.
- Moving down gives larger values.

Start at `7`.

- `7 > 5`: everything below `7` in the same column is even larger, so discard the column by moving left.
- At `4`, `4 < 5`: everything to the left in that row is even smaller, so discard that row by moving down.
- At `5`, found.

### 9.4 Walkthrough

| Position | Value | Comparison | Movement |
|---|---:|---|---|
| `(0, 2)` | 7 | Too large | Left |
| `(0, 1)` | 4 | Too small | Down |
| `(1, 1)` | 5 | Equal | Found |

### 9.5 Python implementation

```python
def search_sorted_matrix(matrix: list[list[int]], target: int) -> bool:
    if not matrix or not matrix[0]:
        return False

    rows, cols = len(matrix), len(matrix[0])

    row = 0
    col = cols - 1

    while row < rows and col >= 0:
        value = matrix[row][col]

        if value == target:
            return True

        if value > target:
            col -= 1
        else:
            row += 1

    return False
```

Every step eliminates one complete row or column.

- **Time:** \(O(m+n)\)
- **Extra space:** \(O(1)\)

### 9.6 Rotate a square matrix 90 degrees clockwise

The transpose-plus-reverse method below assumes an `n × n` square matrix.

A common in-place method:

1. Transpose the matrix.
2. Reverse each row.

Transpose means:

\[
matrix[i][j]\leftrightarrow matrix[j][i]
\]

For example:

```text
Before transpose:      After transpose:

1  2  3                1  4  7
4  5  6                2  5  8
7  8  9                3  6  9
```

Reverse each row:

```text
7  4  1
8  5  2
9  6  3
```

Python:

```python
def rotate_clockwise(matrix: list[list[int]]) -> None:
    n = len(matrix)

    # Transpose across the main diagonal.
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]

    # Reverse each row.
    for row in matrix:
        row.reverse()
```

### 9.7 Spiral traversal: boundary thinking

Maintain four boundaries:

- `top`
- `bottom`
- `left`
- `right`

Traverse:

1. Top row, left to right.
2. Right column, top to bottom.
3. Bottom row, right to left, if it still exists.
4. Left column, bottom to top, if it still exists.

After traversing a boundary, move it inward.

The checks before traversing the bottom row and left column prevent duplicate visits when only one row or one column remains.

### 9.8 When to use

- 2D traversal.
- Spiral order.
- Matrix rotation.
- Search in a matrix with row/column ordering.
- Problems where each movement can eliminate a row or column.

**Remember:** Write down the row and column boundaries before coding. Most matrix bugs are off-by-one errors or repeated visits.

---

## 10. Pattern: Merge sort trick — count while sorting

### 10.1 Understand the problem

Some array problems ask us to count pairs satisfying a relationship between indices and values.

Example: Count inversions.

A pair `(i, j)` is an inversion when:

\[
i<j \quad\text{and}\quad nums[i]>nums[j]
\]

For:

```text
[2, 4, 1, 3]
```

The inversions are:

```text
(2, 1)
(4, 1)
(4, 3)
```

Total:

```text
3
```

### 10.2 Start with brute force

Check every pair:

```python
for i in range(n):
    for j in range(i + 1, n):
        if nums[i] > nums[j]:
            count += 1
```

There are \(O(n^2)\) pairs.

Can sorting help us count many pairs at once?

### 10.3 Build the merge-sort intuition

Merge sort divides the array into two halves, sorts each half, and merges them.

Suppose the two halves are already sorted:

```text
Left  = [2, 4]
Right = [1, 3]
```

During merging, compare the smallest remaining values.

First compare:

```text
2 vs 1
```

Since `1` is smaller, it must be placed next in the merged array.

But notice something important:

- Left is sorted.
- If `1 < 2`, then `1` is also smaller than every remaining value in the left half.
- Therefore, `1` forms an inversion with both `2` and `4`.

We count both at once.

If the current left pointer is `i` and the left half ends at `mid`, the number of new inversions is:

\[
mid-i+1
\]

This is the optimisation.

### 10.4 Walkthrough

```text
Left  = [2, 4]
Right = [1, 3]
```

| Comparison | Value selected | Inversions added | Total |
|---|---:|---:|---:|
| `2` vs `1` | 1 | 2 (with 2 and 4) | 2 |
| `2` vs `3` | 2 | 0 | 2 |
| `4` vs `3` | 3 | 1 (with 4) | 3 |
| Right exhausted | Append 4 | 0 | 3 |

Merged array:

```text
[1, 2, 3, 4]
```

Total inversions:

\[
2+1=\boxed{3}
\]

### 10.5 Python implementation

```python
def count_inversions(nums: list[int]) -> int:
    arr = nums[:]
    temp = [0] * len(arr)

    def merge_sort(left: int, right: int) -> int:
        if left >= right:
            return 0

        mid = (left + right) // 2

        count = merge_sort(left, mid)
        count += merge_sort(mid + 1, right)

        i = left
        j = mid + 1
        write = left

        while i <= mid and j <= right:
            if arr[i] <= arr[j]:
                temp[write] = arr[i]
                i += 1
            else:
                temp[write] = arr[j]
                count += mid - i + 1
                j += 1

            write += 1

        while i <= mid:
            temp[write] = arr[i]
            i += 1
            write += 1

        while j <= right:
            temp[write] = arr[j]
            j += 1
            write += 1

        arr[left:right + 1] = temp[left:right + 1]
        return count

    return merge_sort(0, len(arr) - 1)
```

This implementation copies the input first, so it does not modify the caller's list.

### 10.6 Why is this \(O(n\log n)\)?

Merge sort has:

- \(O(\log n)\) levels of recursive division.
- \(O(n)\) work across each merge level.

Counting inversions adds only constant work per merge comparison, plus the number of inversions counted.

Therefore:

- **Time:** \(O(n\log n)\)
- **Extra space:** \(O(n)\)

### 10.7 Variations

The same general idea appears in:

- Count Inversions.
- Reverse Pairs.
- Count of smaller numbers after self.

The comparison condition changes, so the counting logic may require a separate pointer pass or a modified merge. Do not assume the inversion condition can be copied unchanged.

### 10.8 The invariant

> During merge, both halves are sorted. When a right-side value is smaller than the current left-side value, it is smaller than every remaining value in the left half.

That sorted-order fact is what allows us to count multiple pairs at once.

**Remember:** Use merge sort when the problem asks to count ordered pairs and the sorted halves let one comparison account for many pairs.

---

## 11. Pattern: Moore's Voting — Majority Element

### 11.1 Understand the problem

Find the element that appears more than half the time.

For an array of length `n`, a majority element appears more than:

\[
\frac{n}{2}
\]

times.

Example:

```text
[2, 2, 1, 1, 2, 2, 2]
```

The majority element is `2`.

### 11.2 Start with frequency counting

A hash map can count every value's frequency in \(O(n)\) time and \(O(n)\) space.

But if the problem asks for \(O(1)\) extra space, we need another way.

### 11.3 Build the cancellation intuition

Imagine pairing different values and cancelling both.

If a value occurs more than half the time, it cannot be completely cancelled by all the other values combined.

Therefore, a majority candidate must survive the cancellation process.

Maintain:

- `candidate`
- `count`

For each value:

- If `count == 0`, choose the current value as the new candidate.
- If the current value equals the candidate, increment `count`.
- Otherwise, decrement `count`.

### 11.4 Walkthrough

```text
arr = [2, 2, 1, 1, 2, 2, 2]
```

| Value | Candidate before | Count before | Action | Count after |
|---:|---:|---:|---|---:|
| 2 | — | 0 | Select 2 | 1 |
| 2 | 2 | 1 | Same value | 2 |
| 1 | 2 | 2 | Cancel | 1 |
| 1 | 2 | 1 | Cancel | 0 |
| 2 | 2 | 0 | Select 2 | 1 |
| 2 | 2 | 1 | Same value | 2 |
| 2 | 2 | 2 | Same value | 3 |

Candidate:

```text
2
```

### 11.5 Python implementation

```python
def majority_element(nums: list[int]) -> int:
    candidate = None
    count = 0

    for num in nums:
        if count == 0:
            candidate = num

        if num == candidate:
            count += 1
        else:
            count -= 1

    # Verify because a majority element may not be guaranteed.
    if nums.count(candidate) > len(nums) // 2:
        return candidate

    raise ValueError("No majority element exists")
```

The verification uses another linear scan. If the problem guarantees that a majority element exists, this verification pass is not necessary.

### 11.6 Why does a majority survive?

A majority element appears more than all other values combined.

Each cancellation removes one candidate occurrence and one non-candidate occurrence. The majority has more occurrences than all other values together, so it cannot be fully eliminated.

### 11.7 Complexity

- **Time:** \(O(n)\), plus one verification pass if needed.
- **Extra space:** \(O(1)\).

### 11.8 Extension: More than N/3

If an element must appear more than `n/3` times, there can be at most two such elements.

Reason: three different values each appearing more than `n/3` times would require more than `n` total positions.

That leads to an extension with two candidates and two counters, followed by verification.

### 11.9 The invariant

> The candidate and count represent the unmatched vote balance after cancelling pairs of different values.

The candidate is not automatically guaranteed to be the majority unless the problem states that one exists or we verify it.

**Remember:** Cancellation finds a candidate in constant space. Verification confirms whether the candidate is actually a majority.

---

## 12. Pattern: Cyclic Sort

### 12.1 Understand the problem family

Cyclic Sort is useful when:

- There are `n` positions.
- Values belong to a known range such as `1..n` or `0..n-1`.
- Each value has a natural destination index.

Examples:

- Missing Number.
- Find All Numbers Disappeared in an Array.
- Find All Duplicates in an Array.
- Set Mismatch.
- First Missing Positive.

### 12.2 Build the correct-position idea

Suppose values are in the range:

```text
1..n
```

Then each value `x` belongs at index:

\[
correctIndex=x-1
\]

For example:

| Value | Correct index |
|---:|---:|
| 1 | 0 |
| 2 | 1 |
| 3 | 2 |
| 4 | 3 |
| 5 | 4 |

Instead of sorting by repeatedly comparing nearby elements, send every value directly to its correct position.

### 12.3 The locker analogy

Imagine lockers numbered `1` through `n` and bags labelled with those numbers.

- Pick up the bag at the current position.
- Send it to the locker matching its label.
- Swap out whatever was in that locker.
- Continue placing the displaced bag.
- Move forward only when the current position contains the correct value or a duplicate.

### 12.4 Walkthrough

```text
arr = [3, 1, 5, 4, 2]
```

Correct index = `value - 1`.

| Step | Current array | Value at index 0 | Correct position | Action |
|---:|---|---:|---:|---|
| 1 | `[3, 1, 5, 4, 2]` | 3 | 2 | Swap index 0 and 2 |
| 2 | `[5, 1, 3, 4, 2]` | 5 | 4 | Swap index 0 and 4 |
| 3 | `[2, 1, 3, 4, 5]` | 2 | 1 | Swap index 0 and 1 |
| 4 | `[1, 2, 3, 4, 5]` | 1 | 0 | Correct; advance |

Result:

```text
[1, 2, 3, 4, 5]
```

### 12.5 Python implementation — values in 1..n

```python
def cyclic_sort(nums: list[int]) -> None:
    i = 0
    n = len(nums)

    while i < n:
        value = nums[i]

        # This version assumes every value is in 1..n.
        correct = value - 1

        if nums[i] != nums[correct]:
            nums[i], nums[correct] = nums[correct], nums[i]
        else:
            i += 1
```

Why check `nums[i] != nums[correct]` before swapping?

Because duplicates may exist. If the correct destination already contains the same value, swapping would not change the array and the loop would never make progress. Advancing avoids an infinite loop.

### 12.6 Find missing and duplicate values

After placing values:

- If `nums[i] != i + 1`, then value `i + 1` is missing from its position.
- The value currently at `nums[i]` is a duplicate or misplaced value, depending on the exact problem guarantees.

Example:

```text
arr = [1, 2, 2, 4]
```

Index `2` should contain `3`, but contains `2`.

So:

```text
Missing = 3
Duplicate = 2
```

### 12.7 First Missing Positive: range trick

For an array of length `n`, the first missing positive must lie in the range:

\[
1 \text{ through } n+1
\]

Why?

- If all values `1..n` are present, the answer is `n+1`.
- Otherwise, the answer is one of `1..n`.

So values outside `1..n` can be ignored during placement.

```python
def first_missing_positive(nums: list[int]) -> int:
    n = len(nums)
    i = 0

    while i < n:
        value = nums[i]

        if 1 <= value <= n and nums[value - 1] != value:
            nums[i], nums[value - 1] = nums[value - 1], nums[i]
        else:
            i += 1

    for i, value in enumerate(nums):
        if value != i + 1:
            return i + 1

    return n + 1
```

### 12.8 Why is this \(O(n)\) despite the while loop?

Every successful swap puts at least one value into its final position.

A value already in the correct position does not need another swap. Once a position is correct, the algorithm moves on.

There are at most \(O(n)\) useful placements, so the total number of swaps is linear.

- **Time:** \(O(n)\)
- **Extra space:** \(O(1)\), because the input is modified in place.

### 12.9 The invariant

> When the algorithm advances past an index, that index contains its correct value or a value that cannot be placed there because the required value is already present elsewhere.

The exact interpretation depends on the problem's constraints.

### 12.10 When to use

- Values in range `1..n` or `0..n-1`.
- Missing or duplicate numbers.
- In-place placement with \(O(1)\) extra space.
- First Missing Positive, using the range restriction.

**Remember:** Every value has a home. Place it there; then inspect the positions that remain incorrect.

---

## 13. Pattern: Fast and slow pointers on an array — Floyd's cycle detection

### 13.1 Understand the problem

A classic example:

> An array contains `n + 1` integers, and every value is in the range `1..n`. At least one value is repeated. Find a duplicate without modifying the array and using \(O(1)\) extra space.

Example:

```text
nums = [3, 1, 3, 4, 2]
```

Cyclic Sort could place the values correctly, but it modifies the input. The problem forbids that.

We need a different way to exploit the duplicate structure.

### 13.2 Reinterpret the array as a linked list

Treat each index as a node.

The value at an index tells us the next index:

\[
next(i)=nums[i]
\]

Example:

```text
Index:  0  1  2  3  4
Value:  3  1  3  4  2
```

Following the pointers:

```text
0 → 3 → 4 → 2 → 3 → 4 → 2 → ...
```

A cycle appears.

Why must there be a cycle? There are `n + 1` possible starting positions (indices `0..n`) but only `n` possible next values (`1..n`). With a repeated destination, the pointer chain eventually revisits a state.

The duplicate value corresponds to the entrance of the cycle.

### 13.3 Why use slow and fast pointers?

This is the same idea as detecting a cycle in a linked list:

- `slow` moves one pointer step.
- `fast` moves two pointer steps.

If a cycle exists, the fast pointer eventually catches the slow pointer inside the cycle.

Then reset one pointer to the starting position and move both one step at a time. They meet at the cycle entrance.

### 13.4 Walkthrough

```text
nums = [3, 1, 3, 4, 2]
```

Pointer transition is:

```text
i → nums[i]
```

The index chain is:

```text
0 → 3 → 4 → 2
        ↑       |
        └───────┘
```

**Phase 1 — find a meeting point**

| Move | Slow | Fast |
|---:|---:|---:|
| Start | 0 | 0 |
| 1 | 3 | 4 |
| 2 | 4 | 3 |
| 3 | 2 | 2 |

They meet at index `2`, which is inside the cycle.

**Phase 2 — find the entrance**

Reset `slow` to index `0`, and move both pointers one step at a time:

| Move | Slow | Fast |
|---:|---:|---:|
| Start of phase 2 | 0 | 2 |
| 1 | 3 | 3 |

They meet at index `3`, the cycle entrance. The repeated value is `3`.

### 13.5 Python implementation

```python
def find_duplicate(nums: list[int]) -> int:
    # Phase 1: find a meeting point inside the cycle.
    slow = 0
    fast = 0

    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]

        if slow == fast:
            break

    # Phase 2: find the entrance of the cycle.
    slow = 0

    while slow != fast:
        slow = nums[slow]
        fast = nums[fast]

    return slow
```

This is the standard index-chain formulation for the stated `1..n` duplicate-number constraints.

### 13.6 Complexity

- **Time:** \(O(n)\)
- **Extra space:** \(O(1)\)
- **Input:** Not modified.

### 13.7 Why does the second phase work?

Let:

- `a` be the distance from the start to the cycle entrance.
- `b` be the distance from the entrance to the meeting point.
- `c` be the remaining cycle length from the meeting point back to the entrance.

When fast and slow meet, fast has travelled twice as far as slow. The distance difference is a whole number of cycle lengths.

This gives the property that moving one pointer from the start and the other from the meeting point at the same speed makes them meet at the cycle entrance.

The important takeaway is not to memorise the algebra separately from the structure:

- First phase finds a point inside the cycle.
- Second phase finds the cycle entrance.

### 13.8 When to use

- Find the Duplicate Number under the `n + 1` values in `1..n` constraint.
- The input must remain unchanged.
- Extra space must be \(O(1)\).
- The array can be reinterpreted as a deterministic pointer chain.

### 13.9 Cyclic Sort vs Floyd

| Requirement | Cyclic Sort | Floyd |
|---|---|---|
| Can modify input? | Yes | No |
| Extra space | \(O(1)\) | \(O(1)\) |
| Main idea | Put each value in its correct index | Follow index links and find a cycle |
| Typical output | May identify several missing/duplicate values | One duplicate under the specific constraints |
| Constraint | Values map to known destination indices | `n + 1` values in `1..n`, at least one duplicate |

**Remember:** Cyclic Sort places values. Floyd follows the index chain created by the values.

---

# Part III — Choosing between subarray patterns

## 14. Kadane's vs Prefix Sum + Hashing vs Sliding Window

All three can appear in problems that mention subarrays. The word *subarray* alone does not identify the correct pattern.

The key is the required result.

| Question | Kadane's | Prefix + Hashing | Sliding Window |
|---|---|---|---|
| Main goal | Optimise max/min sum | Match or count an exact prefix difference | Maintain a range satisfying a condition |
| Exact sum K? | No | Yes | Sometimes, under suitable constraints |
| Count subarrays? | No | Yes | Yes, for monotonic window conditions |
| Can handle negative values? | Yes | Yes | Sum-based shrink/expand logic usually cannot |
| Maintains | Best subarray ending here | Previous prefix information | Current contiguous window |
| Typical time | \(O(n)\) | \(O(n)\) average | \(O(n)\) |
| Extra space | \(O(1)\) | \(O(n)\) | \(O(1)\) or map-sized |

### 14.1 Decision examples

| Problem wording | Think about |
|---|---|
| Maximum subarray sum | Kadane's |
| Count subarrays with sum = K | Prefix Sum + Hashing |
| Longest subarray with sum = K, negatives possible | Prefix Sum + Hashing |
| Longest subarray with sum at most K, non-negative values | Sliding Window |
| Maximum sum of a fixed-size subarray | Fixed Sliding Window |
| Maximum product subarray | Kadane-style max/min tracking |

### 14.2 The common trap

Using a sum-based sliding window for negative values.

Why it fails:

- Adding an element can decrease the window sum.
- Removing an element can increase the window sum.
- The pointer movement is no longer justified by the current sum.

Use Prefix Sum + Hashing when exact-sum or count conditions must work with negative values.

**One-line memory:**

- **Kadane:** best contiguous total.
- **Prefix:** exact relationship between two cumulative totals.
- **Sliding Window:** maintain a valid contiguous range.

---

# Part IV — Pattern selection and connections

## 15. Quick pattern navigation

| Situation | First pattern to consider |
|---|---|
| Find max/min/count in one pass | Linear Scan |
| Pair/triplet sum in sorted array | Two Pointers |
| Remove duplicates or elements in place | Same-direction Two Pointers |
| Contiguous range with a shrinkable condition | Sliding Window |
| Subarray sum = K / count target-sum subarrays | Prefix Sum + Hashing |
| Complement, duplicate, frequency, membership | Hashing |
| Maximum/minimum subarray sum | Kadane's |
| Overlapping intervals / k-sum | Sorting-Based |
| Spiral / rotate / sorted matrix search | Matrix Traversal |
| Count pairs across sorted halves | Merge Sort Trick |
| Majority element > n/2 | Moore's Voting |
| Values in range 1..n, missing / duplicate | Cyclic Sort |
| Find one duplicate without modifying array | Floyd's Cycle Detection |

---

## 16. Decision flowchart

```mermaid
flowchart TD
    A([Array Problem]) --> B{Contiguous subarray?}

    B -->|Yes| C{What is required?}
    C -->|Maximum or minimum sum| D[Kadane's Algorithm]
    C -->|Fixed size K| E[Fixed Sliding Window]
    C -->|Longest or shortest valid range| F{Are values non-negative?}
    F -->|Yes| G[Dynamic Sliding Window]
    F -->|No| H[Prefix Sum + Hashing]
    C -->|Exact sum or count| H

    B -->|No| I{Pairs or triplets?}
    I -->|Yes| J{Sorted or can sort?}
    J -->|Yes| K[Two Pointers]
    J -->|No| L[Hashing]

    I -->|No| M{Values in known range 1..n?}
    M -->|Yes, can modify| N[Cyclic Sort]
    M -->|Yes, read-only duplicate problem| O[Floyd Fast / Slow]
    M -->|No| P{Other structure?}

    P -->|Majority > n/2| Q[Moore's Voting]
    P -->|Matrix| R[Matrix Traversal]
    P -->|Count ordered pairs| S[Merge Sort Trick]
    P -->|Need ordering first| T[Sorting-Based]
    P -->|One-pass best-so-far| U[Linear Scan]
```

---

## 17. Cross-topic connections

A problem may have multiple valid techniques. Keep one primary home in your study plan, but understand the alternatives.

| Problem | Primary home | Connection |
|---|---|---|
| Replace Elements with Greatest on Right | Linear Scan | Right-to-left suffix maximum |
| Leaders in an Array | Linear Scan | Suffix maximum; not necessarily a stack problem |
| Product of Array Except Self | Linear Scan | Prefix and suffix products |
| Is Subsequence | Two Pointers | Same-direction scan over two sequences |
| Remove Element | Two Pointers | Slow/fast in-place writing |
| Trapping Rain Water | Two Pointers | Opposite pointers with left/right maximums; also monotonic stack |
| Sort Colors | Two Pointers | Dutch National Flag with three regions |
| Best Time to Buy and Sell Stock | Linear Scan / Sliding Window view | Track minimum price seen so far |
| Equilibrium Point / Pivot Index | Prefix Sum | Compare left and right totals |
| Subarray sum = K / XOR = K / zero-sum | Prefix Sum + Hashing | Cumulative state and lookup |
| Longest Consecutive Sequence | Hashing | Set membership from sequence starts |
| Maximum Product Subarray | Kadane's variation | Track both maximum and minimum products |
| 3Sum / 4Sum | Sorting-Based | Sort, then apply two pointers |
| Merge Overlapping Intervals | Sorting-Based | Sort by start and merge in one pass |
| Sliding Window Maximum | Sliding Window | Monotonic deque; the deque is the key structure |

### 17.1 Problems whose primary home is another topic

| Problem | Primary topic | Why |
|---|---|---|
| Unique Paths | Dynamic Programming | Number of paths through a grid |
| Single Number | Bit Manipulation | XOR cancellation |
| Pow(x, n) | Binary Exponentiation / Recursion | Exponentiation by squaring |
| Encode and Decode Strings | Strings | Serialization and parsing |
| Search a 2D Matrix (fully sorted as 1D) | Binary Search | Matrix can be mapped to a sorted one-dimensional range |
| Sliding Window Maximum | Stack & Queue | Monotonic deque |
| Top K Frequent Elements | Heap | Min-heap of size K is a common interview approach |
| Valid Anagram / Isomorphic Strings | Strings + Hashing | Character frequency or mapping |

### 17.2 Range-1..n problems

| Problem | Preferred idea |
|---|---|
| Missing Number / All Disappeared Numbers | Cyclic Sort or index marking, depending on constraints |
| Find All Duplicates | Cyclic Sort / index placement |
| Set Mismatch | Cyclic Sort |
| First Missing Positive | Cyclic placement with range checks |
| Find the Duplicate Number | Floyd when input must remain unchanged |

---

# Part V — Final problem-solving checklist

## 18. Before writing code

Ask these questions:

1. **What is the required output?**  
   One value, a pair, a range, a count, or a modified array?

2. **Is the input sorted?**  
   Sorted order may unlock binary search or two pointers.

3. **Is the question about a contiguous range?**  
   Consider Sliding Window, Prefix Sum, or Kadane's based on the exact requirement.

4. **Can values be negative?**  
   This is especially important for sum-based sliding windows.

5. **Can I maintain a small amount of state while scanning?**  
   Consider Linear Scan, Hashing, or Kadane's.

6. **Can sorting reveal a useful order?**  
   Consider Sorting + Two Pointers or a greedy sweep.

7. **Are values restricted to a known index range?**  
   Consider Cyclic Sort or Floyd, depending on whether mutation is allowed.

8. **Can I state the invariant in one sentence?**  
   If not, pause before coding. The invariant explains why the next pointer move or update is safe.

---

# Suggested practice order

Build intuition from the simpler state-maintenance patterns toward the more specialised techniques.

| Order | Pattern | Suggested starting problems |
|---:|---|---|
| 1 | Linear Scan | Find Maximum, Best Time to Buy and Sell Stock |
| 2 | Opposite-direction Two Pointers | Two Sum II |
| 3 | Same-direction Two Pointers | Remove Duplicates from Sorted Array, Remove Element |
| 4 | Fixed Sliding Window | Maximum Sum Subarray of Size K |
| 5 | Dynamic Sliding Window | Longest Subarray with Sum at Most K (non-negative values) |
| 6 | Prefix Sum + Hashing | Subarray Sum Equals K |
| 7 | Hashing | Two Sum, Longest Consecutive Sequence |
| 8 | Kadane's | Maximum Subarray |
| 9 | Sorting-Based | Merge Intervals, 3Sum |
| 10 | Matrix Traversal | Search a Sorted Matrix, Rotate Image, Spiral Matrix |
| 11 | Merge Sort Trick | Count Inversions |
| 12 | Moore's Voting | Majority Element |
| 13 | Cyclic Sort | Find All Numbers Disappeared in an Array |
| 14 | Floyd's Cycle Detection | Find the Duplicate Number |

> **The objective is not to memorise fourteen templates.** It is to identify what information the problem lets you reuse: a running best, sorted order, a valid window, cumulative sums, a hash lookup, a correct index, or a cancellation property.
