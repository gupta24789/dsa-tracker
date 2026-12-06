# Tree — Detailed Intuition Methodology

> **How to use these notes**
>
> Learn each pattern by deriving it from the shape of the problem. For every pattern, focus on what information a node needs, what information it sends upward or downward, and why the chosen traversal order makes that information available at the right time.
>
> These notes retain the eight patterns and the problem-to-pattern relationships from the source material. The explanations and implementations are expanded to make the reasoning explicit.

---

# 1. Understand the Tree Before Choosing a Pattern

## 1.1 What is a tree?

A tree is a hierarchical structure made of nodes connected by edges. It has one designated starting node called the **root**. Every other node has exactly one parent, and there is exactly one path from the root to any node.

Think of a family tree: one ancestor at the top, descendants below. A node knows the children connected directly to it; it does not need direct links to its siblings.

For a binary tree, each node has at most two children:

- `left`
- `right`

A basic Python node definition is:

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

A node may have no children (a leaf), one child, or two children.

## 1.2 Tree vocabulary

| Term | Meaning |
|---|---|
| Root | The topmost node; it has no parent |
| Parent | The node directly above another node |
| Child | A node directly below another node |
| Sibling | Nodes that share the same parent |
| Leaf | A node with no children |
| Internal node | A node with at least one child |
| Ancestor | Any node on the path from the root to a node |
| Descendant | Any node below a node |
| Depth | Number of edges from the root to a node |
| Height of a node | Number of edges on the longest downward path to a leaf |
| Height of a tree | Height of its root |
| Subtree | A node together with all of its descendants |

**Be consistent about height conventions.** These notes use edge-based height:

- Empty tree: height `-1`
- Leaf node: height `0`
- Parent of a leaf: height `1`

Some resources count nodes instead of edges, in which case the empty tree is `0` and a leaf is `1`. Either convention works, but mixing them causes off-by-one errors.

## 1.3 Common binary-tree shapes

| Type | Defining property |
|---|---|
| Binary tree | Every node has at most two children |
| Full binary tree | Every node has either zero or two children |
| Complete binary tree | Every level is full except possibly the last; the last level is filled from left to right |
| Perfect binary tree | Every internal node has two children and all leaves are at the same depth |
| Binary Search Tree (BST) | Every value in the left subtree is smaller than the node, and every value in the right subtree is larger, under the strict-BST convention |

A **complete** tree is particularly useful for array representation because its nodes occupy positions without arbitrary gaps.

For a 1-indexed array representation:

- Left child of index `i`: `2 * i`
- Right child of index `i`: `2 * i + 1`
- Parent of index `i`: `i // 2`

For a 0-indexed array:

- Left child: `2 * i + 1`
- Right child: `2 * i + 2`
- Parent: `(i - 1) // 2`

This indexing is useful for heap-like complete trees. It is not a general replacement for pointer-based representation of an arbitrary binary tree.

## 1.4 The two questions that unlock tree problems

Before writing code, ask:

**Question 1 — What does the problem need to know at a node?**

- Does it need information from the parent or ancestors?
- Does it need information from the left and right subtrees?
- Does it need nodes grouped by depth or horizontal position?
- Does it need to exploit BST ordering?

**Question 2 — In which direction should information flow?**

| Information flow | Typical tool | Example |
|---|---|---|
| From root toward descendants | DFS parameters / bounds | Validate BST, path constraints |
| From children toward parent | Post-order return value | Height, diameter, balance, tree DP |
| Across a depth level | BFS queue | Level order, views |
| Across horizontal columns | BFS + column index | Top, bottom, vertical order |
| Through ordered values | BST navigation / inorder | Search, kth smallest |

This is the central tree insight: **the traversal is chosen by the information the problem needs and when that information becomes available.**

---

# 2. Pattern 1 — Tree Traversals

## 2.1 Problem understanding

A traversal is a systematic way to visit every node. A binary tree gives each node two possible subtrees, so DFS has three natural positions at which to process the current node:

1. Before exploring either child.
2. Between exploring the left and right child.
3. After exploring both children.

Those three positions produce preorder, inorder, and postorder.

## 2.2 Pattern recognition

Look for problems asking to:

- Visit or process all nodes.
- Return values in a particular order.
- Copy or serialize a tree.
- Compute something after both child results are known.
- Process nodes level by level.

Choose the traversal based on *when* the node should be processed, not because one traversal is universally better.

## 2.3 DFS traversal intuition

Consider this tree:

```text
        4
       / \
      2   6
     / \ / \
    1  3 5  7
```

### Preorder: Root → Left → Right

Visit the current node first, then the left subtree, then the right subtree.

```text
4 → 2 → 1 → 3 → 6 → 5 → 7
```

**Why it is useful:** the parent is recorded before its descendants. This is natural when copying a tree, creating a root-first representation, or serializing with null markers.

### Inorder: Left → Root → Right

Finish the left subtree, visit the current node, then finish the right subtree.

```text
1 → 2 → 3 → 4 → 5 → 6 → 7
```

**Why it is useful:** in a BST, every value in the left subtree is smaller and every value in the right subtree is larger. Inorder therefore visits the BST's values in sorted order.

This sorted-order property is specific to a BST; inorder traversal of an arbitrary binary tree is not necessarily sorted.

### Postorder: Left → Right → Root

Finish both child subtrees before processing the current node.

```text
1 → 3 → 2 → 5 → 7 → 6 → 4
```

**Why it is useful:** when processing a parent, the answers for both children are already available. This is the natural order for height, diameter, balance, deletion, and many tree-DP problems.

## 2.4 Recursive implementation

```python
def preorder(root):
    if root is None:
        return

    result.append(root.val)
    preorder(root.left)
    preorder(root.right)


def inorder(root):
    if root is None:
        return

    inorder(root.left)
    result.append(root.val)
    inorder(root.right)


def postorder(root):
    if root is None:
        return

    postorder(root.left)
    postorder(root.right)
    result.append(root.val)
```

The above functions use a shared `result` list for compactness. A self-contained version is often clearer in interviews:

```python
def preorderTraversal(root):
    result = []

    def dfs(node):
        if node is None:
            return

        result.append(node.val)
        dfs(node.left)
        dfs(node.right)

    dfs(root)
    return result
```

The only difference among the three recursive traversals is the location of the append operation.

## 2.5 Iterative traversal intuition

Recursion uses the call stack to remember where to return. An iterative traversal makes that memory explicit with a stack.

### Iterative preorder

The stack is LIFO. Push the right child before the left child so that the left child is processed first.

```python
def preorderIterative(root):
    if root is None:
        return []

    result = []
    stack = [root]

    while stack:
        node = stack.pop()
        result.append(node.val)

        if node.right:
            stack.append(node.right)

        if node.left:
            stack.append(node.left)

    return result
```

### Iterative inorder

Inorder needs to travel as far left as possible before visiting a node. The stack stores ancestors to return to after finishing a left branch.

```python
def inorderIterative(root):
    result = []
    stack = []
    node = root

    while node or stack:
        while node:
            stack.append(node)
            node = node.left

        node = stack.pop()
        result.append(node.val)
        node = node.right

    return result
```

### Iterative postorder

One intuitive implementation uses two stacks: the first explores root-right-left; the second reverses that order into left-right-root.

```python
def postorderIterative(root):
    if root is None:
        return []

    first = [root]
    second = []
    result = []

    while first:
        node = first.pop()
        second.append(node)

        if node.left:
            first.append(node.left)

        if node.right:
            first.append(node.right)

    while second:
        result.append(second.pop().val)

    return result
```

There are one-stack postorder variants too, but the two-stack version makes the ordering easier to understand.

## 2.6 BFS / level-order traversal

DFS follows a branch deeply before returning. BFS processes all nodes at one depth before moving to the next.

A queue gives FIFO behavior: the earliest discovered node is processed first.

```text
        4              Level 0: [4]
       / \
      2   6            Level 1: [2, 6]
     / \ / \
    1  3 5  7          Level 2: [1, 3, 5, 7]
```

```python
from collections import deque

def levelOrder(root):
    if root is None:
        return []

    result = []
    queue = deque([root])

    while queue:
        level = []

        # Freeze the number of nodes in this level.
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(level)

    return result
```

**Why capture `len(queue)` first?** Children are appended while the current level is being processed. Capturing the initial queue size ensures that newly appended children belong to the next level, not the current one.

## 2.7 Morris traversal and O(1) auxiliary space

Ordinary recursive DFS uses call-stack space proportional to tree height. An explicit stack does the same. Morris traversal can perform inorder or preorder traversal using O(1) auxiliary space by temporarily changing pointers.

For inorder:

1. If the current node has no left child, visit it and move right.
2. Otherwise find the rightmost node in its left subtree (the inorder predecessor).
3. If the predecessor's right pointer is empty, temporarily point it to the current node and move left.
4. If the predecessor already points to the current node, remove that temporary link, visit the current node, and move right.

```python
def morrisInorder(root):
    result = []
    current = root

    while current:
        if current.left is None:
            result.append(current.val)
            current = current.right
        else:
            predecessor = current.left

            while predecessor.right and predecessor.right is not current:
                predecessor = predecessor.right

            if predecessor.right is None:
                predecessor.right = current
                current = current.left
            else:
                predecessor.right = None
                result.append(current.val)
                current = current.right

    return result
```

The temporary thread lets traversal return to the current node without a stack. The original pointers are restored as the traversal proceeds.

Use Morris traversal when O(1) auxiliary space is specifically required and temporary pointer modification is acceptable. It is more subtle than the recursive and stack-based forms.

## 2.8 Complexity

Let `n` be the number of nodes and `h` the tree height.

| Method | Time | Auxiliary space |
|---|---:|---:|
| Recursive DFS | O(n) | O(h) call stack |
| Iterative DFS | O(n) | O(h) stack in the usual form |
| BFS | O(n) | O(w), where `w` is maximum width |
| Morris inorder | O(n) | O(1) auxiliary space |

A skewed tree can have height `n - 1`, so recursive DFS can use O(n) call-stack space in the worst case. A balanced tree has height O(log n).

## 2.9 Traversal decision

| Goal | Natural choice | Reason |
|---|---|---|
| Sorted values from a BST | Inorder | Left values, node, right values |
| Copy / root-first representation | Preorder | Parent appears before children |
| Delete / compute from children | Postorder | Child results are ready first |
| Level-by-level output | BFS | Queue preserves depth order |
| O(1) auxiliary-space inorder | Morris | Temporary predecessor threads |

**Invariant to remember:** DFS traversal order is determined by when the current node is processed; BFS order is determined by the queue's FIFO discipline.

---

# 3. Pattern 2 — Tree Properties: Height, Diameter, Balance

## 3.1 The central idea: compute from the bottom up

Many tree-property problems ask for a value at a node that depends on the answers for its left and right subtrees.

You cannot correctly compute a parent's height until you know the heights of its children. Therefore, solve the children first and combine their answers at the parent.

This is **post-order thinking**:

```text
solve(node):
    solve(node.left)
    solve(node.right)
    combine both answers at node
```

## 3.2 Height of a tree

Using the edge-based convention from Section 1:

\[
height(node) = 1 + \max(height(node.left), height(node.right))
\]

Base case:

\[
height(None) = -1
\]

For a leaf:

\[
height(leaf) = 1 + \max(-1, -1) = 0
\]

```python
def heightInEdges(root):
    if root is None:
        return -1

    left_height = heightInEdges(root.left)
    right_height = heightInEdges(root.right)

    return 1 + max(left_height, right_height)
```

Some problem statements define maximum depth as the **number of nodes** on the longest root-to-leaf path. For that convention, use `0` for `None` and `1 + max(left, right)`. Always follow the problem's definition.

## 3.3 Dry run

```text
        1
       / \
      2   3
     / \   \
    4   5   6
```

Evaluate leaves first:

| Node | Left height | Right height | Returned height |
|---|---:|---:|---:|
| 4 | -1 | -1 | 0 |
| 5 | -1 | -1 | 0 |
| 6 | -1 | -1 | 0 |
| 2 | 0 | 0 | 1 |
| 3 | -1 | 0 | 1 |
| 1 | 1 | 1 | 2 |

The root can be computed only after nodes 2 and 3 have returned their heights.

## 3.4 Diameter of a binary tree

The diameter is the number of **edges** on the longest path between any two nodes. The path does not have to pass through the root.

At every node, imagine the longest path whose highest point is that node:

\[
pathThrough(node) = leftHeight + rightHeight + 2
\]

The answer is the maximum such path over all nodes.

The key is that one recursive call can do two jobs:

- Return the height of the current subtree to its parent.
- Update a shared best diameter using the path that turns at the current node.

```python
def diameterOfBinaryTree(root):
    diameter = 0

    def height(node):
        nonlocal diameter

        if node is None:
            return -1

        left = height(node.left)
        right = height(node.right)

        # Longest path whose highest point is this node.
        diameter = max(diameter, left + right + 2)

        # A parent can extend only one child branch.
        return 1 + max(left, right)

    height(root)
    return diameter
```

**Why return only one side?** A path passed upward through a node cannot split into both children: that would create a fork, not a single path that can be extended by the parent. The global diameter calculation can use both sides, but the returned height must choose the longer side.

## 3.5 Balanced binary tree

A binary tree is height-balanced when, at every node, the heights of the left and right subtrees differ by at most one.

A direct implementation might compute the height repeatedly:

```text
At each node:
    calculate left height
    calculate right height
    check difference
    recurse into children
```

The problem is that the same subtree height can be recalculated many times. In a skewed tree this can become O(n²).

Instead, return information bottom-up once. Use a sentinel such as `-2` to mean “this subtree is already known to be unbalanced.”

```python
def isBalanced(root):
    def height_or_failure(node):
        if node is None:
            return -1

        left = height_or_failure(node.left)
        if left == -2:
            return -2

        right = height_or_failure(node.right)
        if right == -2:
            return -2

        if abs(left - right) > 1:
            return -2

        return 1 + max(left, right)

    return height_or_failure(root) != -2
```

This combines height calculation and balance checking in one post-order pass.

## 3.6 The general post-order template

```python
def solve(node):
    if node is None:
        return BASE_VALUE

    left_info = solve(node.left)
    right_info = solve(node.right)

    return combine(left_info, right_info, node)
```

The `combine` operation depends on the problem. It might return:

- One number, such as height.
- A boolean, such as whether a subtree is balanced.
- A tuple, such as `(is_bst, minimum, maximum, size)`.
- A value to the parent while updating a global best.

## 3.7 Bottleneck and optimisation

The inefficient approach often asks a subtree for the same property multiple times. The efficient approach makes one post-order visit and returns the information needed by the parent.

| Problem | Child information | Current-node action |
|---|---|---|
| Height | Left and right heights | Return `1 + max(left, right)` |
| Diameter | Left and right heights | Update `left + right + 2`; return one-sided height |
| Balanced tree | Left and right heights or failure | Reject if difference exceeds one |
| Maximum path sum | Best downward gain from each child | Update path through node; return one-sided gain |

## 3.8 Complexity

For height, diameter, and the one-pass balance check:

- **Time:** O(n), because each node is processed once.
- **Auxiliary space:** O(h) for the recursive call stack.

The important optimisation is not a clever data structure; it is avoiding repeated subtree work.

**Invariant to remember:** when a node is processed in post-order, the recursive answers for both of its children are already complete.

---

# 4. Pattern 3 — Tree Views: Top, Bottom, Left, Right, Vertical

## 4.1 Problem understanding

A view asks which nodes are visible when the tree is observed from a particular direction.

The tree itself does not change. What changes is the rule for selecting nodes from each depth or horizontal column.

This turns a geometric-looking problem into a traversal plus a small amount of position tracking.

## 4.2 Left and right view: one node per depth

For each level:

- Left view selects the first node encountered from the left.
- Right view selects the last node encountered from the left.

With a standard BFS that enqueues left child before right child, the first and last nodes in each level are easy to identify.

```python
from collections import deque

def leftSideView(root):
    if root is None:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)

        for i in range(level_size):
            node = queue.popleft()

            if i == 0:
                result.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

    return result
```

For right view, change `if i == 0` to `if i == level_size - 1`.

**Why does this work?** BFS processes nodes in increasing depth. Within a level, left-to-right enqueue order keeps the nodes in the intended horizontal order.

## 4.3 Top, bottom, and vertical order: horizontal distance

Assign each node a horizontal-distance (column) coordinate:

- Root has column `0`.
- Left child has column `column - 1`.
- Right child has column `column + 1`.

```text
             1 (column 0)
           /   \
     2 (-1)     3 (+1)
       \        /
       4 (0)  5 (0)
```

Now several view problems become grouping and selection rules.

### Vertical order

Group all nodes that share the same column. Keep track of depth and, when required, apply the problem's tie-breaking rule.

### Top view

For each column, choose the first node encountered by a top-to-bottom BFS. The first node is at the smallest depth in that column.

### Bottom view

For each column, keep replacing the stored node as deeper nodes are encountered. At the end, the stored node is the last one seen.

## 4.4 Top view implementation

```python
from collections import deque

def topView(root):
    if root is None:
        return []

    first_at_column = {}
    queue = deque([(root, 0)])

    while queue:
        node, column = queue.popleft()

        # BFS visits shallower levels first. Keep the first
        # node encountered in each column.
        if column not in first_at_column:
            first_at_column[column] = node.val

        if node.left:
            queue.append((node.left, column - 1))
        if node.right:
            queue.append((node.right, column + 1))

    return [first_at_column[c] for c in sorted(first_at_column)]
```

## 4.5 Bottom view implementation

```python
from collections import deque

def bottomView(root):
    if root is None:
        return []

    last_at_column = {}
    queue = deque([(root, 0)])

    while queue:
        node, column = queue.popleft()
        last_at_column[column] = node.val

        if node.left:
            queue.append((node.left, column - 1))
        if node.right:
            queue.append((node.right, column + 1))

    return [last_at_column[c] for c in sorted(last_at_column)]
```

**Tie-breaking matters.** Two nodes can occupy the same column and depth. Whether the first or last one should be selected depends on the exact problem statement. The source notes highlight clarifying this, often by level and then value. Do not assume all “bottom view” variants use identical tie rules.

## 4.6 Vertical traversal with explicit ordering

For variants that require ordering by column, then row, then value, store coordinates and sort explicitly.

```python
from collections import defaultdict, deque

def verticalTraversal(root):
    if root is None:
        return []

    columns = defaultdict(list)
    queue = deque([(root, 0, 0)])  # node, row, column

    while queue:
        node, row, col = queue.popleft()
        columns[col].append((row, node.val))

        if node.left:
            queue.append((node.left, row + 1, col - 1))
        if node.right:
            queue.append((node.right, row + 1, col + 1))

    result = []

    for col in sorted(columns):
        # Sort by row, then by value for nodes sharing row and column.
        entries = sorted(columns[col])
        result.append([value for row, value in entries])

    return result
```

This implementation uses `(row, value)` sorting within each column. Check the exact specification: some vertical-order problems preserve BFS encounter order instead of sorting equal coordinates by value.

## 4.7 Complexity

Let `n` be the number of nodes and `c` the number of distinct columns.

- BFS processing: O(n).
- Sorting columns: O(c log c).
- Sorting entries in columns: collectively at most O(n log n).
- Space: O(n) for the queue and stored values.

**Invariant to remember:** depth tells you which node is nearer vertically; horizontal distance tells you which column it occupies. BFS makes first-seen and last-seen selection meaningful because it processes shallower nodes first.

---

# 5. Pattern 4 — Lowest Common Ancestor (LCA)

## 5.1 Problem understanding

Given two nodes `p` and `q`, the **lowest common ancestor** is the deepest node that is an ancestor of both.

Think of two people tracing their family tree upward. The LCA is the most recent shared ancestor.

The key is to find where the search for `p` and the search for `q` meet.

## 5.2 Pattern recognition

Look for phrases such as:

- Lowest common ancestor.
- First common parent.
- Distance between two nodes.
- Nodes at distance K.
- Find the common branching point.

For a plain binary tree, values do not necessarily tell you which direction to go. You need recursive search. For a BST, ordering can make the search simpler.

## 5.3 Deriving the recursive algorithm

At a current node:

1. If the node is `None`, there is nothing to find in this branch; return `None`.
2. If the current node is `p` or `q`, return it. This branch has found one target.
3. Search the left subtree.
4. Search the right subtree.
5. Interpret the two returned results:
   - Both non-null: one target was found on each side, so the current node is the LCA.
   - Only one non-null: pass that result upward.
   - Both null: neither target was found below this node.

```python
def lowestCommonAncestor(root, p, q):
    if root is None or root is p or root is q:
        return root

    left = lowestCommonAncestor(root.left, p, q)
    right = lowestCommonAncestor(root.right, p, q)

    if left and right:
        return root

    return left if left else right
```

Use node identity (`is`) when the problem provides node references. Two distinct nodes may have the same value.

## 5.4 Dry run

```text
          3
         / \
        5   1
       / \ / \
      6  2 0  8

Find LCA(p=5, q=1)
```

At node 5, the base case returns node 5. At node 1, the base case returns node 1. At root 3:

```text
left result  = node 5
right result = node 1
```

Both are non-null, so node 3 is the LCA.

A second useful case is when one target is an ancestor of the other. If the current node is `p`, it is returned immediately; the recursive algorithm can then pass it upward as the common ancestor.

## 5.5 LCA in a BST

A BST provides directional information:

- If both targets are smaller than the current value, move left.
- If both are larger, move right.
- Otherwise, the current node lies between the targets or equals one of them; it is the split point and therefore the LCA.

```python
def lowestCommonAncestorBST(root, p, q):
    node = root

    while node:
        if p.val < node.val and q.val < node.val:
            node = node.left
        elif p.val > node.val and q.val > node.val:
            node = node.right
        else:
            return node

    return None
```

This assumes both target values follow the BST's ordering and the usual distinct-key convention.

## 5.6 Important correctness detail: do both targets exist?

The recursive implementation above is the standard LCA solution when the problem guarantees that both `p` and `q` exist in the tree.

If the problem does **not** guarantee their existence, the function can return the one target it did find. To verify that both exist, track presence explicitly or search for both nodes as a separate validation step.

This is a common interview clarification.

## 5.7 Complexity and extensions

- Plain binary tree: O(n) time, O(h) recursion stack.
- BST: O(h) time, O(1) auxiliary space in the iterative implementation.

Distance-between-nodes problems often combine LCA with depth calculations:

\[
distance(p,q) = depth(p) + depth(q) - 2 \times depth(LCA(p,q))
\]

For “nodes at distance K” and “burn tree” variants, it is often useful to build parent pointers or retain root-to-node paths. Those are extensions of the same ancestor/path reasoning.

**Invariant to remember:** in a plain tree, a non-null result means that branch contains one of the targets; two non-null child results make the current node their first shared ancestor.

---

# 6. Pattern 5 — Binary Search Tree (BST) Operations

## 6.1 BST property

Under the strict-BST convention:

\[
\text{all values in left subtree} < node.val < \text{all values in right subtree}
\]

The rule applies to the **entire subtree**, not just the immediate children.

The BST property gives two powerful tools:

1. **Navigation:** compare the target with the current node and discard one subtree.
2. **Sorted inorder:** inorder traversal produces values in ascending order.

These are related but distinct ways to solve BST problems.

## 6.2 Search

At each node:

- Target equals current value: found.
- Target is smaller: only the left subtree can contain it.
- Target is larger: only the right subtree can contain it.

```python
def searchBST(root, target):
    node = root

    while node:
        if target == node.val:
            return node
        elif target < node.val:
            node = node.left
        else:
            node = node.right

    return None
```

You do not scan both subtrees. The ordering property eliminates one side at every step.

## 6.3 Insert

Follow the same comparisons until reaching an empty child position, then attach the new node there.

```python
def insertIntoBST(root, val):
    if root is None:
        return TreeNode(val)

    node = root

    while True:
        if val < node.val:
            if node.left is None:
                node.left = TreeNode(val)
                break
            node = node.left
        elif val > node.val:
            if node.right is None:
                node.right = TreeNode(val)
                break
            node = node.right
        else:
            # This version ignores duplicates.
            break

    return root
```

Duplicate handling is a policy choice. A problem may require duplicates to go consistently left, consistently right, or be counted. Do not leave the policy implicit.

## 6.4 Delete: understand the three structural cases

Deletion is harder because removing a node must preserve the BST ordering.

### Case 1 — Leaf node

It has no children. Remove the parent's pointer to it.

### Case 2 — One child

Connect the parent directly to the node's only child. The child subtree already satisfies the required ordering.

### Case 3 — Two children

You cannot simply promote either child: doing so can violate ordering. Replace the node's value with its **inorder successor**, the smallest value in its right subtree, then delete that successor from the right subtree.

Why the successor? It is the next value larger than the current node, so it remains larger than every value in the left subtree and no larger than the remaining values in the right subtree.

```python
def deleteNode(root, key):
    if root is None:
        return None

    if key < root.val:
        root.left = deleteNode(root.left, key)

    elif key > root.val:
        root.right = deleteNode(root.right, key)

    else:
        # Case 1: no child or only right child.
        if root.left is None:
            return root.right

        # Case 2: only left child.
        if root.right is None:
            return root.left

        # Case 3: two children — find inorder successor.
        successor = root.right
        while successor.left:
            successor = successor.left

        root.val = successor.val
        root.right = deleteNode(root.right, successor.val)

    return root
```

This version assumes unique keys. With duplicates, deletion must follow the duplicate policy adopted by the BST.

## 6.5 Validate BST using bounds

Checking only `node.left.val < node.val < node.right.val` is insufficient. A deeper descendant can violate an ancestor's constraint while still satisfying its immediate parent's comparison.

Carry the full allowed range down the recursion:

- Left child inherits the upper bound `node.val`.
- Right child inherits the lower bound `node.val`.

```python
def isValidBST(root):
    def validate(node, low, high):
        if node is None:
            return True

        if not (low < node.val < high):
            return False

        return (
            validate(node.left, low, node.val)
            and validate(node.right, node.val, high)
        )

    return validate(root, float("-inf"), float("inf"))
```

This is for a strict BST with unique values. Change the inequality rules if the problem defines a different duplicate policy.

## 6.6 Floor and ceil

For a target `x`:

- **Floor:** greatest value less than or equal to `x`.
- **Ceil:** smallest value greater than or equal to `x`.

At each node, keep the best candidate seen so far while navigating toward a closer possible candidate.

```python
def floorInBST(root, x):
    answer = None
    node = root

    while node:
        if node.val == x:
            return node.val

        if node.val < x:
            answer = node.val
            node = node.right
        else:
            node = node.left

    return answer


def ceilInBST(root, x):
    answer = None
    node = root

    while node:
        if node.val == x:
            return node.val

        if node.val > x:
            answer = node.val
            node = node.left
        else:
            node = node.right

    return answer
```

## 6.7 Complexity

Let `h` be the tree height.

| Operation | Time | Extra space |
|---|---:|---:|
| Search | O(h) | O(1) iterative |
| Insert | O(h) | O(1) iterative |
| Delete | O(h) | O(h) recursive implementation |
| Validate with bounds | O(n) | O(h) |
| Floor / ceil | O(h) | O(1) iterative |

For a balanced BST, `h = O(log n)`. For a skewed BST, `h = O(n)`. A BST does not automatically guarantee logarithmic performance.

**Invariant to remember:** every subtree must obey the ordering constraints inherited from all of its ancestors, not merely its parent.

---

# 7. Pattern 5 Continued — BST Inorder Applications

The source separates BST operations from inorder applications because they use different BST properties.

- Operations such as search and insert use directional navigation.
- Kth smallest, two-sum, and recover-BST problems use the fact that inorder produces sorted values.

## 7.1 Kth smallest

In a BST, the first node visited by inorder is the smallest, the second is the next smallest, and so on.

You can stop after visiting the kth node.

```python
def kthSmallest(root, k):
    stack = []
    node = root

    while node or stack:
        while node:
            stack.append(node)
            node = node.left

        node = stack.pop()
        k -= 1

        if k == 0:
            return node.val

        node = node.right

    return None
```

The traversal may stop early. Worst-case time is O(n); auxiliary stack space is O(h).

For kth largest, use reverse inorder: Right → Root → Left.

## 7.2 Two Sum in a BST

One straightforward approach is to collect inorder values into a sorted array and use two pointers. That requires O(n) extra space.

A more tree-specific approach uses two controlled inorder iterators:

- One iterator yields values from smallest to largest.
- One iterator yields values from largest to smallest.
- Move the left iterator forward when the sum is too small.
- Move the right iterator backward when the sum is too large.
- Stop when both iterators meet at the same node.

The key intuition is exactly the sorted-array two-pointer method, but the sorted sequence is generated lazily from the BST.

## 7.3 Recover a BST with two swapped nodes

If exactly two values were swapped in an otherwise valid BST, inorder traversal is no longer fully increasing.

During inorder:

- Keep the previously visited node.
- Whenever `previous.val > current.val`, an inversion exists.
- Record the first misplaced node and the current node as candidates.
- Swap their values after traversal.

```python
def recoverTree(root):
    first = second = previous = None

    def inorder(node):
        nonlocal first, second, previous

        if node is None:
            return

        inorder(node.left)

        if previous and previous.val > node.val:
            if first is None:
                first = previous
            second = node

        previous = node
        inorder(node.right)

    inorder(root)

    if first and second:
        first.val, second.val = second.val, first.val
```

For adjacent swapped values, there is one inversion; for non-adjacent swapped values, there are typically two. Updating `second` whenever an inversion is found handles both cases.

**Invariant to remember:** inorder turns BST structure into a sorted sequence. Once that sequence is available, many problems become familiar array problems.

---

# 8. Pattern 6 — Tree Construction from Traversals

## 8.1 The key idea: identify the root, then split the inorder sequence

A traversal tells us the order in which nodes are visited, but one traversal alone usually does not reveal the complete structure.

The useful pairings are:

- Preorder + Inorder
- Postorder + Inorder

Inorder is the splitting tool:

```text
... left-subtree values ... | root | ... right-subtree values ...
```

Preorder and postorder tell us where to find the root.

## 8.2 Preorder + Inorder

Preorder is:

```text
Root → Left → Right
```

Therefore, the first value in the current preorder segment is the root.

Find that root in inorder:

```text
Inorder: [9, 3, 15, 20, 7]
             ^
             root = 3

Left inorder:  [9]
Right inorder: [15, 20, 7]
```

The number of values in the left inorder segment tells us how many values belong to the left subtree in preorder.

Example:

```text
preorder = [3, 9, 20, 15, 7]
inorder  = [9, 3, 15, 20, 7]
```

Result:

```text
        3
       / \
      9   20
         /  \
        15   7
```

## 8.3 Efficient implementation

Repeatedly searching for the root in an inorder list costs O(n) per recursive call in the worst case. An index map makes the lookup O(1).

Use index bounds rather than repeatedly slicing arrays.

```python
def buildTree(preorder, inorder):
    if len(preorder) != len(inorder):
        raise ValueError("Traversal lengths must match")

    positions = {value: i for i, value in enumerate(inorder)}
    pre_index = 0

    def build(left, right):
        nonlocal pre_index

        if left > right:
            return None

        if pre_index >= len(preorder):
            raise ValueError("Inconsistent traversals")

        root_value = preorder[pre_index]
        pre_index += 1

        if root_value not in positions:
            raise ValueError("Inconsistent traversals")

        split = positions[root_value]
        if not left <= split <= right:
            raise ValueError("Inconsistent traversals")

        root = TreeNode(root_value)
        root.left = build(left, split - 1)
        root.right = build(split + 1, right)

        return root

    root = build(0, len(inorder) - 1)

    if pre_index != len(preorder):
        raise ValueError("Inconsistent traversals")

    return root
```

This implementation assumes all node values are distinct, because the map uses each value as a unique key. Duplicate values require additional disambiguating information or a more specialised reconstruction strategy.

## 8.4 Postorder + Inorder

Postorder is:

```text
Left → Right → Root
```

Therefore, the final value in the current postorder segment is the root.

The same inorder splitting idea applies. When consuming postorder from the end, build the right subtree before the left subtree, because the reverse order is:

```text
Root → Right → Left
```

```python
def buildTreeFromInPost(inorder, postorder):
    if len(inorder) != len(postorder):
        raise ValueError("Traversal lengths must match")

    positions = {value: i for i, value in enumerate(inorder)}
    post_index = len(postorder) - 1

    def build(left, right):
        nonlocal post_index

        if left > right:
            return None

        if post_index < 0:
            raise ValueError("Inconsistent traversals")

        root_value = postorder[post_index]
        post_index -= 1

        if root_value not in positions:
            raise ValueError("Inconsistent traversals")

        split = positions[root_value]
        if not left <= split <= right:
            raise ValueError("Inconsistent traversals")

        root = TreeNode(root_value)
        root.right = build(split + 1, right)
        root.left = build(left, split - 1)

        return root

    root = build(0, len(inorder) - 1)

    if post_index != -1:
        raise ValueError("Inconsistent traversals")

    return root
```

## 8.5 Why preorder + postorder alone is generally ambiguous

Preorder and postorder identify the root and the broad order of the subtrees, but they do not always reveal whether a single child belongs on the left or right.

For example, a root with one child can produce the same preorder and postorder whether that child is attached on the left or on the right.

Special constraints can make reconstruction possible in particular cases, but for a general binary tree, preorder + inorder or postorder + inorder is the standard unambiguous pairing when values are distinct.

## 8.6 Complexity

With an inorder index map and no repeated slicing:

- **Time:** O(n), each node is created once and each root lookup is O(1) average.
- **Auxiliary space:** O(n) for the index map and O(h) recursive stack.

A skewed tree can make recursion depth O(n).

**Invariant to remember:** the root traversal identifies the next root; inorder determines exactly which values belong to its left and right subtrees.

---

# 9. Pattern 7 — Tree DP

## 9.1 How tree DP differs from a basic tree property

Tree DP is still commonly post-order, but the information returned by each node can be richer.

For a basic height calculation, a node returns one number. For a more involved problem, it may return a tuple containing several facts about the subtree.

The key question is:

**What is the smallest bundle of information the parent needs from this child?**

Examples:

- Maximum path sum: best downward gain.
- Largest BST: whether the subtree is a BST, its minimum, maximum, and size.
- Diameter: subtree height, while the global best is updated separately.

## 9.2 Maximum path sum

A path can start and end at any nodes, but it must be continuous and cannot branch.

At a node, two different values are useful:

1. **Path through this node:** may use a left contribution, the node, and a right contribution. This can update the global answer.
2. **Gain returned to the parent:** can extend through only one child, because a path passed to the parent cannot branch.

Also, a negative child contribution should not make a candidate path worse. Clamp each child gain at zero.

\[
gain(node) = node.val + \max(0, leftGain, rightGain)
\]

\[
pathThrough(node) = node.val + \max(0,leftGain) + \max(0,rightGain)
\]

```python
def maxPathSum(root):
    if root is None:
        raise ValueError("Maximum path sum requires a non-empty tree")

    best = float("-inf")

    def gain(node):
        nonlocal best

        if node is None:
            return 0

        left = max(0, gain(node.left))
        right = max(0, gain(node.right))

        # A complete path may use both child branches.
        best = max(best, node.val + left + right)

        # The parent may extend only one branch.
        return node.val + max(left, right)

    gain(root)
    return best
```

Starting `best` at negative infinity is important. If every node is negative, the answer must be the largest node value, not zero.

## 9.3 Dry run

```text
        -10
        /  \
       9    20
           /  \
          15   7
```

At node 20:

- Left gain = 15
- Right gain = 7
- Best path through 20 = `15 + 20 + 7 = 42`
- Gain returned upward = `20 + max(15, 7) = 35`

At root -10:

- Left gain = 9
- Right gain = 35
- Path through root = `-10 + 9 + 35 = 34`
- The global best remains 42.

The maximum path is `15 → 20 → 7`.

## 9.4 Largest BST subtree: return a tuple

For each subtree, the parent needs to know:

- Is the subtree a valid BST?
- What is its minimum value?
- What is its maximum value?
- How many nodes does it contain?

A subtree rooted at `node` is a BST only when:

1. The left subtree is a BST.
2. The right subtree is a BST.
3. The maximum value in the left subtree is smaller than `node.val`.
4. `node.val` is smaller than the minimum value in the right subtree.

```python
def largestBSTSubtree(root):
    def solve(node):
        # Return: is_bst, size, minimum, maximum
        if node is None:
            return True, 0, float("inf"), float("-inf")

        left_is_bst, left_size, left_min, left_max = solve(node.left)
        right_is_bst, right_size, right_min, right_max = solve(node.right)

        if (
            left_is_bst
            and right_is_bst
            and left_max < node.val < right_min
        ):
            size = left_size + right_size + 1
            minimum = min(left_min, node.val)
            maximum = max(right_max, node.val)
            return True, size, minimum, maximum

        # This subtree is not a BST. Size is retained as the
        # best valid BST size found anywhere below this node.
        return (
            False,
            max(left_size, right_size),
            float("-inf"),
            float("inf"),
        )

    _, best_size, _, _ = solve(root)
    return best_size
```

The sentinel min/max values for an invalid subtree ensure that its parent cannot mistakenly treat it as a valid BST. This implementation assumes strict BST ordering and distinct values.

## 9.5 Tree DP design checklist

When a tree problem seems to require a global optimum, derive the return value carefully:

1. What does the parent need from this subtree?
2. Can that information be represented by one value, or does it need a tuple?
3. Is the answer for the whole problem always the value returned to the parent?
4. Or must a global best be updated at every node?
5. Can a candidate use both child branches, while the parent-facing return can use only one?

That fourth and fifth question are especially important for maximum path sum and diameter.

## 9.6 Complexity

For maximum path sum and largest BST subtree:

- **Time:** O(n), because each node is processed once.
- **Auxiliary space:** O(h) for recursion.

**Invariant to remember:** each subtree returns exactly the information its parent needs; a global answer may be updated at a node even when that complete candidate cannot be returned upward.

---

# 10. Pattern 8 — Serialize and Deserialize

> This is the eighth source pattern. It is numbered here as Pattern 8 in the source's original pattern list; the Tree DP section above is Pattern 7 in the source ordering. The sections in this document preserve the source's separation of Tree DP and serialization. 

## 10.1 Problem understanding

Serialization converts a tree into a representation that can be stored or transmitted. Deserialization reconstructs the original structure from that representation.

A traversal of only the non-null node values is not enough to preserve the shape.

For example, these trees have the same preorder values if null children are omitted:

```text
    1          1
   /            \
  2              2
```

Both would produce `[1, 2]`. We need explicit markers for missing children.

## 10.2 Preorder with null markers

Use preorder:

```text
Root → Left → Right
```

Write a special token such as `#` whenever a child is missing.

Example:

```text
        1
       / \
      2   3
         / \
        4   5
```

Serialization:

```text
1,2,#,#,3,4,#,#,5,#,#
```

Why are null markers enough? Every node contributes a value followed by a complete encoding of its left subtree and right subtree. Missing children are explicitly represented, so the structure can be reconstructed unambiguously.

## 10.3 Serialize implementation

```python
def serialize(root):
    values = []

    def preorder(node):
        if node is None:
            values.append("#")
            return

        values.append(str(node.val))
        preorder(node.left)
        preorder(node.right)

    preorder(root)
    return ",".join(values)
```

## 10.4 Deserialize implementation

The decoder consumes tokens in exactly the same order used by the encoder.

- If the next token is `#`, the subtree is empty.
- Otherwise, create a node.
- Recursively build its left subtree.
- Recursively build its right subtree.

```python
def deserialize(data):
    if not data:
        return None

    values = iter(data.split(","))

    def build():
        value = next(values)

        if value == "#":
            return None

        node = TreeNode(int(value))
        node.left = build()
        node.right = build()

        return node

    return build()
```

For untrusted or potentially malformed input, validate token exhaustion and malformed sequences rather than assuming the serialized string is valid. The compact version above assumes data was produced by the matching serializer.

## 10.5 Correctness intuition

The serializer and deserializer share the same grammar:

```text
Tree := # | value, Tree, Tree
```

The first token determines whether the current subtree is empty. If it is a value, the next complete encoding belongs to the left subtree and the next complete encoding belongs to the right subtree.

Because both sides consume tokens in the same preorder grammar, the original tree shape is recovered.

## 10.6 Complexity

If there are `n` nodes:

- **Time:** O(n) for serialization and O(n) for deserialization.
- **Space:** O(n) for the serialized representation; O(h) recursive stack during traversal/building, excluding the returned tree and input string.

**Invariant to remember:** decoding must consume tokens in exactly the same order and with exactly the same null-marker convention as encoding.

---

# 11. How the Patterns Connect

The patterns are not isolated techniques. Several are different uses of the same underlying idea.

| Pattern | Core information | Natural traversal / method |
|---|---|---|
| Traversals | When to process the current node | Preorder, inorder, postorder, BFS |
| Height / diameter / balance | Child subtree results | Post-order |
| Views | Depth and horizontal position | BFS + level/column |
| LCA | Which target was found in each branch | Recursive DFS |
| BST operations | Ordering constraints | Compare and navigate |
| BST inorder applications | Sorted sequence | Inorder |
| Construction | Root identity and subtree boundaries | Traversal indices + inorder map |
| Tree DP | Bundle of child facts | Post-order + tuple/global best |
| Serialization | Node values and missing-child positions | Preorder + null markers |

## 11.1 The post-order family

These problems share the same shape:

```text
solve left
solve right
combine at current node
```

- Height returns a height.
- Diameter returns a height and updates a global diameter.
- Balanced tree returns height or a failure sentinel.
- Maximum path sum returns a one-sided gain and updates a global path sum.
- Largest BST returns a tuple of subtree properties.

The `combine` logic changes; the information-flow pattern remains the same.

## 11.2 Two separate BST superpowers

Do not confuse these two:

| BST property | What it enables |
|---|---|
| Left subtree < node < right subtree | Search, insert, delete, floor, ceil, LCA navigation |
| Inorder traversal is sorted | Kth smallest/largest, two sum, recover swapped BST |

When a problem mentions BST, first decide which property the problem is asking you to exploit.

## 11.3 BFS views are coordinate problems

Left and right views need depth. Top, bottom, and vertical views need horizontal distance as well.

Think of each node as carrying coordinates:

\[
(row, column)
\]

- Root: `(0, 0)`
- Left child: `(row + 1, column - 1)`
- Right child: `(row + 1, column + 1)`

Then the view is a selection rule over those coordinates.

---

# 12. Problem → Pattern Cross-References

This table follows the source notes' organization. Some problems combine more than one pattern; the “home” column identifies the main pattern to learn first.

| Problem | Home pattern | Why it belongs there / related idea |
|---|---|---|
| Preorder / Inorder / Postorder Traversal | Traversals | Choose when to process the current node |
| Level Order Traversal | Traversals / BFS | Queue processes nodes level by level |
| Maximum Depth | Tree Properties | Post-order returns child heights |
| Diameter of Binary Tree | Tree Properties | Combine left and right heights at every node |
| Balanced Binary Tree | Tree Properties | Check child-height difference in one pass |
| Maximum Width | BFS / Tree Properties | BFS with positional indices |
| Symmetric Tree | Tree Properties | Compare left and right structures recursively |
| Same Tree | Tree Properties | Simultaneous two-tree recursion |
| Subtree of Another Tree | Tree Properties | Compare candidate roots and matching structures |
| Left / Right View | Views | Select first or last node at each depth |
| Top / Bottom View | Views | Select first or last node per horizontal column |
| Vertical Order Traversal | Views | Group by column, with problem-specific tie-breaking |
| Lowest Common Ancestor | LCA | Combine non-null results from both branches |
| Nodes at Distance K | LCA family | Parent pointers or path tracking plus distance traversal |
| Burn Tree | LCA family | Treat parent/children as neighbours and expand by levels |
| BST Search / Insert / Delete | BST Operations | Navigate using ordering |
| Validate BST | BST Operations | Pass inherited min/max bounds |
| Floor / Ceil in BST | BST Operations | Maintain best candidate while navigating |
| Kth Smallest / Largest | BST Inorder Applications | Inorder or reverse inorder |
| Two Sum in BST | BST Inorder Applications | Generate sorted values and use two pointers |
| Recover BST | BST Inorder Applications | Detect inorder inversions |
| Build Tree from Preorder + Inorder | Tree Construction | Preorder gives root; inorder splits children |
| Build Tree from Postorder + Inorder | Tree Construction | Postorder gives root from the end; inorder splits children |
| Maximum Path Sum | Tree DP | Return one-sided gain; update global path |
| Largest BST in Binary Tree | Tree DP | Return `(isBST, min, max, size)` |
| Serialize / Deserialize | Serialize / Deserialize | Preorder with explicit null markers |

---

# 13. Tree Problem Decision Flow

Use this as a reasoning aid after understanding the prompt, not as a substitute for deriving the solution.

```mermaid
flowchart TD
    A([Tree Problem]) --> B{What structure?}
    B -->|BST| C{What property is needed?}
    C -->|Navigate by value| D[Search / Insert / Delete / Floor / Ceil]
    C -->|Sorted traversal| E[Inorder / Reverse Inorder]
    B -->|Binary Tree| F{What is the output asking for?}
    F -->|Visit in an order| G[DFS: Pre / In / Post]
    F -->|Level by level| H[BFS with Queue]
    F -->|Height / Diameter / Balance| I[Post-order: child results then combine]
    F -->|Top / Bottom / Vertical / Side view| J[BFS with depth and/or column]
    F -->|Common ancestor| K[LCA recursion]
    F -->|Rebuild from traversals| L[Root traversal + Inorder split]
    F -->|Optimal subtree/path result| M[Tree DP: return value or tuple]
    F -->|Store / transmit / clone| N[Preorder + null markers]
```

---

# 14. A Repeatable Method for Solving Tree Problems

When you receive a new tree problem, work through these questions before coding.

## Step 1 — Identify the tree type

Is it a plain binary tree, a BST, a complete tree, or a tree with parent pointers? Do not use BST ordering unless it is guaranteed.

## Step 2 — Identify the information needed

Does the problem need:

- A value from each child?
- A constraint inherited from an ancestor?
- A depth or horizontal coordinate?
- A common ancestor?
- A sorted sequence?
- A reconstruction boundary?

## Step 3 — Decide the direction of information flow

- Parent to child: pass bounds, depth, path state, or inherited context as arguments.
- Child to parent: return height, gain, validity, or a tuple.
- Across a level: use BFS and a queue.
- In sorted order: use BST inorder.
- Across traversal sequences: use indices and a root-position map.

## Step 4 — State the base case

For recursive tree functions, ask what an empty subtree should contribute.

Examples:

| Problem | Empty subtree contribution |
|---|---|
| Edge-based height | `-1` |
| Diameter height helper | `-1` |
| Balanced-tree height helper | `-1` |
| Maximum path gain | `0` |
| Largest BST tuple | `(True, 0, +inf, -inf)` |
| LCA search | `None` |
| Serialization | `#` |

These values are not arbitrary. They are selected so that the combine operation works naturally.

## Step 5 — Define the recursive contract

Write one sentence:

- “This function returns the height of this subtree.”
- “This function returns the best downward gain starting at this node.”
- “This function returns the target node found in this subtree, if any.”
- “This function returns whether this subtree is a BST, along with its bounds and size.”

A clear contract prevents confusion between a value returned to the parent and a global answer.

## Step 6 — Dry run a small tree

Use a tree with:

- A leaf.
- A node with only one child.
- A node with two children.

For BST validation, include a value that violates an ancestor's bound but not its immediate parent's bound. For maximum path sum, include negative values. For views, include two nodes at the same column and depth.

## Step 7 — Derive complexity from the work

Ask:

- Is every node visited once?
- Is a subtree recomputed?
- Is sorting performed?
- What is stored in the queue or stack?
- What is the maximum recursive depth?

Use `n` for node count, `h` for height, and `w` for maximum width.

---

# 15. Final Mental Models

1. **Traversal is about timing:** preorder processes the root first, inorder between its children, and postorder after both children.
2. **Post-order is the default for child-dependent results:** solve both subtrees and combine at the current node.
3. **BFS is the natural tool for levels:** a queue makes depth order explicit.
4. **Views add coordinates:** depth and horizontal distance determine which nodes are visible.
5. **LCA combines search results:** if both child branches return a target, the current node is the common ancestor.
6. **BST navigation and BST inorder are different tools:** one discards a subtree; the other creates sorted order.
7. **Construction needs a root and a split:** preorder/postorder identifies the root, while inorder partitions the subtrees.
8. **Tree DP is about the return contract:** return the smallest useful bundle of information, and update a global best when the best complete answer cannot be passed upward.
9. **Serialization needs null markers:** values alone do not preserve the shape of a binary tree.

> **The unifying move for most binary-tree problems:** make the information flow explicit. Once you know whether information must move down, up, across a level, or through sorted order, the appropriate traversal and recursive contract become much easier to derive.
