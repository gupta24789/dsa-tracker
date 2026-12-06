# Linked List — Detailed Intuition Playbook

> **Learning goal:** Understand linked-list problems as pointer manipulation. The main challenge is not accessing values; it is preserving and rewiring the connections between nodes.
>
> **Study sequence:** Understand the node structure → identify which links must change → draw the pointers → preserve the next node before rewiring → verify the resulting list.

---

# How to use these notes

Every pattern follows the same learning path.

| Step | What to understand |
|---|---|
| 1. Problem understanding | What node, link, or section of the list must change? |
| 2. Pointer roles | What does each pointer represent? |
| 3. Brute-force thinking | Would a scan, length calculation, or extra array solve it? |
| 4. Building intuition | How can we do the work by changing links directly? |
| 5. Visual walkthrough | Which node does each pointer reference after every step? |
| 6. Invariant | Which part of the list is already correct or preserved? |
| 7. Implementation | In what order should the `.next` pointers be updated? |
| 8. Edge cases | What if the head, tail, or entire list is affected? |
| 9. Complexity | How many nodes are visited and how many extra nodes are allocated? |
| 10. Compositions | Which basic patterns combine to solve the harder problem? |

**Important habit:** Before changing a `.next` pointer, ask: *Have I saved the reference to the next node that I still need to visit?*

---

# Part I — Understand linked lists

## 1. What is a Linked List?

A linked list is a sequence of nodes. Each node stores:

1. A value.
2. A reference to the next node.

Unlike an array, the nodes do not need to occupy adjacent memory locations.

```text
head
  |
  v
+---+------+     +---+------+     +---+------+
| 1 | next | --> | 2 | next | --> | 3 | null |
+---+------+     +---+------+     +---+------+
```

A pointer/reference connects one node to the next.

The `head` reference gives us the entry point to the list. If the head is lost and no other reference exists, the list cannot be traversed.

### 1.1 Array vs Linked List

| Property | Array | Singly Linked List |
|---|---|---|
| Memory layout | Contiguous in typical array implementations | Nodes can be scattered |
| Access by index | \(O(1)\) | \(O(n)\) |
| Search by value | \(O(n)\) if unsorted | \(O(n)\) |
| Insert at front | Usually \(O(n)\) due to shifting | \(O(1)\) |
| Insert after a known node | Not generally \(O(1)\) | \(O(1)\) |
| Delete after a known predecessor | Not generally \(O(1)\) | \(O(1)\) |
| Extra pointer storage | Usually none per element | One `next` reference per node |

**Important qualification:** Insertion or deletion in a linked list is \(O(1)\) only when we already have the relevant node or predecessor reference. Finding that location may still take \(O(n)\).

### 1.2 Singly Linked List node

A typical Python definition:

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
```

A list such as:

```text
1 → 2 → 3 → None
```

is created by connecting node references. A linked-list problem normally gives you `head`; you traverse by following `.next`.

### 1.3 Basic traversal

```python
current = head

while current:
    print(current.val)
    current = current.next
```

The assignment:

```python
current = current.next
```

does not move a node in memory. It changes which node the variable `current` refers to.

### 1.4 Why pointer order matters

Consider reversing:

```text
1 → 2 → 3 → None
```

If we immediately write:

```python
current.next = prev
```

we overwrite the original link from `1` to `2`. Unless we saved the reference to node `2`, we have lost access to the rest of the list.

This is why linked-list algorithms often use:

- `prev`: the already processed part.
- `curr`: the node currently being handled.
- `next_node`: the unprocessed remainder.

**Remember:** In arrays, we mostly move indices. In linked lists, we change references. Draw the arrows before changing them.

---

# Part II — Linked List patterns

## 2. Pattern: Fast and Slow Pointers

> **Core idea:** Two pointers move through the list at different speeds. The gap between them helps us locate a middle position or a position relative to the end.

### 2.1 Why use two speeds?

A linked list does not support direct access to its middle or last few nodes.

If we want the middle, the straightforward solution is:

1. Traverse the list and count its nodes.
2. Traverse again until reaching the middle.

That takes two passes.

But we can find the middle in one pass by using two pointers:

- `slow` moves one node at a time.
- `fast` moves two nodes at a time.

When `fast` reaches the end, `slow` has travelled about half as far.

### 2.2 Find the middle of a linked list

Example:

```text
1 → 2 → 3 → 4 → 5 → None
```

Start both pointers at the head.

```text
Start:
S
F
↓
1 → 2 → 3 → 4 → 5 → None
```

Move:

- `slow` by one link.
- `fast` by two links.

| Iteration | Slow | Fast |
|---:|---:|---:|
| Start | 1 | 1 |
| 1 | 2 | 3 |
| 2 | 3 | 5 |

When `fast` reaches the last node (or moves beyond it), `slow` is at the middle.

### 2.3 What happens when the list has an even number of nodes?

Example:

```text
1 → 2 → 3 → 4 → 5 → 6 → None
```

With this loop:

```python
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
```

`slow` ends at node `4`, the **second middle**.

The first middle is node `3`.

This distinction matters in problems such as splitting a list for merge sort or rearrangement. Always check which middle the loop convention returns.

### 2.4 Python implementation — second middle

```python
def middle_node(head):
    slow = fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    return slow
```

- **Time:** \(O(n)\)
- **Extra space:** \(O(1)\)

### 2.5 Find the Nth node from the end

Suppose:

```text
1 → 2 → 3 → 4 → 5 → None
```

Find the 2nd node from the end.

Expected node:

```text
4
```

A two-pass solution:

1. Count the length (`5`).
2. Walk `length - n` steps from the head.

Can we do it in one pass?

Yes. Create a gap of `n` nodes between two pointers.

1. Move `fast` ahead by `n` steps.
2. Move `slow` and `fast` together.
3. When `fast` reaches the end, `slow` is at the Nth node from the end.

```text
1 → 2 → 3 → 4 → 5 → None
S       F
```

After creating the gap of two links:

```text
S       F
↓       ↓
1 → 2 → 3 → 4 → 5 → None
```

Move both:

```text
    S       F
    ↓       ↓
1 → 2 → 3 → 4 → 5 → None
```

Then:

```text
        S       F
        ↓       ↓
1 → 2 → 3 → 4 → 5 → None
```

`slow` points to node `3`. The node after it, node `4`, is the 2nd node from the end.

### 2.6 Find the Nth node from the end — Python

This version returns the Nth node itself. It assumes `1 <= n <= length`.

```python
def nth_from_end(head, n):
    if n <= 0:
        raise ValueError("n must be positive")

    fast = slow = head

    # Create a gap of n nodes.
    for _ in range(n):
        if fast is None:
            raise ValueError("n is larger than the list length")
        fast = fast.next

    # Move together until fast reaches the end.
    while fast:
        slow = slow.next
        fast = fast.next

    return slow
```

### 2.7 Why does the gap work?

At the beginning, `fast` is `n` links ahead of `slow`.

Every time both move one link, their distance remains `n`.

When `fast` reaches the end, `slow` must be exactly `n` nodes behind it.

### 2.8 When to use

- Find the middle of a linked list.
- Find the Nth node from the end.
- Find a predecessor near the middle.
- Detect a cycle (Floyd's algorithm, covered separately).
- Problems that ask for a one-pass, \(O(1)\)-space solution.

### 2.9 The invariant

> The distance between `fast` and `slow` remains fixed after the initial gap is created.

For the middle-node version, `fast` advances twice as quickly, so `slow` covers half the distance.

**Remember:** Fast and slow pointers use relative movement to reveal a position without calculating the list length first.

---

## 3. Pattern: Reversal

> **Core idea:** Reverse a linked list by changing the direction of its `.next` references.

### 3.1 Understand the operation

Original:

```text
1 → 2 → 3 → 4 → 5 → None
```

Required:

```text
5 → 4 → 3 → 2 → 1 → None
```

We do not need to create new nodes. We only need to reverse the direction of each link.

### 3.2 Why is reversal tricky?

At each node, we need to:

1. Remember where the unprocessed list continues.
2. Point the current node backward.
3. Move the previous pointer forward.
4. Move the current pointer to the saved next node.

If we change `curr.next` before saving its original value, the remainder of the list can become unreachable.

That is the reason for the three pointers:

| Pointer | Responsibility |
|---|---|
| `prev` | Head of the already reversed part |
| `curr` | Node whose link we are changing |
| `next_node` | Saved start of the unprocessed part |

### 3.3 Build the intuition step by step

Initial state:

```text
prev = None
curr
 ↓
1 → 2 → 3 → 4 → 5 → None
```

**Step 1 — save the next node**

```python
next_node = curr.next
```

Now `next_node` points to node `2`.

**Step 2 — reverse the current link**

```python
curr.next = prev
```

Node `1` now points to `None`.

```text
1 → None

2 → 3 → 4 → 5 → None
```

**Step 3 — advance `prev`**

```python
prev = curr
```

`prev` now points to node `1`.

**Step 4 — advance `curr`**

```python
curr = next_node
```

`curr` now points to node `2`.

Repeat the same four operations until `curr` becomes `None`.

### 3.4 Complete pointer walkthrough

| Iteration | `prev` after update | `curr` after update | Reversed part |
|---:|---:|---:|---|
| Start | `None` | 1 | empty |
| 1 | 1 | 2 | `1 → None` |
| 2 | 2 | 3 | `2 → 1 → None` |
| 3 | 3 | 4 | `3 → 2 → 1 → None` |
| 4 | 4 | 5 | `4 → 3 → 2 → 1 → None` |
| 5 | 5 | `None` | `5 → 4 → 3 → 2 → 1 → None` |

When the loop ends, `prev` is the new head.

### 3.5 Python implementation — iterative reversal

```python
def reverse_list(head):
    prev = None
    curr = head

    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node

    return prev
```

### 3.6 Why return `prev`, not `head`?

The original head becomes the tail after reversal.

When the loop ends:

- `curr` is `None`.
- `prev` points to the last processed node, which is the new head.

Therefore, return `prev`.

### 3.7 Complexity

- **Time:** \(O(n)\), each node is processed once.
- **Extra space:** \(O(1)\), only three pointer variables are used.

### 3.8 Recursive reversal — understand the idea

The recursive version reverses the rest of the list first, then attaches the current node at the end.

```python
def reverse_list_recursive(head):
    if head is None or head.next is None:
        return head

    new_head = reverse_list_recursive(head.next)

    head.next.next = head
    head.next = None

    return new_head
```

The base case is a list with zero or one node. It is already reversed.

The recursive call returns the new head of the reversed suffix. Then:

```python
head.next.next = head
```

makes the next node point back to the current node, and:

```python
head.next = None
```

breaks the old forward link.

This version uses \(O(n)\) call-stack space.

### 3.9 Where reversal extends

- Reverse the entire list.
- Reverse a sub-list between two positions.
- Reverse nodes in groups of K.
- Reverse the second half for palindrome checking.
- Reverse the second half as part of Reorder List.

The pointer operation is the same. What changes is the segment boundaries and how the reversed part is reconnected.

### 3.10 Common mistakes

| Mistake | Consequence |
|---|---|
| Not saving `curr.next` first | Remaining list can be lost |
| Returning original `head` | Returns the old tail, not the new head |
| Forgetting `curr.next = None` in recursive reversal | Can leave a cycle |
| Reversing a section without reconnecting its boundaries | List becomes disconnected |

**Remember:** Save next → reverse link → advance prev → advance curr. The order is essential.

---

## 4. Pattern: Merge two sorted linked lists

### 4.1 Understand the problem

Given two sorted linked lists, combine them into one sorted list.

```text
A: 1 → 3 → 5 → None
B: 2 → 4 → 6 → None
```

Expected:

```text
1 → 2 → 3 → 4 → 5 → 6 → None
```

### 4.2 Start with the natural approach

We could copy all values into an array, sort them, and build a new list.

But the two lists are already sorted. That means their smallest remaining values are always at their heads.

We only need to compare two nodes at a time.

### 4.3 Build the merge intuition

At every step:

1. Compare the current head of list A with the current head of list B.
2. Attach the smaller node to the merged list.
3. Advance the pointer in the list from which the node was taken.
4. Repeat.

Why is this safe?

Because both lists are sorted. The head is the smallest remaining node in its list. Therefore, the smaller of the two heads is the smallest node among all remaining nodes.

### 4.4 Walkthrough

```text
A: 1 → 3 → 5
B: 2 → 4 → 6

Merged: empty
```

| A head | B head | Chosen node | Merged list |
|---:|---:|---:|---|
| 1 | 2 | 1 from A | `1` |
| 3 | 2 | 2 from B | `1 → 2` |
| 3 | 4 | 3 from A | `1 → 2 → 3` |
| 5 | 4 | 4 from B | `1 → 2 → 3 → 4` |
| 5 | 6 | 5 from A | `1 → 2 → 3 → 4 → 5` |
| empty | 6 | Attach remainder | `1 → 2 → 3 → 4 → 5 → 6` |

Once one list becomes empty, the remaining nodes in the other list are already sorted and can be attached directly.

### 4.5 Why use a dummy node?

Without a dummy node, we need special logic for the first node:

- If the merged list is empty, set its head.
- Otherwise, attach after the current tail.

A dummy node gives us a permanent node before the result. We always attach after `tail`, so the first node is handled exactly like every later node.

### 4.6 Python implementation

```python
def merge_two_lists(list1, list2):
    dummy = ListNode()
    tail = dummy

    while list1 and list2:
        if list1.val <= list2.val:
            tail.next = list1
            list1 = list1.next
        else:
            tail.next = list2
            list2 = list2.next

        tail = tail.next

    # Attach whichever list still has nodes.
    tail.next = list1 if list1 else list2

    return dummy.next
```

This reuses the original nodes. It does not create a new node for every value; only the dummy node is newly allocated.

### 4.7 Complexity

Let `m` and `n` be the lengths of the two lists.

- **Time:** \(O(m+n)\), every node is visited once.
- **Extra space:** \(O(1)\), excluding the single dummy node.

### 4.8 The invariant

> The merged list is always sorted and contains exactly the nodes already removed from the two input heads.

The unprocessed portions of A and B remain sorted. This makes choosing the smaller head safe at every step.

### 4.9 Merge K sorted lists

For K sorted lists, comparing all K heads every time would be expensive.

A min-heap can maintain one current candidate from each list:

1. Push the head of each non-empty list.
2. Pop the smallest node.
3. Append it to the result.
4. Push that node's next node, if it exists.

If there are `N` total nodes:

- **Time:** \(O(N\log K)\)
- **Heap space:** \(O(K)\)

This is the linked-list version of the K-way merge pattern from Heap.

**Remember:** For two sorted lists, compare heads and attach the smaller. A dummy head removes the first-node special case.

---

## 5. Pattern: Dummy Node Trick

### 5.1 Understand the problem

A dummy node is a temporary node placed before the real head.

```text
dummy → head → ...
```

It is especially useful when the operation may:

- Delete the head.
- Replace the head.
- Build a new list from selected nodes.
- Need a predecessor for the first real node.

### 5.2 Why does the head create a special case?

Suppose we want to remove a node with value `1`:

```text
1 → 2 → 3 → None
```

Normally, to remove a node, we change its predecessor's `.next` pointer:

```text
previous.next = current.next
```

But the head has no predecessor.

Without a dummy node, we need separate code to update `head`.

With a dummy node:

```text
dummy → 1 → 2 → 3 → None
```

Now node `1` has a predecessor: `dummy`.

We can use the same deletion rule for every node.

### 5.3 Remove Nth node from the end — why combine dummy + fast/slow?

Problem:

```text
1 → 2 → 3 → 4 → 5 → None
n = 2
```

We want to remove node `4`.

To remove a node, we need the node **before** it, because we must bypass it:

```text
previous.next = previous.next.next
```

So our slow pointer should stop at node `3`, not node `4`.

A dummy node lets the same logic work even when the head itself must be removed.

### 5.4 Build the pointer gap

Start:

```text
dummy → 1 → 2 → 3 → 4 → 5 → None
S
F
```

Move `fast` `n` steps ahead:

```text
dummy → 1 → 2 → 3 → 4 → 5 → None
S             F
```

Now move both while `fast.next` exists.

At the end:

```text
dummy → 1 → 2 → 3 → 4 → 5 → None
                  S               F
```

`slow` is at node `3`. Its next node is the one to remove.

Update:

```python
slow.next = slow.next.next
```

Result:

```text
dummy → 1 → 2 → 3 → 5 → None
```

Return `dummy.next`.

### 5.5 Python implementation — remove Nth node from end

```python
def remove_nth_from_end(head, n):
    if n <= 0:
        raise ValueError("n must be positive")

    dummy = ListNode(0, head)
    fast = slow = dummy

    # Create a gap of n links.
    for _ in range(n):
        fast = fast.next

        if fast is None:
            raise ValueError("n is larger than the list length")

    # Stop slow immediately before the node to remove.
    while fast.next:
        fast = fast.next
        slow = slow.next

    # Bypass the target node.
    slow.next = slow.next.next

    return dummy.next
```

The validation above assumes a valid `n` is expected. In production code, you may choose a different error-handling contract.

### 5.6 Why does `while fast.next` matter?

We need `slow` to stop **one node before** the target.

When `fast` reaches the final node, `slow` is at the predecessor of the Nth node from the end.

If instead we used `while fast`, `slow` would advance one node too far for this deletion setup.

### 5.7 Delete nodes with a given value

A dummy node also simplifies removing all nodes equal to `val`.

```python
def remove_elements(head, val):
    dummy = ListNode(0, head)
    current = dummy

    while current.next:
        if current.next.val == val:
            current.next = current.next.next
        else:
            current = current.next

    return dummy.next
```

Notice that after a deletion, we do not immediately advance `current`. The new `current.next` may also need to be deleted.

### 5.8 Complexity

For deletion or filtering:

- **Time:** \(O(n)\), one traversal.
- **Extra space:** \(O(1)\), one dummy node and pointer variables.

### 5.9 When to use

- Remove Nth node from end.
- Delete nodes with a given value.
- Remove duplicates.
- Partition a list into multiple output chains.
- Merge sorted lists.
- Any problem where the head may change.

**Remember:** A dummy node creates a predecessor for the real head. It turns head deletion into an ordinary pointer update.

---

## 6. Pattern: In-place rearrangement

> **Core idea:** Change the order of nodes by rewiring `.next` pointers, without allocating a replacement list.

### 6.1 Understand the problem: Reorder List

Given:

```text
1 → 2 → 3 → 4 → 5 → None
```

Reorder to:

```text
1 → 5 → 2 → 4 → 3 → None
```

The pattern alternates:

- First node.
- Last node.
- Second node.
- Second-last node.
- And so on.

### 6.2 Why is a direct approach awkward?

We could store all nodes in an array and use two pointers from the ends.

But that uses \(O(n)\) extra space.

Can we achieve the same result by using linked-list primitives?

Yes. Break the problem into three familiar operations:

1. Find the middle.
2. Reverse the second half.
3. Merge the two halves alternately.

This is an important insight:

> A difficult linked-list problem is often a composition of simpler pointer patterns.

### 6.3 Step 1 — find the middle

```text
1 → 2 → 3 → 4 → 5
          ↑
        middle
```

For this example, the middle node is `3`.

### 6.4 Step 2 — split the list

Set:

```python
second = slow.next
slow.next = None
```

Now:

```text
First:  1 → 2 → 3 → None
Second: 4 → 5 → None
```

Breaking the link is important. It makes two independent lists.

### 6.5 Step 3 — reverse the second half

```text
Second before: 4 → 5 → None
Second after:  5 → 4 → None
```

Now the two lists are:

```text
First:  1 → 2 → 3
Second: 5 → 4
```

### 6.6 Step 4 — merge alternately

Take one node from the first list, then one from the reversed second list.

```text
Take 1: 1
Take 5: 1 → 5
Take 2: 1 → 5 → 2
Take 4: 1 → 5 → 2 → 4
Take 3: 1 → 5 → 2 → 4 → 3
```

Final:

```text
1 → 5 → 2 → 4 → 3 → None
```

### 6.7 Python implementation — Reorder List

```python
def reorder_list(head):
    if head is None or head.next is None:
        return

    # 1. Find the middle.
    slow = fast = head

    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next

    # 2. Split into two lists.
    second = slow.next
    slow.next = None

    # 3. Reverse the second half.
    prev = None
    curr = second

    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node

    second = prev

    # 4. Merge alternately.
    first = head

    while second:
        first_next = first.next
        second_next = second.next

        first.next = second
        second.next = first_next

        first = first_next
        second = second_next
```

This implementation modifies the original list in place.

### 6.8 Why save both next references during the merge?

Before changing links, save:

```python
first_next = first.next
second_next = second.next
```

Then rewire:

```python
first.next = second
second.next = first_next
```

If we do not save these references, we may lose access to the remaining nodes in either half.

### 6.9 Complexity

- **Time:** \(O(n)\). Find middle, reverse half, and merge half; each is linear.
- **Extra space:** \(O(1)\). We use only pointers.

### 6.10 Other rearrangement problems

The same pointer-rewiring mindset applies to:

- Odd-Even Linked List: group nodes by position.
- Rotate List: find the new tail and reconnect the ends.
- Partition List: build two chains (less than `x`, and greater/equal), then connect them.
- Flatten a multilevel linked list: reconnect nodes according to the required traversal order.

The exact pointer procedure changes, but the discipline remains:

1. Identify the sublists or regions.
2. Save the next nodes before rewiring.
3. Detach or connect boundaries deliberately.
4. Ensure the final tail ends in `None`.

### 6.11 The invariant

> At each merge step, the result contains the correct alternating prefix, while the remaining nodes of both halves are still reachable through saved pointers.

**Remember:** Reorder List = find middle + split + reverse second half + alternate merge.

---

## 7. Pattern: Cycle Detection — Floyd's Algorithm

### 7.1 Understand the problem

A linked list normally ends at `None`:

```text
1 → 2 → 3 → 4 → None
```

A cycle occurs when a node points back to an earlier node:

```text
1 → 2 → 3 → 4 → 5
        ↑       |
        └───────┘
```

If a cycle exists, ordinary traversal never reaches `None`.

We need to determine:

- Does a cycle exist?
- Where does the cycle begin?
- Optionally, what is the cycle's length?

### 7.2 Start with a hash set

A straightforward approach stores each visited node in a set.

- If the current node is already in the set, a cycle exists.
- Otherwise, add it and continue.

This takes \(O(n)\) time and \(O(n)\) extra space.

Can we detect a cycle in constant extra space?

### 7.3 Build the tortoise-and-hare intuition

Use two pointers:

- `slow` moves one node at a time.
- `fast` moves two nodes at a time.

If there is no cycle, `fast` eventually reaches `None`.

If there is a cycle, both pointers enter it. Once inside the cycle, fast gains one node on slow at each iteration.

Because the cycle is finite, fast must eventually catch slow.

This is the same idea as two runners on a circular track: the faster runner eventually laps the slower one.

### 7.4 Walkthrough: detect a cycle

Suppose:

```text
1 → 2 → 3 → 4 → 5
        ↑       |
        └───────┘
```

The cycle is `3 → 4 → 5 → 3`.

| Iteration | Slow | Fast |
|---:|---:|---:|
| Start | 1 | 1 |
| 1 | 2 | 3 |
| 2 | 3 | 5 |
| 3 | 4 | 4 |

They meet at node `4`, so a cycle exists.

The meeting node is **not necessarily the cycle entrance**.

### 7.5 Python implementation — detect cycle

```python
def has_cycle(head) -> bool:
    slow = fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

        if slow is fast:
            return True

    return False
```

Use identity comparison (`is`) because we are asking whether both pointers refer to the same node, not whether their values are equal.

### 7.6 Find the start of the cycle

After slow and fast meet inside the cycle:

1. Keep one pointer at the meeting node.
2. Move the other pointer back to the head.
3. Move both one step at a time.
4. They meet at the cycle entrance.

```text
1 → 2 → 3 → 4 → 5
        ↑       |
        └───────┘

Cycle entrance = 3
```

### 7.7 Why does resetting one pointer work?

Let:

- `a` = distance from head to cycle entrance.
- `b` = distance from cycle entrance to meeting point.
- `c` = remaining distance around the cycle from meeting point back to entrance.

At the first meeting:

- Slow has travelled `a + b`.
- Fast has travelled twice as far.
- The difference in distances is a whole number of cycle lengths.

This gives:

\[
a+b \equiv 0 \pmod{c+b}
\]

Rearranging the equivalent distance relationship shows:

\[
a \equiv c \pmod{\text{cycle length}}
\]

So the distance from the head to the entrance equals the distance from the meeting point to the entrance, measured along the appropriate direction around the cycle.

That is why moving both pointers one step at a time makes them meet at the entrance.

### 7.8 Python implementation — find cycle entrance

```python
def detect_cycle(head):
    slow = fast = head

    # Phase 1: find a meeting point inside the cycle.
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

        if slow is fast:
            break
    else:
        return None  # No cycle

    # Phase 2: find the entrance.
    slow = head

    while slow is not fast:
        slow = slow.next
        fast = fast.next

    return slow
```

The returned value is the node itself, not its stored value.

### 7.9 Find cycle length

Once a meeting point is found:

1. Keep one pointer at the meeting node.
2. Move another pointer around the cycle until it returns to the meeting node.
3. Count the steps.

```python
def cycle_length(meeting_node):
    if meeting_node is None:
        return 0

    length = 1
    current = meeting_node.next

    while current is not meeting_node:
        length += 1
        current = current.next

    return length
```

### 7.10 Complexity

- **Time:** \(O(n)\)
- **Extra space:** \(O(1)\)

### 7.11 The invariant

During cycle detection, if a cycle exists, both pointers eventually enter the same finite cycle. Fast gains one node per iteration relative to slow, so they must meet.

**Remember:** First meet inside the cycle. Then reset one pointer to the head and move both one step to find the cycle entrance.

---

## 8. Pattern: Intersection of Two Linked Lists

### 8.1 Understand the problem

Two linked lists may share a physical tail:

```text
List A: 1 → 3 → 5 ┐
                  ├→ 7 → 9 → None
List B:      2 ───┘
```

The intersection is node `7`.

An important distinction:

> Two nodes intersect only when they are the same node in memory, not merely when their values are equal.

Two different nodes can both contain value `7` and still not be an intersection.

### 8.2 Start with the length approach

A straightforward solution:

1. Calculate the length of each list.
2. Advance the pointer of the longer list by the length difference.
3. Move both pointers together.
4. The first identical node is the intersection.

This is \(O(m+n)\) time and \(O(1)\) space.

Can we avoid explicitly calculating the lengths?

### 8.3 Build the pointer-switching intuition

Let:

- List A have length `m`.
- List B have length `n`.

If we move one pointer through A and then B, it travels:

\[
m+n
\]

If the other moves through B and then A, it also travels:

\[
n+m
\]

Both pointers therefore travel the same total distance.

The extra distance that one pointer initially had is cancelled by switching to the other list.

### 8.4 Walkthrough

```text
A: 1 → 3 → 5 → 7 → 9
B: 2 → 7 → 9
```

Shared tail:

```text
7 → 9
```

Pointer routes:

```text
pA: A → end → B
pB: B → end → A
```

After switching, both have traversed the same combined distance. If an intersection exists, they align at the shared node.

### 8.5 Python implementation

```python
def get_intersection_node(headA, headB):
    pA = headA
    pB = headB

    while pA is not pB:
        pA = pA.next if pA else headB
        pB = pB.next if pB else headA

    return pA
```

If there is no intersection, both pointers eventually become `None` at the same time, and the function returns `None`.

### 8.6 Why compare with `is`, not `==`?

The question is whether two pointers refer to the same node object.

Values are not sufficient:

```text
List A: 1 → 7 → 9
List B: 2 → 7 → 9
```

Those two `7` nodes could be different objects. They intersect only if the references are identical.

### 8.7 Complexity

Let the list lengths be `m` and `n`.

- **Time:** \(O(m+n)\)
- **Extra space:** \(O(1)\)

### 8.8 The invariant

> After switching, each pointer traverses exactly the combined length of both lists. The initial length difference is cancelled.

**Remember:** Switch heads when reaching `None`. Compare node identity, not node values.

---

# Part III — Doubly Linked Lists and design

## 9. Doubly Linked List

### 9.1 What is different from a singly linked list?

A singly linked node has:

```text
value + next
```

A doubly linked node has:

```text
prev + value + next
```

Diagram:

```text
None ← 1 ⇄ 2 ⇄ 3 → None
```

Each node can move in both directions.

### 9.2 Why is a doubly linked list useful?

Suppose we already have a reference to a node and want to remove it.

In a singly linked list, we need its predecessor so that we can update the predecessor's `.next`.

In a doubly linked list, the node itself gives access to:

- Its previous node.
- Its next node.

So we can unlink it in \(O(1)\).

### 9.3 Remove a node from a DLL

For node `node`:

```python
node.prev.next = node.next
node.next.prev = node.prev
```

In a real implementation, we must handle boundary nodes (head and tail). Sentinel nodes make that easier.

### 9.4 Sentinel / dummy head and tail

A common DLL design uses two sentinel nodes:

```text
head ⇄ node1 ⇄ node2 ⇄ node3 ⇄ tail
```

- `head` and `tail` are permanent boundary markers.
- Real nodes are inserted between them.
- Empty list: `head.next = tail` and `tail.prev = head`.

This avoids many special cases when inserting or deleting the first or last real node.

---

## 10. Design pattern: LRU Cache — Hash Map + Doubly Linked List

### 10.1 Understand the problem

An LRU (Least Recently Used) cache has a fixed capacity.

It supports:

- `get(key)`: return the value if present; otherwise return `-1`.
- `put(key, value)`: add/update a key.
- If capacity is exceeded, evict the least recently used key.

The usual requirement is \(O(1)\) average time for both `get` and `put`.

### 10.2 Why is a normal list insufficient?

We need two capabilities:

1. Find a key quickly.
2. Update its recency position quickly.

A plain list makes lookup \(O(n)\), and moving an arbitrary element may also require a scan.

### 10.3 Combine two structures

Use:

**Hash map**

```text
key → node reference
```

This gives average \(O(1)\) lookup.

**Doubly linked list**

Maintain usage order:

```text
Most recently used                 Least recently used
       head                                  tail
         ↓                                     ↓
head ⇄ [MRU] ⇄ [...] ⇄ [LRU] ⇄ tail
```

The list supports:

- Move a node to the front in \(O(1)\).
- Remove a node in \(O(1)\).
- Remove the least recently used node at the tail in \(O(1)\).

### 10.4 The key invariant

> The DLL stores all cache nodes from most recently used at the front to least recently used at the back. The map points directly to the corresponding node.

The map and DLL must always represent the same set of keys.

### 10.5 Operation: get(key)

If the key is missing:

```text
return -1
```

If it exists:

1. Look up its node in the map.
2. Move that node to the front of the DLL.
3. Return its value.

Why move it to the front? A successful `get` makes it the most recently used item.

### 10.6 Operation: put(key, value)

If the key already exists:

1. Update its value.
2. Move it to the front.

If it does not exist:

1. Create a node.
2. Insert it at the front.
3. Add it to the map.
4. If capacity is exceeded:
   - Remove the node before the tail.
   - Remove its key from the map.

### 10.7 Python implementation

```python
class Node:
    def __init__(self, key=0, value=0):
        self.key = key
        self.value = value
        self.prev = None
        self.next = None


class LRUCache:

    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}  # key -> node

        # Sentinel nodes.
        self.head = Node()
        self.tail = Node()

        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node):
        before = node.prev
        after = node.next

        before.next = after
        after.prev = before

    def _insert_after_head(self, node):
        first = self.head.next

        node.prev = self.head
        node.next = first

        self.head.next = node
        first.prev = node

    def _move_to_front(self, node):
        self._remove(node)
        self._insert_after_head(node)

    def _remove_lru(self):
        lru = self.tail.prev
        self._remove(lru)
        return lru

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1

        node = self.cache[key]
        self._move_to_front(node)

        return node.value

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            node = self.cache[key]
            node.value = value
            self._move_to_front(node)
            return

        node = Node(key, value)
        self.cache[key] = node
        self._insert_after_head(node)

        if len(self.cache) > self.capacity:
            lru = self._remove_lru()
            del self.cache[lru.key]
```

This implementation assumes a positive capacity, as in the standard LRU Cache problem.

### 10.8 Walkthrough: capacity = 3

The list is displayed from most recently used (left) to least recently used (right).

| Operation | DLL order after operation | Explanation |
|---|---|---|
| `put(1)` | `1` | First item |
| `put(2)` | `2 → 1` | New item becomes most recent |
| `put(3)` | `3 → 2 → 1` | Cache is full |
| `put(4)` | `4 → 3 → 2` | Evict least recent: 1 |
| `get(2)` | `2 → 4 → 3` | Access moves 2 to the front |

### 10.9 Complexity

| Operation | Average time | Why |
|---|---:|---|
| `get` | \(O(1)\) | Hash lookup + DLL unlink/insert |
| `put` | \(O(1)\) | Hash lookup/insert + DLL operations |
| Evict LRU | \(O(1)\) | Remove node immediately before tail |

Space:

\[
O(capacity)
\]

### 10.10 LFU connection

LFU means Least Frequently Used. It evicts based on access frequency rather than only recency.

A typical LFU design combines:

- A key-to-node map.
- Frequency-to-linked-list map.
- A variable tracking the minimum frequency.

The doubly linked list still supports constant-time removal and insertion within a frequency group. The design is more involved because both frequency and recency order matter.

**Remember:** The hash map finds the node. The doubly linked list changes its position and evicts the least-recent node.

---

# Part IV — Combining patterns

## 11. Hard linked-list problems are often compositions

Many interview problems look complicated because they require several pointer patterns in sequence.

| Problem | Composition |
|---|---|
| Palindrome Linked List | Find middle → reverse second half → compare halves |
| Reorder List | Find middle → split → reverse second half → alternate merge |
| Sort List | Merge sort → merge two sorted lists |
| Reverse Nodes in K-Group | Identify a K-node segment → reverse segment → reconnect boundaries |
| Remove Nth Node From End | Dummy node + fast/slow gap |
| Delete Middle Node | Fast/slow to locate middle + predecessor/dummy to unlink |
| Merge K Sorted Lists | K-way merge using a min-heap |

### 11.1 Palindrome Linked List — combine three ideas

Example:

```text
1 → 2 → 2 → 1
```

A palindrome reads the same forward and backward.

A simple solution stores values in an array, then compares from both ends. That uses \(O(n)\) extra space.

The in-place approach:

1. Find the middle with fast/slow pointers.
2. Reverse the second half.
3. Compare the first half with the reversed second half.

```python
def is_palindrome(head):
    if head is None or head.next is None:
        return True

    # Find the end of the first half.
    slow = fast = head

    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next

    # Reverse the second half.
    second = reverse_list(slow.next)

    # Compare both halves.
    first = head
    second_start = second
    result = True

    while second:
        if first.val != second.val:
            result = False
            break

        first = first.next
        second = second.next

    # Optional: restore the original list.
    slow.next = reverse_list(second_start)

    return result
```

Complexity:

- Time: \(O(n)\)
- Extra space: \(O(1)\)

Restoring the second half is useful when the problem expects the original list to remain unchanged after the check.

### 11.2 Reverse Nodes in K-Group — the decomposition

For:

```text
1 → 2 → 3 → 4 → 5 → 6 → 7
k = 3
```

Expected:

```text
3 → 2 → 1 → 6 → 5 → 4 → 7
```

Think in segments:

```text
[1 → 2 → 3] [4 → 5 → 6] [7]
```

For every complete group:

1. Check that K nodes exist.
2. Reverse only that group.
3. Connect the previous group's tail to the new group head.
4. Connect the reversed group's tail to the next group.
5. Continue.

The final incomplete group remains unchanged in the standard problem.

The important lesson: K-group reversal is not a new reversal primitive. It is ordinary reversal with carefully managed group boundaries.

### 11.3 Sort List — merge sort on a linked list

Merge sort fits linked lists well because:

- Fast/slow pointers find the middle.
- The list can be split by changing one `.next` link.
- Two sorted lists can be merged by reusing nodes.

The recursive structure is:

```text
sortList(head):
    if list has 0 or 1 node:
        return head

    find middle
    split into left and right
    sort left
    sort right
    merge left and right
```

Time:

\[
O(n\log n)
\]

Recursive call-stack space is \(O(\log n)\) for a balanced split. An iterative bottom-up merge sort can achieve \(O(1)\) auxiliary space excluding node storage.

---

# Part V — Pattern navigation and practice

## 12. Choosing the right linked-list pattern

| Problem clue | First pattern to consider | Reason |
|---|---|---|
| Find middle | Fast & Slow | Fast covers twice the distance |
| Nth from end | Fast & Slow | Maintain a fixed gap |
| Reverse links | Reversal | Redirect `.next` references |
| Merge sorted lists | Merge | Smaller current head is always next |
| Head may be removed | Dummy Node | Gives the head a predecessor |
| Reorder / interleave nodes in place | In-place Rearrangement | Find middle + reverse + merge |
| Detect a loop | Floyd's Cycle Detection | Fast catches slow inside a cycle |
| Find cycle entrance | Floyd's Cycle Detection | Reset one pointer to head |
| Find common node of two lists | Intersection Trick | Equalise total traversal distance |
| O(1) lookup and recency eviction | Hash Map + DLL | Map finds node, DLL updates order |

## 13. Decision flowchart

```mermaid
flowchart TD
    A([Linked List Problem]) --> B{What must happen?}

    B -->|Find middle / Nth from end| C[Fast & Slow Pointers]
    B -->|Reverse links| D[Reversal: prev / curr / next]
    B -->|Combine sorted lists| E[Merge: compare current heads]
    B -->|Delete / head may change| F[Dummy Node]
    B -->|Reorder / interleave in place| G[Find middle → Reverse → Merge]
    B -->|Detect a loop| H[Floyd Cycle Detection]
    H --> I{Need cycle entrance?}
    I -->|Yes| J[Reset one pointer to head]
    I -->|No| K[Meeting means cycle exists]
    B -->|Two lists share a node| L[Intersection: switch heads]
    B -->|O(1) lookup + eviction| M[Hash Map + Doubly Linked List]
```

---

## 14. Common pointer mistakes

| Mistake | Why it causes a problem | Better habit |
|---|---|---|
| Overwriting `curr.next` before saving it | Remaining list becomes unreachable | Save `next_node` first |
| Losing the new head after reversal | Caller still receives the old head | Return `prev` |
| Deleting head without handling it | Head has no predecessor | Use a dummy node |
| Comparing node values for intersection | Equal values do not imply same node | Compare identity with `is` |
| Treating Floyd's meeting point as cycle entrance | Meeting can occur anywhere inside the cycle | Reset one pointer to head |
| Forgetting to split the list before merging halves | Old links can create an unintended cycle | Set the first-half tail's `.next = None` |
| Not saving both next pointers during interleaving | One remaining chain can be lost | Save both before rewiring |
| Advancing slow after deleting a node | Consecutive matching nodes may be skipped | Keep predecessor in place after deletion |
| Forgetting to reconnect a reversed segment | List becomes disconnected | Track segment head and tail |
| Not terminating the new tail | Old link may remain and form a cycle | Explicitly set tail `.next = None` when needed |

---

## 15. Complexity reference

Let `n` be the number of nodes.

| Pattern | Typical time | Extra space |
|---|---:|---:|
| Fast / Slow | \(O(n)\) | \(O(1)\) |
| Reverse list | \(O(n)\) | \(O(1)\) iterative |
| Merge two lists | \(O(m+n)\) | \(O(1)\) |
| Dummy node deletion | \(O(n)\) | \(O(1)\) |
| In-place rearrangement | \(O(n)\) | \(O(1)\) |
| Floyd cycle detection | \(O(n)\) | \(O(1)\) |
| Intersection of two lists | \(O(m+n)\) | \(O(1)\) |
| LRU Cache operations | \(O(1)\) average | \(O(capacity)\) |

For recursive reversal and recursive merge sort, include the call stack in space complexity.

---

## 16. Suggested practice order

Build the primitives first, then combine them.

| Order | Pattern | Suggested starting problem |
|---:|---|---|
| 1 | Fast & Slow | Middle of the Linked List |
| 2 | Fast & Slow | Remove Nth Node from End |
| 3 | Reversal | Reverse Linked List |
| 4 | Merge | Merge Two Sorted Lists |
| 5 | Dummy Node | Remove Linked List Elements |
| 6 | Dummy + Fast/Slow | Remove Nth Node from End |
| 7 | Cycle Detection | Linked List Cycle |
| 8 | Cycle Entrance | Linked List Cycle II |
| 9 | Intersection | Intersection of Two Linked Lists |
| 10 | In-place Rearrangement | Reorder List |
| 11 | Reversal variation | Reverse Nodes in K-Group |
| 12 | Composition | Palindrome Linked List |
| 13 | Merge sort | Sort List |
| 14 | DLL + Hash Map | LRU Cache |

> **The objective is not to memorise fourteen linked-list solutions.** It is to master a small set of pointer operations and learn how to combine them safely. Find the boundaries, save the references you still need, rewire deliberately, and verify that every node remains connected exactly as intended.
