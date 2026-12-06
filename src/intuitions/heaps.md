# Heaps — Detailed Intuition Playbook

> **Learning goal:** Understand *when* a priority queue is the right tool — and *why* the counter-intuitive choices (min-heap for K largest, max-heap for the lower half of a median) work — before memorising templates.
>
> **Study sequence:** Understand the problem → build a brute-force idea → find the repeated work → derive the heap insight → dry run → implement → analyse.

---

# How to use these notes

Every pattern follows the same learning path:

| Step | Question to answer |
|---|---|
| 1. Understand | What exactly must the problem return? |
| 2. Recognise | What clue suggests a heap (a *repeatedly updated* min/max)? |
| 3. Brute force | How would we solve it with sorting or full scans? |
| 4. Find the bottleneck | What work are we repeating, and is the data streaming? |
| 5. Build intuition | Which extreme do we need fast access to, and what do we discard? |
| 6. Walk through | Can we trace the heap (root → leaves) after every operation? |
| 7. State the invariant | What must always be true at the root? |
| 8. Implement | Can we translate each reasoning step into code? |
| 9. Analyse | Why is the complexity what it is (amortised, heap size k vs n)? |
| 10. Extend | Which related problems use the same idea? |

**Reading rule:** Do not skip directly to the code. Predict the next heap root during each walkthrough before reading the answer.

---

# Part I — Heap fundamentals: why the root is all you need

## 1. What a heap actually is

A heap is a **complete binary tree** with one promise:

- **Min-heap:** every parent ≤ its children, so the minimum is always at the root.
- **Max-heap:** every parent ≥ its children, so the maximum is always at the root.

That is the *only* ordering guarantee. Siblings are unordered, and the whole tree is only partially sorted.

Because the tree is complete, it lives happily inside a plain array with no pointers:

| Relation | Formula (0-indexed) |
|---|---|
| Parent of `i` | `(i - 1) // 2` |
| Left child of `i` | `2*i + 1` |
| Right child of `i` | `2*i + 2` |

**The triage-room analogy:** an emergency room does not serve patients in arrival order. The most critical patient goes next, no matter when they arrived. The heap is the receptionist who can always name that patient instantly.

## 2. The two operations that make everything work

| Operation | What happens | Cost |
|---|---|---:|
| `push(x)` | Append `x` at the end, then **sift up** while it beats its parent | \(O(\log n)\) |
| `pop()` | Remove the root, move the last element to the root, then **sift down** the smaller path | \(O(\log n)\) |
| `peek()` | Read the root | \(O(1)\) |

Why sift up/down costs only \(O(\log n)\): each swap moves one level, and a complete tree of `n` nodes has height \(\lfloor \log_2 n \rfloor\).

### The single most useful fact about sift down

A sift-down comparison only looks at the two children of one node. So **most of the array is never touched** by an operation. This is the whole reason a heap can process `n` pushes and pops in \(O(n \log n)\) while a sorted array needs \(O(n)\) per insertion to make room.

## 3. Recognising a heap problem

Look for one of these signals:

- "K largest / smallest / most frequent / closest" — a bounded window on an extreme.
- "merge K sorted ..." — many sorted sources, one output.
- "running / streaming median" — the middle of data that keeps arriving.
- "repeatedly take the two cheapest / most frequent" — greedy choice after every update.
- "shortest path, non-negative weights" — always expand the closest frontier node.

The common thread: **you need a min or max that changes as the data changes.** If you need *all* elements in order once and never update, sorting is simpler and faster in practice.

### Heap vs sorting — the decision in one table

| Need | Use | Cost |
|---|---|---|
| All n elements ordered, once | Sort | \(O(n \log n)\) |
| Only K extreme elements, K ≪ n | Size-K heap | \(O(n \log k)\) |
| Min/max while data streams in | Heap | \(O(\log n)\) per insert |
| Sorted output from K sorted lists | Min-heap of K heads | \(O(n \log k)\) |

---

# Part II — The patterns

## 4. Pattern: Top K Elements (size-K heap)

### 4.1 Understand the problem

Given a stream or array of `n` numbers and an integer `k`, find the `k` largest elements (or the kth largest, which is the root of the kept set).

Example:

```text
arr = [4, 1, 7, 3, 9, 2], k = 3
Answer: the 3 largest are {4, 7, 9}; the 3rd largest is 4.
```

Note the wording: kth **largest**, not the element at index k. For `[4,1,7,3,9,2]` sorted descending is `[9,7,4,3,2,1]`, so the 3rd largest is `4`.

### 4.2 Brute force

Sort everything and read off the top k.

- Time: \(O(n \log n)\), space \(O(n)\) (or \(O(1)\) with in-place sort).

If `k = 3` and `n = 10,000,000`, sorting a million times more data than needed is pure waste. For a **stream**, brute force is even worse: re-sort after every insertion, \(O(n \log n)\) per query.

### 4.3 The bottleneck

We are paying to maintain a *total order over all n elements* when the answer only depends on the boundary between "kept" and "discarded": the **weakest kept element**.

### 4.4 The key intuition (the counter-intuitive part)

To keep the k **largest**, use a **min**-heap of size k.

Why? The only question the algorithm ever asks is: *"does the new element beat the weakest element I'm currently keeping?"* That weakest element is the **minimum** of the kept set, so you want \(O(1)\) access to the minimum — a min-heap.

**Talent-show analogy:** you are a judge keeping only the top 3 acts. Every new act is compared against your worst kept act. If they are better, the worst act is evicted. You never need to rank the top 3 among themselves.

- If `heap.size < k`: push.
- Else if `x > heap.peek()`: pop the root (the weakest), push `x`.
- Else: discard `x` — it cannot be in the top k, and neither can anything smaller seen later.

<details>
<summary><strong>What if we used a max-heap of size k for k largest?</strong></summary>

We would have fast access to the *best* kept element, which is useless: the eviction decision needs the *worst* kept element. A max-heap would force us to scan all k elements to find the evictee — \(O(k)\) per step instead of \(O(\log k)\). The extreme you need fast access to is the one you might **remove**.
</details>

### 4.5 Visual walkthrough

```text
arr = [4, 1, 7, 3, 9, 2], k = 3
Min-heap shown as [root, ...]; root = weakest kept element.

Read 4:  size 0 < 3 → push.        Heap: [4]
Read 1:  size 1 < 3 → push.        Heap: [1, 4]
Read 7:  size 2 < 3 → push.        Heap: [1, 4, 7]
Read 3:  size 3 = k, 3 > root 1
         → pop 1, push 3.          Heap: [3, 4, 7]
Read 9:  size 3 = k, 9 > root 3
         → pop 3, push 9.          Heap: [4, 9, 7]  (root 4)
Read 2:  2 < root 4 → discard.     Heap: [4, 9, 7]

Kept: {4, 7, 9} — the 3 largest. Root 4 = 3rd largest. ✓
```

| Incoming | Compare with root | Action | Heap after (root first) |
|---:|---|---|---|
| 4 | — | push | `[4]` |
| 1 | — | push | `[1, 4]` |
| 7 | — | push | `[1, 4, 7]` |
| 3 | 3 > 1 | evict 1, insert 3 | `[3, 4, 7]` |
| 9 | 9 > 3 | evict 3, insert 9 | `[4, 9, 7]` |
| 2 | 2 < 4 | discard | `[4, 9, 7]` |

### 4.6 Python implementation

```python
import heapq

def k_largest(stream, k):
    """Returns the k largest elements; heap[0] is the kth largest."""
    heap = []  # min-heap of the kept elements
    for x in stream:
        if len(heap) < k:
            heapq.heappush(heap, x)
        elif x > heap[0]:
            heapq.heapreplace(heap, x)  # pop root + push x, one sift
    return heap


def kth_largest_in_stream(k):
    """LeetCode 703: object that reports the kth largest after each add."""
    heap = []

    class KthLargest:
        def __init__(self, nums):
            for x in nums:
                self.add(x)

        def add(self, x) -> int:
            if len(heap) < k:
                heapq.heappush(heap, x)
            elif x > heap[0]:
                heapq.heapreplace(heap, x)
            return heap[0] if len(heap) == k else None

    return KthLargest
```

### 4.7 Complexity

| Complexity | Reason |
|---|---|
| Time: \(O(n \log k)\) | Each of n elements does at most one push/sift of a heap that never exceeds size k. |
| Space: \(O(k)\) | The heap holds at most k elements, regardless of n. |

When `k ≪ n` this beats sorting's \(O(n \log n)\). When `k ≈ n`, prefer sorting (or `heapq.nlargest`, which falls back to sorting).

For **k most frequent** elements, first count with a hash map (\(O(n)\)), then run the same size-k heap keyed on the counts — same code, different key.

### 4.8 Invariant

> At every step, the heap contains the k (or fewer, early on) largest elements seen so far, and the root is the smallest of them — the current kth largest.

### 4.9 Where this extends

- Kth Largest Element in an Array / in a Stream (LeetCode 215, 703)
- Top K Frequent Elements (LeetCode 347) — count first, then size-k heap
- K Closest Points to Origin (LeetCode 973) — heap keyed on distance
- Maximum Sum Combination (GfG) — max-heap over candidate pair sums
- Replace Elements by Rank — sort or heap to assign ranks

---

## 5. Pattern: Merge K Sorted Lists (K-way merge)

### 5.1 Understand the problem

Given K sorted lists with `n` total elements, produce one sorted output.

```text
L0 = [1, 4, 7]
L1 = [2, 5, 8]
L2 = [3, 6, 9]
Merged: [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### 5.2 Brute force

Two options, both wasteful:

1. Concatenate all n elements and sort: \(O(n \log n)\) — ignores that each list is already sorted.
2. Merge pairwise: merge L0+L1 (\(O(n_0+n_1)\)), then merge with L2, ... The kth merge touches everything again, giving \(O(n \cdot K)\) total.

### 5.3 The bottleneck

The output's next element must be the **smallest head** among the K lists. Brute force re-scans all K heads for every output element — \(O(K)\) per output, \(O(nK)\) total.

### 5.4 The key intuition

**The next output element is always one of the K current heads.** So maintain exactly those K heads in a min-heap. The root is the next output; when you pop it, push that list's *next* element (if any) to refill the candidate set.

**Supermarket analogy:** K checkout queues. You look at the front person of each queue — never the middle — and serve whoever has the fewest items.

Heap size stays K, not n. That single fact gives the complexity below.

### 5.5 Visual walkthrough

```text
Lists: L0=[1,4,7]  L1=[2,5,8]  L2=[3,6,9]
Heap holds (value, list). Root = next output.

Init:  heap = {1(L0), 2(L1), 3(L2)}

Pop 1 (L0) → output 1, push L0's next (4).  heap: 2, 3, 4
Pop 2 (L1) → output 2, push L1's next (5).  heap: 3, 4, 5
Pop 3 (L2) → output 3, push L2's next (6).  heap: 4, 5, 6
Pop 4 (L0) → output 4, push L0's next (7).  heap: 5, 6, 7
Pop 5 (L1) → output 5, push L1's next (8).  heap: 6, 7, 8
Pop 6 (L2) → output 6, push L2's next (9).  heap: 7, 8, 9
Pop 7, 8, 9 → output complete (nothing left to push).

Output: [1,2,3,4,5,6,7,8,9] ✓
```

| Output step | Popped | Refill from | Heap after |
|---:|---:|---|---|
| 1 | 1 (L0) | 4 (L0) | 2, 3, 4 |
| 2 | 2 (L1) | 5 (L1) | 3, 4, 5 |
| 3 | 3 (L2) | 6 (L2) | 4, 5, 6 |
| 4 | 4 (L0) | 7 (L0) | 5, 6, 7 |

<details>
<summary><strong>What if one list is much longer than the others?</strong></summary>

Nothing changes. The heap always contains at most one candidate per list (fewer once a list is exhausted), so its size is at most min(K, remaining lists). The long list simply refills the heap more often. Total work is still \(O(n \log K)\).
</details>

### 5.6 Python implementation

```python
import heapq

def merge_k_sorted(lists):
    """lists: list of sorted lists. Returns one merged sorted list."""
    heap = []  # (value, list_index, element_index)
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], i, 0))

    out = []
    while heap:
        val, i, j = heapq.heappop(heap)
        out.append(val)
        j += 1
        if j < len(lists[i]):
            heapq.heappush(heap, (lists[i][j], i, j))
    return out
```

The `(value, list_index, element_index)` tuple is deliberate: the list index breaks ties deterministically and lets us fetch the next element in \(O(1)\).

### 5.7 Complexity

| Complexity | Reason |
|---|---|
| Time: \(O(n \log K)\) | n pops from a heap of size ≤ K, each \(O(\log K)\). |
| Space: \(O(K)\) | The heap never holds more than one element per list. |

Compare with pairwise merging's \(O(nK)\) worst case: the heap turns the per-output scan of K heads into a \(O(\log K)\) heap operation.

### 5.8 Invariant

> At every step, every element already output is ≤ every element still in the heap, and each list's smallest *unoutput* element is in the heap (unless the list is exhausted).

That invariant is why the pop is always safe: the global minimum of the remaining elements must be some list's head.

### 5.9 Where this extends

- Merge K Sorted Lists (LeetCode 23) — same code over linked lists
- Sort a K-Sorted / Nearly-Sorted Array (GfG) — heap of a size-k window
- Smallest Range Covering K Lists — one candidate per list, track spread
- Kth Smallest in Sorted Matrix — generalize "list" to rows
- Design Twitter (LeetCode 355) — K-way merge of the K most recent feeds

---

## 6. Pattern: Two Heaps (Running Median)

### 6.1 Understand the problem

Numbers arrive one at a time. After each arrival, report the median of everything seen so far.

```text
Stream: 5, 2, 8, 1
After 5 → median 5
After 2 → median 3.5
After 8 → median 5
After 1 → median 3.5
```

The median of a sorted list is the middle (odd count) or the average of the two middles (even count).

### 6.2 Brute force

Keep a sorted list; insert each number with binary search + shift, read the middle.

- Insert: \(O(n)\) (shifting), query \(O(1)\) — \(O(n^2)\) total over a stream.
- Or re-sort after each insert: even worse.

### 6.3 The bottleneck

The median only needs the **middle one or two elements**. A sorted array maintains a total order over all n elements; we only need the boundary between the lower half and the upper half.

### 6.4 The key intuition

Split the numbers into two halves:

- **Max-heap `low`** — the smaller half. Its root is the **largest** of the lower half.
- **Min-heap `high`** — the larger half. Its root is the **smallest** of the upper half.

Then the median is always at the **tops of the two heaps**:

- Odd count: the root of the bigger heap.
- Even count: the average of both roots.

The two roots are exactly the two elements adjacent to the middle of the sorted order — maintained without ever sorting.

**Balance rule:** the heap sizes may differ by at most 1 (keep `low` the bigger one, by convention). Every insertion does at most a couple of \(O(\log n)\) heap operations.

### 6.5 Visual walkthrough

```text
Stream: 5, 2, 8, 1

Add 5:  5 goes to low.             low=[5]        high=[]        median 5
Add 2:  2 < max(low)=5 → low.
        Sizes: low=2, high=0 → unbalanced.
        Move root of low (5) to high.
                                     low=[2]        high=[5]      median (2+5)/2 = 3.5
Add 8:  8 > min(high)=5 → high.
        Sizes: low=1, high=2 → unbalanced.
        Move root of high (5) to low.
                                     low=[5,2]      high=[8]      median 5 (low's root)
Add 1:  1 < max(low)=5 → low.
        Sizes: low=3, high=1 → unbalanced.
        Move root of low (5) to high.
                                     low=[2,1]      high=[5,8]    median (2+5)/2 = 3.5
```

| Step | Incoming | Routed to | Rebalance move | low root | high root | Median |
|---:|---:|---|---|---:|---:|---:|
| 1 | 5 | low | — | 5 | — | 5 |
| 2 | 2 | low | 5 → high | 2 | 5 | 3.5 |
| 3 | 8 | high | 5 → low | 5 | 8 | 5 |
| 4 | 1 | low | 5 → high | 2 | 5 | 3.5 |

<details>
<summary><strong>Why route through the other heap instead of pushing directly?</strong></summary>

A common bug is pushing straight into the target heap and then rebalancing by moving roots. The safe ordering is: push every new element into `low` first (or compare against the roots), then move `low`'s root to `high` if `high` is short, and move `high`'s root back if `low` is now more than one bigger. Routing through one heap guarantees the ordering property `max(low) ≤ min(high)` is never violated: an element must pass through `low`'s root to reach `high`, and roots are exactly the candidates at the boundary.
</details>

### 6.6 Python implementation

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.low = []   # max-heap (store negatives)
        self.high = []  # min-heap

    def addNum(self, num: int) -> None:
        # Route through low, then rebalance so |low| - |high| is 0 or 1.
        heapq.heappush(self.low, -num)

        # Keep the halves ordered: max(low) <= min(high)
        if self.high and -self.low[0] > self.high[0]:
            val = -heapq.heappop(self.low)
            heapq.heappush(self.high, val)

        # Rebalance sizes
        if len(self.low) > len(self.high) + 1:
            heapq.heappush(self.high, -heapq.heappop(self.low))
        elif len(self.high) > len(self.low):
            heapq.heappush(self.low, -heapq.heappop(self.high))

    def findMedian(self) -> float:
        if len(self.low) > len(self.high):
            return -self.low[0]
        return (-self.low[0] + self.high[0]) / 2
```

Python's `heapq` is a min-heap only; the max-heap is simulated by pushing negatives. (For non-numeric keys, use a reversed key or a custom wrapper.)

### 6.7 Complexity

| Complexity | Reason |
|---|---|
| `addNum`: \(O(\log n)\) | A constant number of heap pushes/pops, each \(O(\log n)\). |
| `findMedian`: \(O(1)\) | Both roots are array index 0. |
| Space: \(O(n)\) | Every element lives in exactly one of the two heaps. |

Over a stream of n inserts: \(O(n \log n)\) total versus the brute force \(O(n^2)\).

### 6.8 Invariant

> Every element in `low` is ≤ every element in `high`, and `len(low) ∈ {len(high), len(high)+1}`.

Together these two facts force the two heap roots to be the middle element(s) of the multiset — that is the entire correctness argument.

### 6.9 Where this extends

- Find Median from Data Stream (LeetCode 295)
- Sliding Window Median (LeetCode 480) — plus a lazy-deletion trick for removal
- IPO (LeetCode 502) — max-heap of affordable projects, min-heap of capitals
- Any problem needing "the middle" of dynamic data: percentiles, trimmed means

---

## 7. Pattern: Scheduling / Greedy with a Heap

### 7.1 Understand the problem

Task Scheduler: given task labels and a cooldown `n` between identical tasks, find the minimum total time slots.

```text
tasks = [A, A, A, B, B, C], n = 2
Optimal: A B C A B _ A?  →  actually A B C A B A with no idle? No:
cooldown 2 means same task must be ≥ 3 slots apart.
A B C A B idle A → but counts: A=3, B=2, C=1, n=2.
Schedule: A B C | A B idle | A  → 7 slots? Let's verify: A at t=1,4,7 — gaps of 3 ✓. Answer: 7.
```

For the k-ropes variant: repeatedly combine the two cheapest ropes; the cost of each combination is the sum, and combined ropes re-enter the pool.

### 7.2 Brute force

Simulate every possible ordering of tasks and take the shortest valid one. That is factorial in the number of tasks — hopeless.

### 7.3 The bottleneck

At every time slot, the best task to run is the **most frequent remaining task that is not on cooldown**. Brute force re-finds that maximum every slot, \(O(26)\) or \(O(n)\) per slot.

### 7.4 The key intuition

**The greedy choice changes after every step, and a heap is a machine for re-answering "what is the best choice now?" in \(O(\log n)\).**

- Task Scheduler: max-heap on remaining frequency. Pop the most frequent, run it, decrement, hold it in a cooldown queue until slot `t + n + 1`, then return it to the heap.
- Connect Ropes: min-heap. The two smallest ropes are always the ones to combine (each rope's length contributes to every future combination, so combining small ones early minimises their multiplication). Pop two, push their sum back.
- Hands of Straights: min-heap of card values; the smallest card must start a straight.

### 7.5 Visual walkthrough — connect ropes

```text
ropes = [4, 3, 2, 6], cost of connecting = sum of the two lengths

Heap: [2, 3, 4, 6]
Step 1: pop 2, pop 3 → connect at cost 5.   Push 5.  Heap: [4, 5, 6]   total = 5
Step 2: pop 4, pop 5 → connect at cost 9.   Push 9.  Heap: [6, 9]      total = 14
Step 3: pop 6, pop 9 → connect at cost 15.  Push 15. Heap: [15]        total = 29

Minimum total cost = 29 ✓
```

| Step | Popped pair | Cost | New rope pushed | Running total |
|---:|---|---:|---:|---:|
| 1 | 2, 3 | 5 | 5 | 5 |
| 2 | 4, 5 | 9 | 9 | 14 |
| 3 | 6, 9 | 15 | 15 | 29 |

Why smallest-first is optimal: a rope merged early has its length counted in every later merge. Making the cheapest lengths suffer the most merges (and each merge only once) is the exchange-argument proof of Huffman-style greedy.

### 7.6 Python implementation — connect ropes

```python
import heapq

def min_cost_connect_ropes(ropes):
    if len(ropes) < 2:
        return 0
    heapq.heapify(ropes)          # O(n)
    total = 0
    while len(ropes) > 1:
        a = heapq.heappop(ropes)
        b = heapq.heappop(ropes)
        cost = a + b
        total += cost
        heapq.heappush(ropes, cost)
    return total
```

### 7.7 Python implementation — task scheduler (math shortcut included)

```python
import heapq
from collections import Counter, deque

def least_interval(tasks, n):
    freq = Counter(tasks)
    heap = [-c for c in freq.values()]
    heapq.heapify(heap)                 # max-heap via negatives
    cooldown = deque()                  # (ready_time, remaining_count)
    time = 0

    while heap or cooldown:
        time += 1
        if cooldown and cooldown[0][0] == time:
            heapq.heappush(heap, cooldown.popleft()[1])
        if heap:
            cnt = heapq.heappop(heap) + 1   # run one instance (negatives)
            if cnt < 0:
                cooldown.append((time + n + 1, cnt))
        # else: idle slot — nothing runnable
    return time
```

A closed-form answer also exists — `max(len(tasks), (max_freq - 1) * (n + 1) + count_of_max_freq)` — but the heap simulation generalises (variable task durations, priorities) while the formula does not.

### 7.8 Complexity

| Problem | Time | Reason |
|---|---|---|
| Connect ropes | \(O(n \log n)\) | `heapify` \(O(n)\), then n pops/pushes at \(O(\log n)\). |
| Task scheduler | \(O(T \log 26)\) | Each of the T slots does \(O(1)\) heap ops on ≤ 26 distinct tasks. |
| Space | \(O(n)\) | The heap holds the multiset being consumed. |

Amortised view: each element enters the heap once and leaves once, so even though a single slot may perform several operations, the total is bounded by the total number of tasks, not slots × tasks.

### 7.9 Invariant

> The heap always contains, as its root, the optimal greedy choice among currently-available options — and every option becomes available again exactly when its constraint (cooldown, combined length, next card) allows it.

### 7.10 Where this extends

- Task Scheduler (LeetCode 621)
- Connect N Ropes with Minimal Cost (GfG)
- Hands of Straights (LeetCode 846) — min-heap of sorted card values
- Reorganize String (LeetCode 767) — max-heap on counts, cooldown of 1
- Single-Threaded CPU / Process Scheduling — min-heap keyed on (time, duration)
- Huffman coding — the general form of the ropes problem

---

## 8. Pattern: Dijkstra's Shortest Path (heap as the frontier)

### 8.1 Understand the problem

Given a weighted graph with **non-negative** weights and a source, find the shortest distance to every node.

```text
Edges: 0→1 (4), 0→2 (1), 2→1 (2), 1→3 (1)
From 0: dist = [0, 3, 1, 4]
```

### 8.2 Brute force

Repeatedly scan all unsettled nodes to find the one with the smallest tentative distance, then relax its edges. That is \(O(V^2)\) — fine for dense graphs, wasteful when \(E \ll V^2\).

### 8.3 The bottleneck

The only thing the algorithm needs between relaxations is: *which unsettled node is currently closest?* A linear scan per round is the repeated work a heap removes.

### 8.4 The key intuition

**Always expand the closest unsettled node.** Keep `(distance, node)` pairs in a min-heap; the root is always the next node to settle. Because weights are non-negative, the moment a node is popped, its distance is final — a longer path can never overtake a shorter prefix (that is exactly where non-negativity is used; negative weights break it and demand Bellman-Ford).

Lazy-deletion trick: instead of decreasing keys inside the heap, push the improved `(dist, node)` again and skip stale entries on pop.

### 8.5 Visual walkthrough

```text
Edges: 0→1 (4), 0→2 (1), 2→1 (2), 1→3 (1)

Init:  dist = [0, ∞, ∞, ∞], heap = {(0, 0)}

Pop (0,0): settle 0. Relax 0→1: dist[1]=4.  Relax 0→2: dist[2]=1.
           heap = {(1,2), (4,1)}        dist = [0, 4, 1, ∞]
Pop (1,2): settle 2. Relax 2→1: dist[1]=min(4, 1+2)=3.
           heap = {(3,1), (4,1)}        dist = [0, 3, 1, ∞]
Pop (3,1): settle 1. (4,1) is stale — skip when popped later.)
           Relax 1→3: dist[3]=3+1=4.    heap = {(4,1), (4,3)}
Pop (4,1): stale (settled) → skip.      heap = {(4,3)}
Pop (4,3): settle 3. Done.

dist = [0, 3, 1, 4] ✓  (path 0→2→1→3 = 1+2+1)
```

| Popped | Settles | Edge relaxed | dist after |
|---|---|---|---|
| (0,0) | 0 | 0→1, 0→2 | [0, 4, 1, ∞] |
| (1,2) | 2 | 2→1 | [0, 3, 1, ∞] |
| (3,1) | 1 | 1→3 | [0, 3, 1, 4] |
| (4,1) | — | stale, skip | — |
| (4,3) | 3 | — | done |

### 8.6 Python implementation

```python
import heapq

def dijkstra(n, adj, src):
    """adj[u] = list of (v, w). Returns list of shortest distances."""
    INF = float('inf')
    dist = [INF] * n
    dist[src] = 0
    heap = [(0, src)]
    done = [False] * n

    while heap:
        d, u = heapq.heappop(heap)
        if done[u]:          # stale entry — a better path was found earlier
            continue
        done[u] = True
        for v, w in adj[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v] = nd
                heapq.heappush(heap, (nd, v))   # lazy "decrease-key"
    return dist
```

### 8.7 Complexity

| Complexity | Reason |
|---|---|
| Time: \(O((V + E) \log V)\) | Each node is settled once; each edge may push one entry; heap size is \(O(E)\) with lazy deletion. |
| Space: \(O(V + E)\) | Distance array plus heap. |

With a decrease-key heap (not in Python's stdlib) the bound is the cleaner \(O((V + E) \log V)\); the lazy version may push more entries but the same asymptotic order.

### 8.8 Invariant

> Every node popped from the heap with distance `d` has final shortest distance `d`, and `dist[v]` is always the length of some real path from `src` to `v` (never an underestimate).

The non-negative weight assumption is what keeps the first half true.

### 8.9 Where this extends

- Network Delay Time (LeetCode 743)
- Path With Minimum Effort (LeetCode 1631) — heap keyed on max-edge, same shape
- Cheapest Flights Within K Stops — adds a Bellman-Ford twist
- Prim's MST — the same "expand cheapest frontier edge" pattern on weights instead of distances

---

# Part III — Putting it together

## 9. Choosing the heap variant

| Situation | Heap setup | Root gives you |
|---|---|---|
| K largest | min-heap, size K | kth largest |
| K smallest | max-heap, size K | kth smallest |
| K most frequent | count, then heap of size K on counts | weakest kept count |
| Merge K sorted lists | min-heap of the K heads | next output value |
| Running median | max-heap (low) + min-heap (high) | the two middle elements |
| Greedy scheduling | max-heap on frequency/priority | best choice now |
| Repeatedly combine cheapest | min-heap | two cheapest items |
| Shortest path | min-heap on (dist, node) | closest unsettled node |

## 10. Common pitfalls

| Pitfall | Fix |
|---|---|
| Max-heap for K largest | Reverse it: you evict the **weakest kept**, so you need fast access to the minimum. |
| Forgetting `heapify` exists | Building from a list is \(O(n)\); n pushes is \(O(n \log n)\). |
| Popping an empty heap in loops | Guard with `while heap and ...` / `len(heap) > 1`. |
| Stale Dijkstra entries | Keep a `done` array and `continue` on already-settled nodes. |
| Ties in K-way merge | Include the list index in the tuple so comparisons never fall through to uncomparable payloads. |
| Heap holds objects, not keys | Push `(key, payload)` — `heapq` only ever compares the first differing field. |

**The one-sentence takeaway:** reach for a heap whenever the min or max you need **changes as data arrives** — the root is the answer to "what should I handle next?", and sift up/down is the \(O(\log n)\) price of keeping that answer current.
