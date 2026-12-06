# Graph — Detailed Intuition Methodology

> **How to use these notes**
>
> The goal is to derive the algorithm from the graph's structure and the question being asked. Before coding, identify whether the graph is directed or undirected, weighted or unweighted, and whether it may be disconnected.
>
> These notes retain the nine patterns and the problem-to-pattern relationships from the source material. Grid traversal is included as a closely related DFS/BFS application because it appears in the source cross-references.

---

# 1. Understand the Graph Before Choosing a Pattern

## 1.1 What is a graph?

A graph is a collection of **vertices** (also called nodes) connected by **edges**.

Think of a map:

- Cities are vertices.
- Roads are edges.
- A one-way road is a directed edge.
- A road with a distance or toll is a weighted edge.

We write a graph as:

\[
G = (V, E)
\]

where:

- \(V\) is the set of vertices.
- \(E\) is the set of edges connecting vertices.

Unlike a tree, a graph can contain cycles, multiple paths between two vertices, and disconnected groups.

## 1.2 Graph types

| Type | Meaning | Example |
|---|---|---|
| Undirected | An edge can be traversed in either direction | Friendship |
| Directed (digraph) | An edge has a direction | Follow relationship |
| Weighted | Each edge carries a cost or weight | Road distance |
| Unweighted | Every edge has equal cost, usually treated as 1 | Minimum number of moves |
| DAG | Directed Acyclic Graph; a directed graph with no directed cycle | Task dependencies |
| Connected | Every pair of vertices has a path between them (for an undirected graph) | One connected network |
| Disconnected | Some vertices cannot reach others | Several separate networks |

A graph can be directed and weighted at the same time. These labels describe different properties; they are not mutually exclusive categories.

### Important distinction: connectedness

For an undirected graph, connectedness means every vertex can reach every other vertex.

For a directed graph, be precise:

- **Strongly connected:** every vertex can reach every other vertex following edge directions.
- **Weakly connected:** the graph becomes connected if edge directions are ignored.

A directed graph can be weakly connected without being strongly connected.

## 1.3 Graph representations

### Adjacency list

For each vertex, store its neighbours.

```python
graph = {
    0: [1, 2],
    1: [0, 3],
    2: [0, 3],
    3: [1, 2]
}
```

For a weighted graph, store `(neighbor, weight)` pairs:

```python
graph = {
    0: [(1, 4), (2, 5)],
    1: [(3, 3)],
    2: [(1, 2)],
    3: []
}
```

**Why it is usually preferred:** it stores only existing edges. This is space-efficient for sparse graphs and makes neighbour iteration direct.

For an undirected graph, add both directions:

```python
graph[u].append(v)
graph[v].append(u)
```

For a directed graph, add only the directed edge:

```python
graph[u].append(v)  # u -> v
```

### Adjacency matrix

Use a \(V \times V\) matrix:

```python
matrix[u][v] = 1
```

For a weighted graph, store the weight instead of `1`, with a suitable representation for “no edge”.

**Why use it:** checking whether an edge exists is O(1). The trade-off is O(V²) space, even when very few edges exist.

### Edge list

Store each edge as a pair or triple:

```python
edges = [
    (0, 1, 4),
    (0, 2, 5),
    (1, 3, 3)
]
```

This is especially convenient for Bellman-Ford and Kruskal's algorithm, both of which iterate over all edges.

## 1.4 Representation complexity

Let `V` be the number of vertices and `E` the number of edges.

| Operation | Adjacency list | Adjacency matrix |
|---|---:|---:|
| Space | O(V + E) | O(V²) |
| Check whether edge `u -> v` exists | O(degree(u)) | O(1) |
| Iterate over neighbours of `u` | O(degree(u)) | O(V) |
| Iterate over all edges | O(V + E) | O(V²) |

For an undirected graph, each edge appears in two adjacency lists, but the total storage remains O(V + E).

## 1.5 Build a graph safely

A common source of bugs is assuming vertices are numbered from `0` to `V-1`, or assuming every vertex appears in the edge list.

When the vertex count is known and vertices are integer IDs from `0` through `V-1`:

```python
def buildUndirectedGraph(n, edges):
    graph = [[] for _ in range(n)]

    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    return graph
```

Directed version:

```python
def buildDirectedGraph(n, edges):
    graph = [[] for _ in range(n)]

    for u, v in edges:
        graph[u].append(v)

    return graph
```

For weighted edges:

```python
def buildWeightedGraph(n, edges, directed=False):
    graph = [[] for _ in range(n)]

    for u, v, weight in edges:
        graph[u].append((v, weight))

        if not directed:
            graph[v].append((u, weight))

    return graph
```

If vertex labels are arbitrary strings or sparse integers, use a dictionary or compress labels to indices.

## 1.6 The questions to ask before choosing an algorithm

| Question | Why it matters |
|---|---|
| Directed or undirected? | Cycle detection, reachability, and connectedness logic differ |
| Weighted or unweighted? | Determines the shortest-path algorithm |
| Can edge weights be negative? | Dijkstra requires non-negative weights |
| One source or many sources? | Multi-source BFS can combine many searches |
| One destination or all pairs? | Changes the shortest-path strategy |
| Connected or possibly disconnected? | Traversal must start from every unvisited vertex to cover the graph |
| Need to connect every vertex at minimum total cost? | This is an MST problem, not a shortest-path problem |
| Need an order satisfying dependencies? | This is a topological-sort problem and requires a DAG |

**Central graph insight:** choose the algorithm from the property being optimised or checked. Traversal, shortest path, connectivity, ordering, and spanning tree are different questions even though they all use graphs.

---

# 2. Pattern 1 — BFS (Breadth-First Search)

## 2.1 Problem understanding

BFS explores a graph level by level. Starting from a source, it first visits all nodes one edge away, then all nodes two edges away, then all nodes three edges away, and so on.

Think of ripples spreading outward after a stone is dropped into a pond.

The data structure that creates this order is a **queue**:

- First In, First Out (FIFO).
- A node discovered earlier is processed earlier.

## 2.2 Why BFS gives shortest paths in an unweighted graph

Suppose every edge has cost 1.

A path with:

- 1 edge costs 1.
- 2 edges costs 2.
- 3 edges costs 3.

BFS processes nodes in non-decreasing number of edges from the source. Therefore, the first time a node is discovered, it is reached using the fewest possible edges.

This is why BFS guarantees shortest path in an unweighted graph (or a graph where every edge has the same weight).

It does **not** mean BFS finds the minimum total weight when edge weights differ.

## 2.3 Pattern recognition

Look for:

- Shortest path with the fewest edges or moves.
- Minimum number of transformations.
- Level-by-level processing.
- Spread or propagation over time.
- Minimum steps on a grid.
- Multiple starting points that expand together.

Examples from the source notes: Rotten Oranges, 0/1 Matrix, Word Ladder.

## 2.4 Basic BFS

```python
from collections import deque

def bfs(graph, start):
    visited = {start}
    queue = deque([start])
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

### Why mark `visited` when enqueuing?

Imagine node `3` can be reached from both node `1` and node `2`.

If we mark it only when dequeuing, both parents can enqueue `3`. The queue may contain duplicate copies, causing repeated work and potentially incorrect parent/distance handling.

Marking at enqueue time means:

- The first discovery claims the node.
- It enters the queue once.
- In an unweighted graph, that first discovery is already its shortest distance.

This is one of the most important BFS implementation details.

## 2.5 Visual dry run

Consider:

```text
        0
       / \
      1   2
     / \   \
    3   4   5
```

Adjacency:

```python
graph = {
    0: [1, 2],
    1: [3, 4],
    2: [5],
    3: [],
    4: [],
    5: []
}
```

Starting at `0`:

| Step | Node processed | Queue after adding new neighbours | Newly discovered |
|---|---:|---|---|
| Start | — | `[0]` | `0` |
| 1 | 0 | `[1, 2]` | `1, 2` |
| 2 | 1 | `[2, 3, 4]` | `3, 4` |
| 3 | 2 | `[3, 4, 5]` | `5` |
| 4 | 3 | `[4, 5]` | — |
| 5 | 4 | `[5]` | — |
| 6 | 5 | `[]` | — |

BFS order:

```text
0 → 1 → 2 → 3 → 4 → 5
```

Distances from node 0:

```text
dist[0] = 0
dist[1] = 1
dist[2] = 1
dist[3] = 2
dist[4] = 2
dist[5] = 2
```

## 2.6 Shortest distances and path reconstruction

To reconstruct a shortest path, store the parent that first discovered each node.

```python
from collections import deque

def shortestPathUnweighted(graph, start, target):
    queue = deque([start])
    parent = {start: None}

    while queue:
        node = queue.popleft()

        if node == target:
            break

        for neighbor in graph[node]:
            if neighbor not in parent:
                parent[neighbor] = node
                queue.append(neighbor)

    if target not in parent:
        return None

    path = []
    node = target

    while node is not None:
        path.append(node)
        node = parent[node]

    path.reverse()
    return path
```

The `parent` dictionary doubles as the visited structure. A node is added only once.

## 2.7 Multi-source BFS

Sometimes the problem has multiple starting locations.

Example: several rotten oranges spread to neighbouring fresh oranges. Starting a separate BFS from every rotten orange repeats work. Instead, enqueue all initial rotten oranges at time zero.

```python
from collections import deque

def multiSourceDistances(graph, sources):
    queue = deque()
    dist = {}

    for source in sources:
        if source not in dist:
            dist[source] = 0
            queue.append(source)

    while queue:
        node = queue.popleft()

        for neighbor in graph[node]:
            if neighbor not in dist:
                dist[neighbor] = dist[node] + 1
                queue.append(neighbor)

    return dist
```

All sources expand together. The distance of a node is its shortest distance from **any** source.

## 2.8 Disconnected graphs

A BFS from one source visits only the vertices reachable from that source.

To traverse every component:

```python
def bfsAllComponents(graph):
    visited = set()
    components = []

    for start in graph:
        if start in visited:
            continue

        component = []
        queue = deque([start])
        visited.add(start)

        while queue:
            node = queue.popleft()
            component.append(node)

            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)

        components.append(component)

    return components
```

For a directed graph, these are reachability groups obtained by starting from each still-unvisited vertex; they are **not** necessarily strongly connected components.

## 2.9 Complexity

With an adjacency list:

- **Time:** O(V + E), because each vertex is enqueued once and each adjacency entry is examined once.
- **Space:** O(V) for visited/distance/parent storage and the queue.

For an adjacency matrix, scanning all potential neighbours costs O(V²).

**Invariant to remember:** when a node is first discovered by BFS, its distance in number of edges from the source is already minimal.

---

# 3. Pattern 2 — DFS (Depth-First Search)

## 3.1 Problem understanding

DFS explores one branch as deeply as possible before backtracking and trying another branch.

Think of exploring a cave system. Choose a tunnel, continue until no unexplored tunnel remains, then return to the last junction with another option.

DFS uses:

- Recursion, which uses the language call stack.
- Or an explicit stack.

## 3.2 Pattern recognition

Look for:

- Does a path exist?
- Which vertices are reachable?
- Count connected components.
- Flood fill.
- Explore all possibilities or enumerate paths.
- Cycle detection (with the correct directed/undirected logic).
- Topological sort and SCC algorithms.

DFS is a traversal primitive. It is not automatically a shortest-path algorithm.

## 3.3 Recursive DFS

```python
def dfs(graph, start):
    visited = set()
    order = []

    def visit(node):
        visited.add(node)
        order.append(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                visit(neighbor)

    visit(start)
    return order
```

Mark the node as visited immediately upon entering it. Otherwise, an undirected edge can send the recursion straight back to the previous node forever.

## 3.4 Iterative DFS

```python
def dfsIterative(graph, start):
    visited = {start}
    stack = [start]
    order = []

    while stack:
        node = stack.pop()
        order.append(node)

        for neighbor in reversed(graph[node]):
            if neighbor not in visited:
                visited.add(neighbor)
                stack.append(neighbor)

    return order
```

Reversing the neighbour list can make the iterative version's order align with a recursive DFS that visits neighbours in their original order. Exact DFS order is usually dependent on adjacency ordering; most problems care about reachability or grouping, not one unique DFS sequence.

## 3.5 DFS dry run

```text
        0
       / \
      1   2
      |   |
      3   4
```

If neighbours are considered left to right:

```text
Visit 0
  Visit 1
    Visit 3
    No unvisited neighbour → return to 1 → return to 0
  Visit 2
    Visit 4
```

One valid DFS order:

```text
0 → 1 → 3 → 2 → 4
```

The important feature is the deep-first exploration, not the exact order in every graph.

## 3.6 Connected components in an undirected graph

A single DFS discovers one connected component. To count all components, start a DFS from every vertex that has not already been visited.

```python
def countComponents(n, edges):
    graph = [[] for _ in range(n)]

    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()
    count = 0

    def dfs(node):
        visited.add(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)

    for node in range(n):
        if node not in visited:
            count += 1
            dfs(node)

    return count
```

Each new DFS start identifies one previously undiscovered component.

## 3.7 Grid traversal: a graph hidden inside a matrix

The source cross-references Islands, Enclaves, Closed Islands, and Pacific Atlantic Water Flow under grid traversal. The same graph ideas apply.

Think of each valid cell as a vertex. An edge exists between cells that are allowed to move into one another—commonly the four orthogonal neighbours.

```text
        up
         ↑
 left ← cell → right
         ↓
        down
```

The four direction offsets:

```python
directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]
```

A reusable flood-fill DFS:

```python
def floodFill(grid, start_row, start_col):
    rows = len(grid)
    cols = len(grid[0]) if rows else 0

    if not (0 <= start_row < rows and 0 <= start_col < cols):
        return

    if grid[start_row][start_col] == 0:
        return

    stack = [(start_row, start_col)]
    grid[start_row][start_col] = 0  # mark when adding

    while stack:
        r, c = stack.pop()

        for dr, dc in directions:
            nr, nc = r + dr, c + dc

            if (
                0 <= nr < rows
                and 0 <= nc < cols
                and grid[nr][nc] == 1
            ):
                grid[nr][nc] = 0
                stack.append((nr, nc))
```

This version modifies the grid to mark visited cells. If the input must be preserved, use a separate `visited` matrix or set.

**Why mark when pushing?** A cell may be adjacent to several current frontier cells. Marking immediately prevents it from being pushed more than once.

For a grid with `R` rows and `C` columns:

- **Time:** O(R × C), because each cell is processed at most once and has at most four neighbours.
- **Space:** O(R × C) worst case for the stack or visited structure.

For 8-direction movement, include diagonal offsets too. Always follow the movement rules in the problem.

## 3.8 Pacific Atlantic: reverse the direction of reasoning

A common grid insight is to reverse the search.

The forward question is: “From which cells can water flow to the Pacific or Atlantic?”

Instead of starting at every cell and repeatedly flowing downhill, begin at the ocean borders and move inward to cells from which water could have flowed to that ocean.

When traversing in reverse, from a cell of height `h`, you may move to a neighbour of height `>= h`. This finds all cells reachable from the ocean under the reversed condition.

Run a multi-source DFS or BFS from each ocean's border, then intersect the two visited sets.

This is still graph reachability; the key optimisation is choosing the direction that avoids repeating searches from every cell.

## 3.9 Complexity

With an adjacency list:

- **Time:** O(V + E).
- **Space:** O(V) for visited and the recursion/explicit stack.

Recursive DFS can hit recursion-depth limits on a long chain. An iterative stack is often safer for large inputs in Python.

**Invariant to remember:** DFS marks a vertex when entering it, explores all unvisited neighbours, and backtracks only when the current branch has no unvisited neighbour left.

---

# 4. Pattern 3 — Cycle Detection

Cycle detection must be split into **undirected** and **directed** graphs. The reason is that an edge back to a previously visited vertex has different meanings in the two structures.

## 4.1 Undirected graph: visited neighbour that is not the parent

In an undirected graph, every edge appears in both adjacency lists.

Suppose DFS travels:

```text
0 — 1 — 2
```

When DFS is at node `1`, its neighbours include `0` and `2`. Node `0` is already visited, but that is just the edge we used to arrive at `1`; it is not a cycle.

Therefore:

- If a neighbour is unvisited, continue DFS.
- If a neighbour is visited and is not the parent, a cycle exists.

```python
def hasCycleUndirected(n, edges):
    graph = [[] for _ in range(n)]

    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = [False] * n

    def dfs(node, parent):
        visited[node] = True

        for neighbor in graph[node]:
            if not visited[neighbor]:
                if dfs(neighbor, node):
                    return True
            elif neighbor != parent:
                return True

        return False

    for node in range(n):
        if not visited[node] and dfs(node, -1):
            return True

    return False
```

This common parent-vertex implementation assumes a simple undirected graph without parallel edges. If parallel edges are allowed, track the parent **edge ID** instead of only the parent vertex; a second edge to the same parent can form a length-two multigraph cycle.

## 4.2 Directed graph: track the current DFS path

In a directed graph, an edge to a previously visited node does not necessarily indicate a cycle. That node may belong to a branch that has already finished.

We need to know whether the neighbour is part of the **current active DFS path**.

Use three states:

- `0` = unvisited (white)
- `1` = currently in the recursion path (gray)
- `2` = fully processed (black)

A directed cycle exists when DFS encounters a gray node.

```python
def hasCycleDirected(n, graph):
    state = [0] * n

    def dfs(node):
        state[node] = 1

        for neighbor in graph[node]:
            if state[neighbor] == 1:
                return True

            if state[neighbor] == 0 and dfs(neighbor):
                return True

        state[node] = 2
        return False

    for node in range(n):
        if state[node] == 0 and dfs(node):
            return True

    return False
```

The transition to state `2` happens only after every outgoing neighbour has been handled.

## 4.3 Why `visited` alone is insufficient for directed graphs

Consider:

```text
0 → 2
↓
1
```

and suppose both `1` and `2` are reached from `0` but there is no edge back to an active ancestor. A directed edge into an already completed node does not create a cycle.

A plain visited set cannot distinguish:

- A node that is still an ancestor in the current recursion path.
- A node whose DFS exploration has already finished.

The recursion-state array makes that distinction explicit.

## 4.4 DSU as another undirected cycle detector

For an undirected edge list, Union-Find can detect a cycle while edges are added.

For each edge `(u, v)`:

- If `find(u) == find(v)`, the endpoints are already connected; adding this edge closes a cycle.
- Otherwise, union their components.

This is particularly convenient for problems such as Redundant Connection.

## 4.5 Complexity

With adjacency lists:

- **Time:** O(V + E).
- **Space:** O(V) for state and recursion stack.

For DSU cycle detection over an edge list, time is O(E α(V)) amortized with path compression and union by rank/size.

**Invariant to remember:**

- Undirected DFS: a visited neighbour other than the parent indicates a cycle (under the simple-graph assumption).
- Directed DFS: a neighbour currently on the recursion path indicates a cycle.

---

# 5. Pattern 4 — Topological Sort

## 5.1 Problem understanding

Topological sorting orders the vertices of a directed graph so every dependency appears before the task that depends on it.

If edge `u -> v` means “u must happen before v”, then `u` must appear earlier than `v` in the ordering.

Example:

```text
0 ──→ 2 ──→ 3
       ↑
1 ─────┘
```

Both `0` and `1` must be completed before `2`; `2` must be completed before `3`.

A topological ordering is possible **only when the directed graph is acyclic** (a DAG).

## 5.2 Pattern recognition

Look for:

- Course prerequisites.
- Task dependencies.
- Build order.
- Package installation order.
- A valid ordering where prerequisites come first.
- Alien Dictionary (the graph-based character-order problem).

## 5.3 Kahn's Algorithm: derive it using in-degree

The **in-degree** of a vertex is the number of incoming edges.

A task with in-degree zero has no remaining prerequisite. It is safe to process now.

Kahn's algorithm repeatedly:

1. Put every in-degree-zero vertex into a queue.
2. Remove one such vertex and append it to the answer.
3. For every outgoing edge, reduce the neighbour's in-degree.
4. When a neighbour reaches zero, add it to the queue.
5. Continue until the queue is empty.

```python
from collections import deque

def topologicalSortKahn(n, graph):
    indegree = [0] * n

    for node in range(n):
        for neighbor in graph[node]:
            indegree[neighbor] += 1

    queue = deque(
        node for node in range(n)
        if indegree[node] == 0
    )

    order = []

    while queue:
        node = queue.popleft()
        order.append(node)

        for neighbor in graph[node]:
            indegree[neighbor] -= 1

            if indegree[neighbor] == 0:
                queue.append(neighbor)

    # If not all vertices were emitted, a directed cycle exists.
    if len(order) != n:
        return []

    return order
```

An empty list here is used to signal that no topological ordering exists. In production code, you may prefer returning `None` or a separate success flag to distinguish a cycle from a valid graph with zero vertices.

## 5.4 Dry run

Edges:

```text
0 → 2
1 → 2
2 → 3
```

Initial in-degrees:

| Node | In-degree |
|---|---:|
| 0 | 0 |
| 1 | 0 |
| 2 | 2 |
| 3 | 1 |

Initial queue:

```text
[0, 1]
```

Process:

| Operation | Change |
|---|---|
| Remove 0 | Reduce in-degree of 2 from 2 to 1 |
| Remove 1 | Reduce in-degree of 2 from 1 to 0; enqueue 2 |
| Remove 2 | Reduce in-degree of 3 from 1 to 0; enqueue 3 |
| Remove 3 | No outgoing edges |

One valid result:

```text
[0, 1, 2, 3]
```

Other valid orders can exist. Topological order is generally not unique.

## 5.5 How Kahn's algorithm detects a cycle

If a directed cycle exists, every vertex in that cycle has at least one incoming edge from another vertex in the cycle. None can become in-degree zero solely by removing vertices outside the cycle.

Therefore, the queue eventually empties while some vertices remain unprocessed.

\[
\text{cycle exists} \iff \text{processed vertex count} < V
\]

This is why Kahn's algorithm can both produce an ordering and detect a cycle.

## 5.6 DFS-based topological sort

DFS offers another route.

A node should be placed after all of its outgoing neighbours have been processed. Push it onto a list when DFS finishes it. Reverse the finishing order at the end.

The three-state directed-cycle logic is still needed to reject cycles.

```python
def topologicalSortDFS(n, graph):
    state = [0] * n
    order = []

    def dfs(node):
        state[node] = 1

        for neighbor in graph[node]:
            if state[neighbor] == 1:
                return False

            if state[neighbor] == 0:
                if not dfs(neighbor):
                    return False

        state[node] = 2
        order.append(node)
        return True

    for node in range(n):
        if state[node] == 0:
            if not dfs(node):
                return []

    order.reverse()
    return order
```

## 5.7 Complexity

With adjacency lists:

- **Time:** O(V + E).
- **Space:** O(V) for in-degree/state, queue/stack, and output.

**Invariant to remember:** a vertex is safe to emit when all its prerequisites have already been removed (Kahn's), or after all of its outgoing neighbours have finished (DFS finishing order).

---

# 6. Pattern 5 — Shortest Path

Shortest-path problems are not solved by one universal algorithm. The correct choice depends mainly on edge weights and whether we need one source or all pairs.

## 6.1 First classify the weights

| Graph condition | Algorithm | Why |
|---|---|---|
| Unweighted / every edge has the same positive cost | BFS | Minimum number of edges is minimum cost |
| Weighted, all weights non-negative | Dijkstra | The closest tentative node can be finalised |
| Negative edge weights allowed | Bellman-Ford | Repeated relaxation handles negative edges |
| All-pairs shortest paths | Floyd-Warshall | DP over allowed intermediate vertices |

**Critical warning:** Dijkstra does not work correctly in general when negative-weight edges are present. A path that appears expensive can later become cheaper through a negative edge.

## 6.2 Relaxation: the common operation

Suppose we know the best current distance to `u`, and there is an edge from `u` to `v` with weight `w`.

The route through `u` would cost:

\[
dist[u] + w
\]

If that is better than the current known distance to `v`, update it:

\[
dist[v] = \min(dist[v], dist[u] + w)
\]

This operation is called **relaxing an edge**.

BFS, Dijkstra, Bellman-Ford, and Floyd-Warshall all reason about shortest distances, but differ in the order in which they relax edges and what assumptions make that order valid.

## 6.3 Dijkstra: non-negative weights

### Intuition

Dijkstra always expands the unprocessed vertex with the smallest tentative distance.

Why is that safe when all weights are non-negative?

If the current vertex `u` is the closest unprocessed vertex, any alternative path reaching `u` through another unprocessed vertex cannot improve it: that alternative must first reach a vertex whose tentative distance is at least as large, and then add a non-negative edge cost.

A min-heap helps retrieve the smallest tentative distance efficiently.

### Implementation

```python
import heapq
import math

def dijkstra(n, graph, source):
    dist = [math.inf] * n
    dist[source] = 0

    heap = [(0, source)]

    while heap:
        current_dist, node = heapq.heappop(heap)

        # Ignore outdated heap entries.
        if current_dist != dist[node]:
            continue

        for neighbor, weight in graph[node]:
            if weight < 0:
                raise ValueError("Dijkstra requires non-negative weights")

            new_dist = current_dist + weight

            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                heapq.heappush(heap, (new_dist, neighbor))

    return dist
```

### Why can a node appear in the heap more than once?

A node may first be discovered with distance 10, then later improved to distance 6. The heap can contain both `(10, node)` and `(6, node)`.

When the older entry is popped, the check:

```python
if current_dist != dist[node]:
    continue
```

skips it. This is called lazy deletion.

### Complexity

With an adjacency list and binary min-heap:

- **Time:** O((V + E) log V), commonly written O(E log V) for connected sparse graphs.
- **Space:** O(V + E) including graph storage; the algorithm's distance and heap storage are O(V) to O(E), depending on duplicate heap entries.

For dense graphs represented as a matrix, the simple O(V²) implementation may be competitive.

## 6.4 Bellman-Ford: negative edges

### Intuition

A shortest simple path in a graph with `V` vertices uses at most `V - 1` edges. If a path repeated a vertex, it would contain a cycle; when there is no beneficial negative cycle, removing a non-negative cycle does not make the path worse.

Bellman-Ford repeatedly relaxes **every edge**. After one full pass, paths with one more edge of improvement can propagate. After `V - 1` passes, all shortest simple paths have had enough opportunities to be discovered.

### Implementation

```python
import math

def bellmanFord(n, edges, source):
    dist = [math.inf] * n
    dist[source] = 0

    for _ in range(n - 1):
        changed = False

        for u, v, weight in edges:
            if dist[u] != math.inf and dist[u] + weight < dist[v]:
                dist[v] = dist[u] + weight
                changed = True

        # No relaxation means distances have stabilised.
        if not changed:
            break

    # A further improvement means a reachable negative cycle.
    for u, v, weight in edges:
        if dist[u] != math.inf and dist[u] + weight < dist[v]:
            return None  # reachable negative cycle

    return dist
```

The `dist[u] != inf` guard matters: we should not use an unreachable vertex as the start of a path.

The final check detects a negative cycle reachable from the source. A negative cycle in an unreachable component does not affect shortest paths from this source.

### Dry run from the source example

Edges:

```text
0 → 1 (4)
0 → 2 (5)
1 → 3 (3)
2 → 1 (-6)
```

Initial:

```text
dist = [0, ∞, ∞, ∞]
```

Relaxing edges:

- `0 -> 1`: distance to 1 becomes 4.
- `0 -> 2`: distance to 2 becomes 5.
- `1 -> 3`: distance to 3 becomes 7.
- `2 -> 1`: distance to 1 improves from 4 to -1.

After this pass:

```text
dist = [0, -1, 5, 7]
```

A later pass uses the improved distance to node 1:

- `1 -> 3`: distance to 3 improves from 7 to 2.

Final distances:

```text
[0, -1, 5, 2]
```

The exact pass in which an improvement appears can depend on edge iteration order. The final answer does not.

### Complexity

- **Time:** O(V × E).
- **Space:** O(V) for distances, excluding the edge list.

## 6.5 Floyd-Warshall: all-pairs shortest path

### Intuition

Instead of asking for paths from one source, Floyd-Warshall asks for the shortest distance between every pair.

Imagine gradually allowing more vertices to be used as intermediate stops.

When considering vertex `k`, the best path from `i` to `j` is either:

- The best path already known from `i` to `j`.
- A path that goes from `i` to `k`, then from `k` to `j`.

Therefore:

\[
dist[i][j] =
\min(dist[i][j], dist[i][k] + dist[k][j])
\]

### Implementation

```python
import math

def floydWarshall(n, edges):
    dist = [[math.inf] * n for _ in range(n)]

    for i in range(n):
        dist[i][i] = 0

    for u, v, weight in edges:
        dist[u][v] = min(dist[u][v], weight)

    for k in range(n):
        for i in range(n):
            if dist[i][k] == math.inf:
                continue

            for j in range(n):
                if dist[k][j] == math.inf:
                    continue

                dist[i][j] = min(
                    dist[i][j],
                    dist[i][k] + dist[k][j]
                )

    # A negative diagonal entry indicates a negative cycle.
    has_negative_cycle = any(dist[i][i] < 0 for i in range(n))

    return dist, has_negative_cycle
```

For an undirected weighted graph, add both directions when loading edges. The code above loads a directed edge list.

### Why must `k` be the outer loop?

The DP meaning is: after iteration `k`, paths are allowed to use the first `k` intermediate vertices.

Keeping `k` outermost preserves that progression. Reordering the loops changes the recurrence's interpretation and may fail to compute the intended all-pairs result.

### Complexity

- **Time:** O(V³).
- **Space:** O(V²).

## 6.6 Distinguish shortest path from minimum spanning tree

These two ideas are often confused:

- **Shortest path:** minimise the route cost between a specified source and destination (or source and all destinations).
- **Minimum spanning tree:** minimise the total weight of edges that connect every vertex in a connected undirected graph.

An MST does not generally give the shortest path between every pair.

**Invariant to remember:** first inspect the edge weights. Unweighted → BFS; non-negative weighted → Dijkstra; negative edges → Bellman-Ford; all pairs → Floyd-Warshall.

---

# 7. Pattern 6 — Minimum Spanning Tree (MST)

## 7.1 Problem understanding

A Minimum Spanning Tree connects all vertices in a connected, undirected, weighted graph with minimum total edge weight and no cycle.

Think of laying cables to connect all cities while minimising the total cable length.

A spanning tree with `V` vertices has exactly `V - 1` edges.

If the graph is disconnected, a spanning tree covering every vertex does not exist. The corresponding minimum structure is a **minimum spanning forest**, one MST per connected component.

## 7.2 Pattern recognition

Look for:

- Connect all cities or devices.
- Minimum total cost to link everything.
- Minimum cable / road / pipe length to connect all locations.
- Build a network with no redundant cycles.

This is not a shortest route between two vertices.

## 7.3 Kruskal's Algorithm

### Intuition

Sort all edges by increasing weight. Consider the cheapest edge first.

- If its endpoints are in different connected components, adding it connects two groups without creating a cycle. Accept it.
- If its endpoints are already connected, adding the edge would create a cycle. Skip it.

Union-Find efficiently answers whether two endpoints are already connected.

### Implementation

```python
def kruskal(n, edges):
    # edges: (weight, u, v)
    edges = sorted(edges)

    dsu = DSU(n)
    mst_edges = []
    total_weight = 0

    for weight, u, v in edges:
        if dsu.union(u, v):
            mst_edges.append((u, v, weight))
            total_weight += weight

            if len(mst_edges) == n - 1:
                break

    if n > 0 and len(mst_edges) != n - 1:
        return None  # graph is disconnected

    return total_weight, mst_edges
```

The `DSU` class is implemented in Pattern 7 below.

### Dry run

Edges sorted by weight:

```text
(1, 2, 1)
(0, 3, 2)
(0, 1, 3)
(2, 3, 4)
```

- Add `(1, 2, 1)`: components differ; accept. Cost = 1.
- Add `(0, 3, 2)`: components differ; accept. Cost = 3.
- Add `(0, 1, 3)`: components differ; accept. Cost = 6.
- Examine `(2, 3, 4)`: nodes 2 and 3 are now connected through the selected edges; skip because it would create a cycle.

The MST has 3 edges and total weight 6.

## 7.4 Prim's Algorithm

### Intuition

Prim grows one connected tree.

1. Start from any vertex.
2. Consider all edges crossing from the current tree to vertices outside it.
3. Choose the cheapest such edge.
4. Add the new vertex and its edge.
5. Repeat until every vertex has been included.

A min-heap efficiently chooses the cheapest frontier edge.

```python
import heapq

def prim(n, graph, start=0):
    if n == 0:
        return 0, []

    visited = [False] * n
    heap = [(0, start, -1)]  # weight, node, parent
    total_weight = 0
    mst_edges = []

    while heap and len(mst_edges) < n - 1:
        weight, node, parent = heapq.heappop(heap)

        if visited[node]:
            continue

        visited[node] = True
        total_weight += weight

        if parent != -1:
            mst_edges.append((parent, node, weight))

        for neighbor, edge_weight in graph[node]:
            if not visited[neighbor]:
                heapq.heappush(
                    heap,
                    (edge_weight, neighbor, node)
                )

    if len(mst_edges) != n - 1:
        return None  # graph is disconnected

    return total_weight, mst_edges
```

This version assumes a connected, undirected weighted graph and valid start vertex. The heap can contain outdated edges to already visited vertices; `visited` skips them when popped.

## 7.5 Prim vs Kruskal

| Aspect | Prim | Kruskal |
|---|---|---|
| Growth | Expands one connected tree | Joins separate components |
| Main data structure | Min-heap | Sorted edge list + DSU |
| Natural representation | Adjacency list | Edge list |
| Cycle prevention | Never add an already visited vertex | Never join vertices in the same DSU component |
| Useful intuition | Cheapest edge leaving current tree | Cheapest edge that joins two components |

Kruskal is often straightforward when the input is already an edge list. Prim is natural with adjacency lists and a priority queue. Sparse/dense performance depends on implementation and representation; do not assume one algorithm is always superior based only on the word “dense”.

## 7.6 Complexity

- Kruskal: O(E log E) for sorting, plus near-linear DSU work.
- Prim with adjacency list and binary heap: O(E log V) in the common implementation.
- Both use O(V + E) graph/working storage, depending on representation.

**Invariant to remember:** an edge is accepted only when it safely connects previously separate components (Kruskal) or adds a new vertex to the growing tree (Prim).

---

# 8. Pattern 7 — Disjoint Set Union (Union-Find)

## 8.1 Problem understanding

Union-Find tracks which vertices belong to the same connected component while edges or merge operations are added.

Think of social groups:

- Initially, every person is in their own group.
- `union(a, b)` merges the groups containing `a` and `b`.
- `find(x)` identifies the representative of the group containing `x`.

The representative is an implementation detail; it is not necessarily the smallest vertex or a meaningful label.

## 8.2 Why not run DFS every time?

If edges arrive one by one and we repeatedly need to ask whether two nodes are connected, re-running DFS/BFS after each edge may redo a lot of work.

Union-Find maintains component membership incrementally.

## 8.3 The two operations

### Find

Follow parent pointers until reaching a root. The root is the set representative.

### Union

Find the roots of both vertices. If they are different, connect one root under the other. If they are already equal, both vertices are in the same component and the union changes nothing.

## 8.4 Path compression

Suppose parent pointers look like:

```text
0 ← 1 ← 2 ← 3
```

Calling `find(3)` follows the chain to root 0.

With path compression, every visited node is connected directly to the root:

```text
0
├── 1
├── 2
└── 3
```

Future finds become much faster.

## 8.5 Union by size

When joining two roots, attach the smaller tree under the larger tree. This prevents the structure from becoming unnecessarily tall.

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n
        self.components = n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])

        return self.parent[x]

    def union(self, a, b):
        root_a = self.find(a)
        root_b = self.find(b)

        if root_a == root_b:
            return False

        # Attach smaller component under larger component.
        if self.size[root_a] < self.size[root_b]:
            root_a, root_b = root_b, root_a

        self.parent[root_b] = root_a
        self.size[root_a] += self.size[root_b]
        self.components -= 1

        return True

    def connected(self, a, b):
        return self.find(a) == self.find(b)
```

`union` returns `True` when two previously separate components were merged and `False` when they were already connected.

## 8.6 Dry run

Initially:

```text
parent = [0, 1, 2, 3, 4]
components = 5
```

Perform:

```python
dsu.union(0, 1)
dsu.union(2, 3)
dsu.union(1, 2)
```

Conceptually:

1. Merge `{0}` and `{1}` → `{0, 1}`.
2. Merge `{2}` and `{3}` → `{2, 3}`.
3. Find roots of 1 and 2. They represent `{0, 1}` and `{2, 3}`. Merge → `{0, 1, 2, 3}`.

Now:

```python
dsu.connected(0, 3)  # True
dsu.connected(0, 4)  # False
dsu.components       # 2
```

Exact parent-array contents can differ depending on which root is selected and the union policy. The component relationships are what matter.

## 8.7 Complexity: be precise about “near O(1)”

With path compression and union by size/rank, a sequence of operations takes amortized:

\[
O(\alpha(V))
\]

per operation, where \(\alpha\) is the inverse Ackermann function. It grows so slowly that it is at most a very small number for practical input sizes.

It is common to describe this as **almost constant time**, but it is not mathematically an exact O(1) bound.

## 8.8 When to use Union-Find

- Dynamic connectivity as edges are added.
- Number of connected components.
- Cycle detection in an undirected edge list.
- Kruskal's MST.
- Accounts Merge.
- Number of Islands II, where land cells are added over time.
- Redundant Connection.

For static connected components, a single BFS or DFS may be simpler. Union-Find is especially valuable when connectivity changes incrementally.

**Invariant to remember:** two vertices are in the same component exactly when their `find` operations return the same representative.

---

# 9. Pattern 8 — Bipartite Check

## 9.1 Problem understanding

A graph is bipartite if its vertices can be divided into two groups so every edge connects a vertex in one group to a vertex in the other group.

No edge may connect two vertices in the same group.

Think of assigning people to two teams where every conflict is between teams, never within one team.

## 9.2 The 2-coloring idea

Use two colors, such as 0 and 1.

- Give a starting vertex color 0.
- Every neighbour must receive the opposite color.
- A neighbour's neighbour must receive the original color.
- If an edge ever connects two vertices with the same color, the graph is not bipartite.

This can be implemented with BFS or DFS.

## 9.3 BFS implementation

```python
from collections import deque

def isBipartite(graph):
    n = len(graph)
    color = [-1] * n

    for start in range(n):
        if color[start] != -1:
            continue

        color[start] = 0
        queue = deque([start])

        while queue:
            node = queue.popleft()

            for neighbor in graph[node]:
                if color[neighbor] == -1:
                    color[neighbor] = 1 - color[node]
                    queue.append(neighbor)

                elif color[neighbor] == color[node]:
                    return False

    return True
```

The outer loop matters: a graph may be disconnected. Every component must be checked.

## 9.4 Dry run: even cycle

```text
0 —— 1
|    |
3 —— 2
```

Edges:

```text
0-1, 1-2, 2-3, 3-0
```

Color:

| Node | Color | Reason |
|---|---:|---|
| 0 | 0 | Starting node |
| 1 | 1 | Adjacent to 0 |
| 3 | 1 | Adjacent to 0 |
| 2 | 0 | Adjacent to 1 and 3 |

Every edge connects color 0 to color 1. The graph is bipartite.

## 9.5 Why an odd cycle makes a graph non-bipartite

Around a cycle, colors must alternate:

```text
0 → 1 → 0 → 1 → ...
```

An even cycle returns to the starting vertex with the opposite-color requirement already satisfied.

An odd cycle returns to the starting vertex requiring it to have the opposite color from itself. That is impossible.

A graph is bipartite **if and only if** it contains no odd-length cycle.

This is a useful mathematical characterisation, while 2-coloring is the direct implementation technique.

## 9.6 Complexity

- **Time:** O(V + E).
- **Space:** O(V) for colors and queue.

**Invariant to remember:** every edge must connect opposite colors. A same-color edge proves that no valid two-group assignment exists.

---

# 10. Pattern 9 — Strongly Connected Components (SCC)

## 10.1 Problem understanding

A strongly connected component is a maximal set of vertices in a directed graph where every vertex can reach every other vertex by following edge directions.

Example:

```text
0 → 1 → 2
↑       |
└───────┘

2 → 3 → 4
```

Nodes `{0, 1, 2}` can all reach one another. Nodes `3` and `4` cannot return to the first group, so they are separate SCCs.

## 10.2 Pattern recognition

Look for:

- Mutually reachable groups in a directed graph.
- Strongly connected components.
- Condensing a directed graph into a DAG.
- Grouping mutually dependent states or modules.

Two standard algorithms are:

- Kosaraju's algorithm: two DFS passes.
- Tarjan's algorithm: one DFS pass with discovery indices and low-link values.

The source notes focus on Kosaraju.

## 10.3 Kosaraju's algorithm: why two passes work

### Pass 1 — DFS on the original graph

Run DFS and record vertices in **finishing order**: append a vertex after all its outgoing neighbours have been explored.

The finishing order captures the direction in which SCCs are connected.

### Step 2 — Reverse every edge

Build the transpose graph:

```text
u → v
```

becomes:

```text
v → u
```

### Pass 2 — DFS on the transpose in reverse finishing order

Process vertices from the last-finished to the first-finished (equivalently, pop a stack of finishing order).

Each DFS started from an unvisited vertex collects exactly one SCC.

The order is important: it prevents the second DFS from crossing into a different SCC that should be processed separately.

## 10.4 Implementation

```python
def kosaraju(n, graph):
    visited = [False] * n
    finish_order = []

    # Pass 1: finishing order in the original graph.
    def dfs1(node):
        visited[node] = True

        for neighbor in graph[node]:
            if not visited[neighbor]:
                dfs1(neighbor)

        finish_order.append(node)

    for node in range(n):
        if not visited[node]:
            dfs1(node)

    # Build the transpose graph.
    reversed_graph = [[] for _ in range(n)]

    for node in range(n):
        for neighbor in graph[node]:
            reversed_graph[neighbor].append(node)

    # Pass 2: DFS on transpose in reverse finishing order.
    visited = [False] * n
    components = []

    def dfs2(node, component):
        visited[node] = True
        component.append(node)

        for neighbor in reversed_graph[node]:
            if not visited[neighbor]:
                dfs2(neighbor, component)

    for node in reversed(finish_order):
        if not visited[node]:
            component = []
            dfs2(node, component)
            components.append(component)

    return components
```

## 10.5 Dry run intuition

For:

```text
0 → 1
↑   |
|   ↓
2 ←─┘

2 → 3 → 4
```

The SCCs are:

```text
{0, 1, 2}
{3}
{4}
```

The first DFS discovers finishing times. The second DFS on the reversed graph, in reverse finishing order, groups vertices that can mutually reach one another without leaking into a different component.

The exact finishing sequence depends on adjacency-list ordering. The SCC partition does not.

## 10.6 Condensation graph

If each SCC is compressed into one super-node, edges between SCCs form a DAG. This is called the condensation graph.

Why is it acyclic? If the condensed graph had a directed cycle between components, every component on that cycle could reach every other, so they should have been one larger SCC. That contradicts maximality.

This is useful for reasoning about dependencies at the component level.

## 10.7 Complexity

With adjacency lists:

- First DFS: O(V + E).
- Transpose construction: O(V + E).
- Second DFS: O(V + E).
- **Total time:** O(V + E).
- **Space:** O(V + E) for the transpose, visited state, finishing order, and recursion stacks.

**Invariant to remember:** Kosaraju first orders components by DFS finishing time, then the transpose graph and reverse finishing order isolate one SCC per DFS in the second pass.

---

# 11. How the Patterns Connect

The nine patterns are different answers to different graph questions.

| Pattern | Main question | Core tool |
|---|---|---|
| BFS | What is the fewest-edge distance / what is reachable by levels? | Queue |
| DFS | What can I reach by exploring branches? | Recursion or stack |
| Cycle Detection | Does a traversal reveal a cycle? | Parent tracking or recursion state |
| Topological Sort | What order respects dependencies? | In-degree queue or DFS finish order |
| Shortest Path | What is the minimum route cost? | BFS / Dijkstra / Bellman-Ford / Floyd-Warshall |
| MST | How do I connect all vertices with minimum total edge weight? | Prim / Kruskal |
| Union-Find | Which vertices are in the same dynamically merging component? | Parent forest |
| Bipartite Check | Can vertices be split into two non-conflicting groups? | Two-coloring |
| SCC | Which directed vertices are mutually reachable? | Kosaraju / Tarjan |

## 11.1 BFS vs DFS

| BFS | DFS |
|---|---|
| Explores level by level | Explores deep, then backtracks |
| Uses queue | Uses recursion or stack |
| Shortest path in unweighted graphs | Reachability, components, cycle checks |
| Natural for minimum moves / propagation | Natural for structural exploration |
| Can use multi-source initialization | Can use entry/exit state for directed cycle detection |

Neither traversal is universally better. Choose based on the information the problem asks for.

## 11.2 Cycle detection vs Union-Find

Both can detect an undirected cycle, but they fit different workflows.

- DFS is natural when the graph is already built and you need a full traversal.
- Union-Find is natural when edges arrive incrementally or the input is an edge list.
- Directed cycle detection generally uses DFS recursion states or topological-sort logic, not the basic undirected DSU rule.

## 11.3 Topological sort vs SCC

- Topological sort asks for a valid ordering and exists only for a DAG.
- SCC finds maximal mutually reachable groups even when the directed graph contains cycles.
- Compressing SCCs produces a DAG, which can then be topologically sorted.

## 11.4 Shortest path vs MST

- Shortest path optimises one route between vertices.
- MST optimises the total cost of connecting all vertices.
- An edge set that is optimal for an MST does not generally preserve every pair's shortest path.

---

# 12. Problem → Pattern Cross-References

This table follows the source notes' organisation and keeps each problem in one primary home. A problem can still use ideas from other patterns.

| Problem | Home pattern | Why (and what else it touches) |
|---|---|---|
| Rotten Oranges | BFS | Multi-source BFS models simultaneous spread |
| 0/1 Matrix | BFS | Shortest distance from any zero |
| Word Ladder | BFS | Each valid one-letter transformation is an unweighted edge |
| Number of Islands | Grid Traversal (DFS/BFS) | Flood-fill connected land cells |
| Enclaves / Closed Islands | Grid Traversal (DFS/BFS) | Explore connected regions and boundary reachability |
| Pacific Atlantic Water Flow | Grid Traversal (reverse multi-source DFS/BFS) | Start from ocean borders and move inward |
| Path Exists / Reachability | DFS or BFS | Explore from the source |
| Connected Components | DFS or BFS | Start a traversal at each unvisited vertex |
| Redundant Connection | Cycle Detection / Union-Find | The edge joining already-connected endpoints closes a cycle |
| Course Schedule I / II | Topological Sort | Cycle detection plus dependency ordering |
| Build Systems / Task Dependencies | Topological Sort | Prerequisites must appear before dependants |
| Network Delay Time | Shortest Path — Dijkstra | Non-negative weighted single-source distances |
| Cheapest Flights Within K Stops | Shortest Path — constrained relaxation | Bellman-Ford-style relaxation with a hop limit |
| Swim in Rising Water | Shortest Path / modified Dijkstra | Minimise the maximum elevation encountered |
| Path with Minimum Effort | Shortest Path / modified Dijkstra | Minimise the maximum edge difference on a path |
| All-Pairs Shortest Path | Floyd-Warshall | Compute distances between every pair |
| Minimum Cost to Connect All Cities | MST | Connect all vertices with minimum total weight |
| Accounts Merge | Union-Find | Merge records sharing common identifiers |
| Number of Islands II | Union-Find | Dynamic connectivity as cells are added |
| Is Graph Bipartite? | Bipartite Check | Test whether 2-coloring is possible |
| Strongly Connected Components | SCC | Group mutually reachable vertices |
| Alien Dictionary | Topological Sort | Derive character precedence edges, then order the DAG |

### Clarification retained from the source notes

**Verifying an Alien Dictionary** (the pairwise string-order comparison problem) is not the same as **Alien Dictionary** (the graph problem that derives character precedence constraints and topologically sorts them). The former belongs with string ordering; the latter belongs under topological sort.

---

# 13. Graph Problem Decision Flow

Use this as a reasoning aid after understanding the prompt.

```mermaid
flowchart TD
    A([Graph Problem]) --> B{What are you asked to find?}
    B -->|Reachability / components| C{Need shortest distance?}
    C -->|No| D[DFS or BFS]
    C -->|Yes| E{Edge weights?}
    E -->|Unweighted / equal| F[BFS]
    E -->|Non-negative| G[Dijkstra]
    E -->|Negative allowed| H[Bellman-Ford]
    E -->|All pairs| I[Floyd-Warshall]
    B -->|Dependency order| J[Topological Sort]
    J --> K{All vertices emitted?}
    K -->|No| L[Directed cycle exists]
    K -->|Yes| M[Valid topological order]
    B -->|Cycle? | N{Graph directed?}
    N -->|No| O[DFS parent check or DSU]
    N -->|Yes| P[DFS recursion states or Kahn]
    B -->|Minimum cost to connect all| Q[Minimum Spanning Tree]
    Q --> R[Prim or Kruskal]
    B -->|Dynamic connectivity| S[Union-Find]
    B -->|Two groups / two colors| T[Bipartite Check]
    B -->|Mutually reachable groups| U[SCC: Kosaraju or Tarjan]
```

---

# 14. A Repeatable Method for Solving Graph Problems

## Step 1 — Define the vertices and edges

Ask: what represents a node, and when should two nodes be connected?

In a grid, a cell is often a vertex. In Word Ladder, a word is a vertex and a one-letter transformation is an edge. In a course schedule, a course is a vertex and a prerequisite relation is a directed edge.

## Step 2 — Classify the graph

Write down:

- Directed or undirected?
- Weighted or unweighted?
- Can weights be negative?
- Can it be disconnected?
- Are there self-loops or parallel edges?
- Are vertices dense integer IDs, or arbitrary labels?

These details are algorithm constraints, not implementation trivia.

## Step 3 — State the exact output

Is the task asking for:

- Reachability?
- Number of components?
- A cycle?
- A valid dependency order?
- Fewest edges?
- Minimum total route weight?
- Minimum cost to connect the entire graph?
- A two-group assignment?
- Mutually reachable groups?

Do not solve a shortest-path problem with an MST algorithm or vice versa.

## Step 4 — Select the traversal or algorithm

| Requirement | First candidate |
|---|---|
| Reachability / flood fill | DFS or BFS |
| Fewest edges / moves | BFS |
| Multi-source spread | Multi-source BFS |
| Directed/undirected cycle | Correct cycle-detection variant |
| Dependency ordering | Topological sort |
| Weighted shortest path | Match weights to Dijkstra / Bellman-Ford |
| All-pairs distances | Floyd-Warshall |
| Minimum total connection cost | Prim / Kruskal |
| Incremental component merging | Union-Find |
| Two-group division | Bipartite 2-coloring |
| Directed mutual reachability | SCC |

## Step 5 — Define the state before coding

Examples:

- BFS: `visited`, `dist`, `parent`.
- Directed DFS cycle detection: `state` with unvisited/active/finished.
- Kahn: `indegree`, queue, output order.
- Dijkstra: `dist`, min-heap.
- Bellman-Ford: `dist`, edge list, number of relaxation passes.
- DSU: `parent`, `size` or `rank`.
- Bipartite: `color`.
- Kosaraju: `visited`, `finish_order`, transpose graph.

## Step 6 — Be precise about when a node is marked

- BFS: mark visited when enqueuing.
- DFS: mark visited when entering.
- Directed cycle detection: mark active on entry and finished on exit.
- Dijkstra: a tentative distance may improve more than once; skip stale heap entries.
- Union-Find: compare component representatives, not the raw parent values.

## Step 7 — Dry run a graph that exposes edge cases

Try:

- A disconnected graph.
- A cycle.
- A chain.
- A node with multiple paths to it.
- A directed edge into an already finished node.
- A zero-weight edge.
- A negative edge (for algorithms that allow it).
- Equal-weight edges.
- A graph with one vertex or no edges.

## Step 8 — Derive complexity from vertices and edges

For adjacency-list traversals, the standard bound is O(V + E). For shortest paths and MSTs, include the heap or sorting cost. For matrices, remember the O(V²) storage and scanning cost.

---

# 15. Final Mental Models

1. **A graph is defined by its relationships:** first decide what the vertices and edges mean.
2. **BFS moves in rings:** first discovery gives the fewest-edge path in an unweighted graph.
3. **DFS goes deep and backtracks:** useful for reachability, components, flood fill, and structural checks.
4. **Cycle detection depends on direction:** undirected graphs need parent awareness; directed graphs need current-path state.
5. **Topological order is prerequisite order:** it exists exactly when the directed graph is acyclic.
6. **Shortest path depends on weights:** BFS, Dijkstra, Bellman-Ford, and Floyd-Warshall have different assumptions.
7. **MST connects everything cheaply:** it optimises total connection cost, not every pair's route.
8. **Union-Find tracks merging groups:** compare representatives and use path compression with union by size/rank.
9. **Bipartite means 2-colorable:** an odd cycle makes two-coloring impossible.
10. **SCC means mutual reachability:** Kosaraju uses finishing order and the transposed graph to isolate components.

> **The unifying move for graph problems:** define the graph, classify its edges, and name the exact property you need. Once those are clear, the right traversal, state, and algorithm usually follow.
