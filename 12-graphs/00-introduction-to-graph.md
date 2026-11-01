---
title: Introduction to Graph
tags:
  - Graph
  - BFS
  - DFS
  - Data Structure
---

# Introduction to Graph

## What is a graph?

A graph is a collection of **vertices** (nodes) connected by **edges**. Unlike trees, graphs have no root, no parent-child hierarchy, and can have cycles.

```plaintext
    A --- B
    |     |
    C --- D --- E
```

- **Vertices**: A, B, C, D, E
- **Edges**: A-B, A-C, B-D, C-D, D-E

Graphs model anything with pairwise relationships: maps, social networks, dependency chains, web links.

## Graph terminology

| Term                   | Meaning                                        |
|------------------------|------------------------------------------------|
| Vertex / Node          | A point in the graph                           |
| Edge                   | A connection between two vertices              |
| Neighbor / Adjacent    | Two vertices connected by an edge              |
| Degree                 | Number of edges on a vertex                    |
| In-degree / Out-degree | Incoming / outgoing edges on a directed vertex |
| Path                   | A sequence of vertices connected by edges      |
| Cycle                  | A path that starts and ends at the same vertex |
| Connected              | Every vertex is reachable from every other     |
| Component              | A maximal set of connected vertices            |

## Types of graphs

### Directed vs. undirected

**Undirected**: edges have no direction — A-B means you can go A→B or B→A.

**Directed (digraph)**: edges have direction — A→B does not imply B→A.

```plaintext
Undirected: A --- B       Directed: A --→ B
```

### Weighted vs. unweighted

**Weighted**: each edge carries a value (distance, cost, capacity).

**Unweighted**: all edges are equal — we count hops, not weights.

### Cyclic vs. acyclic

**Cyclic**: contains at least one cycle.

**Acyclic**: no cycles. A directed acyclic graph is a **DAG** — useful for dependency ordering (topological sort).

### Connected vs. disconnected

**Connected** (undirected): every vertex reaches every other. A disconnected graph has multiple components.

**Strongly connected** (directed): every vertex reaches every other following edge directions.

## Graph representations

### Adjacency list (use this for most problems)

For each vertex, store the list of its neighbors. In Python: a `dict` mapping each node to its neighbor list.

```python
# Undirected graph
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D'],
    'C': ['A', 'D'],
    'D': ['B', 'C', 'E'],
    'E': ['D'],
}

# Directed graph (A→B, A→C, B→D)
graph = {
    'A': ['B', 'C'],
    'B': ['D'],
    'C': [],
    'D': [],
}
```

Space: $O(V + E)$ — proportional to the actual number of edges, not the square.

**Building from an edge list** is the most common setup in problems:

```python
from collections import defaultdict

def build_graph(n: int, edges: list[list[int]]) -> dict:
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)   # remove for directed graph
    return graph
```

### Adjacency matrix

A 2D grid where `matrix[u][v] = 1` if an edge exists.

```python
n = 4
matrix = [[0] * n for _ in range(n)]
matrix[0][1] = 1  # edge 0→1
matrix[1][0] = 1  # edge 1→0 (undirected)
```

Space: $O(V^2)$. Use when the graph is dense (nearly all edges present) or you need $O(1)$ edge lookups. Rarely needed in interview problems.

## Graph traversal

Two fundamental algorithms for visiting every reachable vertex:

### Breadth-First Search (BFS)

Visits vertices level by level — all vertices at distance 1, then distance 2, etc. Uses a queue.

**Use BFS when**: finding the shortest path (fewest hops) in an unweighted graph.

```python
from collections import deque

def bfs(graph: dict, start: int) -> list[int]:
    visited = set([start])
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

```plaintext
Graph: 0-1, 0-2, 1-3, 2-3, 3-4

BFS from 0:
  level 0: [0]
  level 1: [1, 2]   (neighbors of 0)
  level 2: [3]      (neighbors of 1 and 2 not yet visited)
  level 3: [4]      (neighbors of 3)
```

### Depth-First Search (DFS)

Follows one path as far as possible before backtracking. Can be recursive or iterative with a stack.

**Use DFS when**: checking connectivity, detecting cycles, or exploring all paths.

```python
def dfs(graph: dict, start: int) -> list[int]:
    visited = set()
    order = []

    def explore(node):
        visited.add(node)
        order.append(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                explore(neighbor)

    explore(start)
    return order

# Iterative version (avoids recursion limit)
def dfs_iterative(graph: dict, start: int) -> list[int]:
    visited = set([start])
    stack = [start]
    order = []

    while stack:
        node = stack.pop()
        order.append(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                stack.append(neighbor)

    return order
```

## Complexity

| Operation      | Adjacency list | Adjacency matrix |
|----------------|----------------|------------------|
| Space          | $O(V + E)$     | $O(V^2)$         |
| BFS / DFS      | $O(V + E)$     | $O(V^2)$         |
| Check edge u→v | $O(\deg(u))$   | $O(1)$           |

For sparse graphs ($E \ll V^2$), the adjacency list is always better.

## Counting connected components

A common pattern: run DFS/BFS from every unvisited vertex, incrementing a counter each time a new traversal starts.

```python
def count_components(n: int, edges: list[list[int]]) -> int:
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()
    components = 0

    def dfs(node):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)

    for node in range(n):
        if node not in visited:
            dfs(node)
            components += 1

    return components
```

## Cycle detection

### Undirected graph: DFS with parent tracking

When visiting a neighbor, ignore the edge back to the parent. Otherwise, every ordinary edge would look like a cycle because undirected edges work in both directions.

A cycle exists if DFS reaches a visited neighbor that is not the node we came from.

```python
def has_cycle_undirected(graph: dict, n: int) -> bool:
    visited = set()

    def dfs(node, parent):
        visited.add(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                if dfs(neighbor, node):
                    return True
            elif neighbor != parent:
                return True   # visited non-parent neighbor = cycle

        return False

    for node in range(n):
        if node not in visited:
            if dfs(node, -1):
                return True
    return False
```

### Directed graph: DFS with three colors

- **White (0)**: unvisited
- **Gray (1)**: in the current DFS path (recursion stack)
- **Black (2)**: fully processed

A cycle exists if DFS reaches a gray node — it means we found a back edge to an ancestor.

```python
def has_cycle_directed(graph: dict, n: int) -> bool:
    color = [0] * n  # 0=white, 1=gray, 2=black

    def dfs(node):
        if color[node] == 1:
            return True   # back edge = cycle

        color[node] = 1  # mark gray: in current path
        for neighbor in graph[node]:
            if color[neighbor] == 0:
                if dfs(neighbor):
                    return True

        color[node] = 2  # mark black: fully explored
        return False

    for node in range(n):
        if color[node] == 0:
            if dfs(node):
                return True
    return False
```

## DFS path construction

BFS finds the **shortest** path. DFS finds **a** path or **all** paths. The difference is in how you track the path through the recursion.

### Find one path (recursive)

Maintain a `path` list as you go. When you reach the target, return it. When a branch leads nowhere, **pop the node back off** (backtrack) before trying the next neighbor.

```python
def dfs_find_path(graph: dict, start: int, target: int) -> list[int]:
    path = []
    explored = set()   # nodes permanently done — never cleared on backtrack

    def dfs(node) -> bool:
        explored.add(node)
        path.append(node)

        if node == target:
            return True

        for neighbor in graph[node]:
            if neighbor not in explored:
                if dfs(neighbor):
                    return True

        path.pop()   # this branch failed — undo before trying the next one
        return False

    if dfs(start):
        return path

    return []
```

```plaintext
Graph: 0-1, 0-2, 1-3, 2-3, 3-4    find path from 0 to 4

dfs(0): path=[0]
  dfs(1): path=[0,1]
    dfs(3): path=[0,1,3]
      dfs(4): path=[0,1,3,4] → target found! return True
    return True
  return True
return [0,1,3,4]
```

The `path.pop()` at the bottom is what makes it work. Without it, failed branches would leave their nodes in `path` and pollute the result.

> **Why `explored` is never cleared on backtrack:** when DFS visits node X and fails, it has checked every neighbor of X that wasn't already blocked. Since `explored` only ever grows, any future attempt to visit X would have the same or more nodes blocked — so X still can't find target. Permanently marking X as done is safe, and skipping it later saves work.
>
> This is the key difference from "find all paths" (see below), where the set must track only the *current path* and be cleaned up on backtrack — because separate branches legitimately need to reuse the same nodes.

### Find one path (iterative)

Store the path built so far alongside each node on the stack. When a node is popped, its entry already carries the full path that led there.

```python
def dfs_find_path_iterative(graph: dict, start: int, target: int) -> list[int]:
    if start == target:
        return [start]

    stack = [(start, [start])]   # (node, path_so_far)
    visited = {start}

    while stack:
        node, path = stack.pop()

        if node == target:
            return path

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                stack.append((neighbor, path + [neighbor]))

    return []
```

Each stack entry is `(node, path)` — the path is a list of all nodes visited to get here. This uses more memory than the recursive version because the stack holds full path copies, but it avoids the call-stack depth limit.

### Find all paths

Pass the current path as an argument into each recursive call. Each call receives its own copy of the path (`path + [neighbor]` creates a new list), so there is nothing to undo — different branches never share the same list.

To avoid revisiting nodes within the **same path**, check `neighbor not in path` instead of maintaining a separate `visited` set.

```python
def dfs_all_paths(graph: dict, start: int, target: int) -> list[list[int]]:
    result = []

    def dfs(node, path):
        if node == target:
            result.append(path)
            return

        for neighbor in graph[node]:
            if neighbor not in path:          # not already on this path (avoid cycle)
                dfs(neighbor, path + [neighbor])

    dfs(start, [start])
    return result
```

```plaintext
Graph: 0-1, 0-2, 1-3, 2-3, 3-4   find all paths from 0 to 4

dfs(0, [0])
  dfs(1, [0,1])
    dfs(3, [0,1,3])
      dfs(4, [0,1,3,4]) → target! record [0,1,3,4]
  dfs(2, [0,2])
    dfs(3, [0,2,3])
      dfs(4, [0,2,3,4]) → target! record [0,2,3,4]

Result: [[0,1,3,4], [0,2,3,4]]
```

Because `path + [neighbor]` is a new list each time, the `[0,1]` path in the first branch is completely separate from the `[0,2]` path in the second branch — modifying one never affects the other.

## BFS for shortest path

BFS naturally finds the shortest path in an unweighted graph. Extend each node's record with its distance, or reconstruct the path via a parent map.

```python
from collections import deque

def shortest_path(graph: dict, start: int, end: int) -> int:
    if start == end:
        return 0

    visited = set([start])
    queue = deque([(start, 0)])  # (node, distance)

    while queue:
        node, dist = queue.popleft()
        for neighbor in graph[node]:
            if neighbor == end:
                return dist + 1
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, dist + 1))

    return -1  # not reachable
```
