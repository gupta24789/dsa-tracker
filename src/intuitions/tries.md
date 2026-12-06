# Trie — Detailed Intuition Methodology

> **How to use these notes**
>
> A trie stores sequences by their shared prefixes. The key idea is not merely “use a tree instead of a hash map”; it is that a path represents a prefix, so a query can stop or continue at the exact point where the prefix is known to exist.
>
> These notes preserve the three source patterns: Basic Trie, Trie for XOR Problems, and Trie for String Matching. They also retain the source's use cases, complexity comparison, decision flow, and problem cross-references.

---

# 1. What Is a Trie?

## 1.1 The intuition

Think of autocomplete on a phone.

When you type `"ca"`, the system can find words such as:

```text
cat
car
cake
```

All three words share the prefix `"ca"`. A trie stores that shared path once.

A trie (prefix tree) is a tree in which:

- Each edge represents a character (or bit).
- A path from the root represents a prefix.
- A node marked as an end node represents a complete word.

```text
(root)
  |
  c
  |
  a
 /|\
k r t
| | |
e* r* t*
```

A `*` means a complete word ends at that node. In this example, `"cake"`, `"car"`, and `"cat"` are stored. A prefix may exist without itself being a complete word.

## 1.2 Why not just use a HashSet or HashMap?

A hash-based set is excellent for exact membership:

```python
words = {"cat", "car", "cake"}

"cat" in words       # exact word lookup
```

But a hash set does not directly represent shared prefixes. To find all words beginning with `"ca"`, a simple approach may scan every stored word.

A trie represents the prefix directly:

```text
root → c → a
```

Once this node is reached, all words below it share `"ca"`.

| Query | HashSet / HashMap | Trie |
|---|---|---|
| Exact word lookup | Average O(L) to hash/compare a string of length L | O(L) traversal |
| Prefix existence | Usually scan words | O(L) traversal |
| Enumerate words with prefix | Usually scan words | O(L + output size) after reaching prefix |
| Shared prefixes | Not structurally represented | Stored as shared paths |

A hash set is often simpler for exact-match-only problems. A trie becomes attractive when many prefix queries or shared-prefix operations are central.

## 1.3 Trie node structure

For lowercase English letters, one option is a fixed array of 26 child pointers.

```python
class TrieNode:
    def __init__(self):
        self.children = [None] * 26
        self.is_end = False
```

Another option is a dictionary:

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False
```

The dictionary version is more flexible:

- It stores only children that exist.
- It works with a larger character set.
- It avoids allocating 26 slots at every node when most nodes have few children.

The array version may provide fast, simple indexing for a fixed alphabet.

## 1.4 Complexity intuition

Let `L` be the length of the queried word and `S` the total number of characters inserted across all words.

- Insert: O(L).
- Search: O(L).
- StartsWith: O(L).
- Trie space: O(S) nodes in the worst case, with shared prefixes reducing the number of distinct nodes.

This is not automatically less memory than a hash set. A trie has per-node and child-container overhead. Its advantage is prefix structure and shared paths, not guaranteed lower memory in every implementation.

---

# 2. Pattern 1 — Basic Trie (Insert / Search / StartsWith)

## 2.1 Problem understanding

We need to support three operations:

1. **Insert(word):** add a word to the trie.
2. **Search(word):** check whether the full word has been inserted.
3. **StartsWith(prefix):** check whether at least one inserted word begins with the prefix.

The subtle distinction is between a path existing and a full word ending there.

Example after inserting `"cat"`:

- `startsWith("ca")` → `True`.
- `search("ca")` → `False`.

The path `c → a` exists, but no word ends there.

## 2.2 Derive insertion

Start at the root. For each character:

- If its child node does not exist, create it.
- Move to that child.

After the final character, set `is_end = True`.

The final marker is important. Without it, the trie would know only which prefixes exist, not which complete words were inserted.

## 2.3 Implementation

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False


class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root

        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()

            node = node.children[char]

        node.is_end = True

    def _find_node(self, text):
        node = self.root

        for char in text:
            if char not in node.children:
                return None

            node = node.children[char]

        return node

    def search(self, word):
        node = self._find_node(word)
        return node is not None and node.is_end

    def startsWith(self, prefix):
        return self._find_node(prefix) is not None
```

`_find_node` centralises the common path-following logic. Search checks both path existence and the end marker; StartsWith checks only path existence.

## 2.4 Dry run: insert `cat`, `car`, `cake`

Insert `"cat"`:

```text
root → c → a → t*
```

Insert `"car"`:

```text
root → c → a → t*
                  \
                   r*
```

The nodes for `c` and `a` already exist, so only `r` is created.

Insert `"cake"`:

```text
root → c → a
             ├── t*
             ├── r*
             └── k → e*
```

The three words share the `"ca"` prefix.

Now check:

| Query | Result | Reason |
|---|---|---|
| `search("cat")` | True | `t` exists and is an end node |
| `search("ca")` | False | Path exists, but `a.is_end` is false |
| `startsWith("ca")` | True | The prefix path exists |
| `startsWith("cab")` | False | There is no `b` child after `a` |

## 2.5 Trie II: count exact words and prefixes

Some problems ask:

- How many inserted words equal this word?
- How many inserted words start with this prefix?
- Erase one occurrence of a word.

For this, store counts:

- `prefix_count`: number of inserted words passing through this node.
- `end_count`: number of inserted words ending at this node.

```python
class CountNode:
    def __init__(self):
        self.children = {}
        self.prefix_count = 0
        self.end_count = 0


class TrieII:
    def __init__(self):
        self.root = CountNode()

    def insert(self, word):
        node = self.root
        node.prefix_count += 1

        for char in word:
            if char not in node.children:
                node.children[char] = CountNode()

            node = node.children[char]
            node.prefix_count += 1

        node.end_count += 1

    def countWordsEqualTo(self, word):
        node = self._find(word)
        return 0 if node is None else node.end_count

    def countWordsStartingWith(self, prefix):
        node = self._find(prefix)
        return 0 if node is None else node.prefix_count

    def _find(self, text):
        node = self.root

        for char in text:
            if char not in node.children:
                return None
            node = node.children[char]

        return node

    def erase(self, word):
        node = self.root
        path = [node]

        for char in word:
            if char not in node.children:
                return

            node = node.children[char]
            path.append(node)

        if node.end_count == 0:
            return

        node.end_count -= 1

        for item in path:
            item.prefix_count -= 1
```

This version updates counts and leaves zero-count nodes in place. That is correct for the counts; optional pruning can delete nodes whose `prefix_count` becomes zero.

## 2.6 Longest word with all prefixes present

A word qualifies when every non-empty prefix is also a complete inserted word.

For `"apple"` to qualify, the trie must mark all of these as complete words:

```text
a
ap
app
appl
apple
```

A trie DFS may descend only through nodes marked `is_end`. A simpler set-based solution is also possible:

```python
def longestWord(words):
    word_set = set(words)
    best = ""

    for word in words:
        if all(word[:i] in word_set for i in range(1, len(word) + 1)):
            if len(word) > len(best) or (
                len(word) == len(best) and word < best
            ):
                best = word

    return best
```

This version makes the prefix condition explicit. A trie-based DFS can exploit the same rule by exploring only through end-marked nodes.

## 2.7 Complexity

For a word of length `L`:

- Insert: O(L).
- Exact search: O(L).
- Prefix search: O(L).
- Prefix count / exact count: O(L).
- Space: O(S), where `S` is the number of trie nodes, at most proportional to total inserted characters.

**Invariant to remember:** the path represents a prefix; `is_end` (or `end_count`) distinguishes a complete word from a prefix that merely happens to exist.

---

# 3. Pattern 2 — Trie for XOR Problems (Binary Trie)

## 3.1 Why a trie can help with XOR

For two numbers, XOR is computed bit by bit:

| a bit | b bit | XOR |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

To maximise XOR, we want the most significant differing bit to be 1. That bit contributes more than all lower bits combined.

Therefore, when matching a number `x` against numbers already stored:

- If the current bit of `x` is 0, prefer a 1 in the trie.
- If the current bit of `x` is 1, prefer a 0.
- If the opposite branch does not exist, follow the same bit.

This is a greedy decision at every bit, from most significant to least significant.

## 3.2 Binary trie structure

Instead of letters, each node has at most two children:

```text
0
1
```

Store each number as a fixed-width bit sequence, from MSB to LSB.

For example, using 5 bits:

```text
3  = 00011
10 = 01010
5  = 00101
25 = 11001
```

All numbers share common bit prefixes in the trie.

## 3.3 Implementation: insert and query maximum XOR

This implementation assumes non-negative integers represented using `max_bit + 1` bits. All inserted and queried numbers must fit that width.

```python
class BinaryTrieNode:
    def __init__(self):
        self.children = [None, None]


class BinaryTrie:
    def __init__(self, max_bit=31):
        self.root = BinaryTrieNode()
        self.max_bit = max_bit

    def insert(self, num):
        node = self.root

        for bit_index in range(self.max_bit, -1, -1):
            bit = (num >> bit_index) & 1

            if node.children[bit] is None:
                node.children[bit] = BinaryTrieNode()

            node = node.children[bit]

    def max_xor(self, num):
        node = self.root
        result = 0

        for bit_index in range(self.max_bit, -1, -1):
            bit = (num >> bit_index) & 1
            wanted = 1 - bit

            if node.children[wanted] is not None:
                result |= 1 << bit_index
                node = node.children[wanted]
            else:
                node = node.children[bit]

        return result
```

## 3.4 Find the maximum XOR pair in an array

Query each number against the trie containing earlier numbers, then insert the current number.

```python
def findMaximumXOR(nums):
    if len(nums) < 2:
        return 0

    max_bit = max(nums).bit_length() - 1
    max_bit = max(max_bit, 0)

    trie = BinaryTrie(max_bit)
    trie.insert(nums[0])

    best = 0

    for num in nums[1:]:
        best = max(best, trie.max_xor(num))
        trie.insert(num)

    return best
```

This searches for pairs of distinct array positions. Duplicate values are allowed; two equal occurrences can be a valid pair if they occur at different positions.

For `[3, 10, 5, 25]`, the maximum pair is:

```text
3  = 00011
25 = 11001
XOR  11010 = 26
```

## 3.5 Why greedily choose the opposite bit?

Binary place values are positional:

\[
2^{b} > 2^{b-1} + 2^{b-2} + \dots + 1
\]

So making the current highest available XOR bit equal to 1 is always better than any possible combination of lower bits. The decision at the current bit dominates all later decisions.

That is why the greedy opposite-bit choice is safe.

## 3.6 Query constraints and offline variants

Some problems ask maximum XOR under an additional constraint, such as:

- Query value `x`.
- Only numbers `<= limit` may be paired with `x`.

A common approach:

1. Sort the array values.
2. Sort queries by `limit`.
3. Insert values into the binary trie as they become eligible.
4. Query the trie for each `x`.
5. Restore original query order.

The trie still performs maximum XOR; sorting handles the eligibility constraint.

## 3.7 Complexity

Let `B` be the number of bits (often 32 for non-negative 32-bit integers).

- Insert: O(B).
- Maximum-XOR query: O(B).
- Build and query `n` values: O(nB).
- Trie space: O(nB) nodes in the worst case.

For a fixed machine-width integer, `B` is constant, so this is commonly described as O(n) time for the full array algorithm.

**Invariant to remember:** at each bit from MSB to LSB, taking the opposite bit whenever available maximises the most significant XOR bit that can still be achieved.

---

# 4. Pattern 3 — Trie for String Matching

## 4.1 Problem understanding

Suppose you have a list of many words and a text or grid in which you need to find matches.

Searching the grid independently for every word repeats much of the same prefix work.

A trie lets one traversal represent many candidate words:

- Build a trie containing every word.
- Start a DFS from a grid cell.
- Follow the corresponding trie edge as the path spells characters.
- If the next character is not a child of the current trie node, stop that DFS branch immediately.
- If an end marker is reached, a word has been found.

The trie provides **prefix pruning**.

## 4.2 Word Search II: trie + grid DFS

Each grid cell is a vertex. DFS explores adjacent cells while simultaneously following a path through the trie.

A path cannot reuse the same grid cell in one word, so mark a cell temporarily during DFS and restore it during backtracking.

## 4.3 Implementation

```python
class WordTrieNode:
    def __init__(self):
        self.children = {}
        self.word = None


def findWords(board, words):
    if not board or not board[0] or not words:
        return []

    root = WordTrieNode()

    # Build one trie for all target words.
    for word in words:
        node = root

        for char in word:
            node = node.children.setdefault(char, WordTrieNode())

        node.word = word

    rows, cols = len(board), len(board[0])
    result = []
    directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]

    def dfs(r, c, parent):
        char = board[r][c]

        if char not in parent.children:
            return

        node = parent.children[char]

        if node.word is not None:
            result.append(node.word)
            node.word = None  # prevent duplicate output

        board[r][c] = "#"  # mark this cell as used in this path

        for dr, dc in directions:
            nr, nc = r + dr, c + dc

            if (
                0 <= nr < rows
                and 0 <= nc < cols
                and board[nr][nc] != "#"
                and board[nr][nc] in node.children
            ):
                dfs(nr, nc, node)

        board[r][c] = char  # restore for other DFS paths

        # Optional pruning: remove a trie branch after all its words
        # have been found. This is safe because node has no remaining word.
        if node.word is None and not node.children:
            parent.children.pop(char, None)

    for r in range(rows):
        for c in range(cols):
            if board[r][c] in root.children:
                dfs(r, c, root)

    return result
```

This implementation modifies the board temporarily but restores every visited cell during backtracking. It assumes `"#"` cannot occur as a board character; choose a unique sentinel or a separate visited set if it can.

The optional pruning removes a trie node only when it has no remaining word and no descendants. If other words still use that prefix, the branch remains.

## 4.4 Why trie pruning matters

Without a trie, a simple strategy might search the board separately for each word. Shared prefixes are explored repeatedly.

With a trie:

```text
Words: eat, tea, tan, ate
```

When a grid path spells a prefix that does not exist in the trie, there is no reason to continue that path. No target word can begin with it.

This can dramatically reduce exploration when many words share prefixes or many board paths quickly diverge from the word set. The worst-case search complexity can still be large because grid DFS explores paths; the trie does not make every instance linear.

## 4.5 General multi-pattern matching

The same idea applies beyond grids:

- A trie stores many patterns.
- A scan or DFS follows the current prefix.
- A missing edge rejects the current candidate.

For matching many patterns in one text, Aho-Corasick extends the trie with failure links so the scan can continue efficiently after mismatches. That is a specialised extension of the same shared-prefix principle.

## 4.6 Complexity

Let:

- `S` be the total number of characters in all inserted words.
- `R × C` be the board dimensions.
- `L` be the maximum target word length.

Building the trie costs O(S) time and O(S) space.

The DFS cost depends on how many board paths survive prefix pruning. A loose upper bound from starting at every cell and exploring up to length `L` with four neighbours is exponential in `L`; actual performance is improved by visited-cell restrictions and trie pruning. It is misleading to claim a simple O(RC) worst-case bound.

**Invariant to remember:** the grid path and trie path must spell the same prefix. If the trie has no matching next edge, no target word can be found by extending that grid path.

---

# 5. When to Use a Trie

| Situation | Why a trie helps |
|---|---|
| Prefix search / autocomplete | Follow the prefix once in O(L) |
| Longest word with all prefixes | End markers show which prefixes are complete words |
| Count distinct substrings | Insert suffixes and count distinct trie paths (quadratic-size structure) |
| Maximum XOR | Binary trie supports greedy bit-by-bit choice |
| Word search with a word list | Trie shares prefixes and prunes impossible DFS paths |
| Exact match only | A hash set is often simpler |

## 5.1 Counting distinct substrings using a suffix trie

Every non-empty substring of a string is a prefix of at least one suffix.

For example, for:

```text
s = "aba"
```

Suffixes:

```text
aba
ba
a
```

Insert every suffix into a trie. Every distinct non-root trie node corresponds to one distinct substring. Shared paths represent repeated substrings only once.

A simple implementation:

```python
class SubstringNode:
    def __init__(self):
        self.children = {}


def countDistinctSubstrings(s):
    root = SubstringNode()
    count = 0

    for start in range(len(s)):
        node = root

        for char in s[start:]:
            if char not in node.children:
                node.children[char] = SubstringNode()
                count += 1

            node = node.children[char]

    return count
```

This counts non-empty distinct substrings. If a problem includes the empty substring, add 1.

The simple suffix-trie approach takes O(n²) time and O(n²) space in the worst case. For very long strings, suffix arrays or suffix automata are more memory-efficient.

---

# 6. Trie vs HashMap / HashSet — Decision Guide

| Requirement | Suitable structure |
|---|---|
| Exact word membership only | HashSet |
| Prefix existence | Trie |
| Enumerate words with a prefix | Trie |
| Count inserted words sharing a prefix | Trie with prefix counters |
| Many patterns sharing prefixes | Trie |
| Maximum XOR pair | Binary trie |
| Small number of exact lookups | HashSet is usually simpler |

## 6.1 Decision flow

```mermaid
flowchart TD
    A([Trie Problem]) --> B{What kind of query?}
    B -->|Exact match only| C[HashSet may be simpler]
    B -->|Prefix / autocomplete| D[Basic Trie]
    B -->|Count words or prefixes| E[Trie with counters]
    B -->|Longest word with valid prefixes| F[Trie DFS through end-marked nodes]
    B -->|Maximum XOR| G[Binary Trie]
    B -->|Find many words in a grid| H[Trie + DFS / Backtracking]
    B -->|Many patterns in one text| I[Trie or Aho-Corasick]
    B -->|Distinct substrings| J[Suffix Trie or suffix structures]
```

---

# 7. Problem → Pattern Cross-References

| Problem | Home pattern | Why it belongs there / related idea |
|---|---|---|
| Implement Trie (Prefix Tree) | Basic Trie | Insert, exact search, prefix search |
| Implement Trie II | Basic Trie | Store exact-word and prefix counts |
| Design Add and Search Words | Basic Trie | A `.` wildcard may branch DFS across child nodes |
| Replace Words | Basic Trie | Walk a word until the first terminal root is found |
| Longest Word with All Prefixes | Basic Trie | Every prefix node must be terminal |
| Number of Distinct Substrings | Basic Trie | Insert all suffixes; each new node is a new substring |
| Maximum XOR of Two Numbers | Binary Trie | Prefer the opposite bit from MSB to LSB |
| Maximum XOR With an Element From Array | Binary Trie | Add eligibility constraints, often with offline sorting |
| Word Search II | Trie for String Matching | One trie + grid DFS; prune when a prefix is absent |

## 7.1 Cross-topic reference retained from the source

- Bitwise prerequisites and XOR properties belong in `bits.md`.
- Power Set / subsets can be solved using recursion (pick/no-pick) or bitmask iteration; the recursion topic remains the primary home for the source's subset pattern.
- Trie is especially useful when the problem asks about prefixes or many patterns sharing structure.

---

# 8. Repeatable Method for Solving Trie Problems

1. **Identify what each edge represents.** Is it a character, a bit, or something else?
2. **Define the meaning of a node.** Does reaching it mean a prefix exists, a complete word exists, or both?
3. **Choose the child representation.** Fixed array for a small fixed alphabet; dictionary for flexibility and sparse children.
4. **Decide what metadata is needed.** `is_end`, word count, prefix count, stored word, or other values.
5. **Derive each operation by following a path.** Insert creates missing nodes; search rejects missing paths; exact search also checks the terminal marker.
6. **For XOR, process from the most significant bit.** A higher bit dominates all lower bits.
7. **For multi-word search, synchronise the trie and input traversal.** Stop as soon as the next prefix is absent.
8. **Analyse both node count and traversal length.** Trie operations are O(L), but total memory depends on how many distinct prefixes are created.

---

# 9. Final Mental Models

1. **A trie is a prefix structure:** the path spells the prefix.
2. **A terminal marker matters:** a prefix is not necessarily a complete word.
3. **Shared prefixes are reused:** this helps repeated prefix queries and multi-pattern searches.
4. **A binary trie is a greedy XOR structure:** take the opposite bit whenever possible, starting at the MSB.
5. **Trie + DFS is a pruning combination:** a grid/text path that leaves the trie cannot match any target word.
6. **A hash set is still the right tool for exact-only lookup:** choose the structure that matches the query.

> **The unifying move for trie problems:** define what a path means, what makes a node terminal, and which information must be stored at each node. The operations then become controlled walks through that structure.
