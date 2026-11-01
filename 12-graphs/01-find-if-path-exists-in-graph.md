---
title: Find if Path Exists in Graph
difficulty: Easy
leetcode_title: Find if Path Exists in Graph
leetcode: https://leetcode.com/problems/find-if-path-exists-in-graph/
tags:
  - Graph
  - BFS
  - DFS
---

# Find if Path Exists in Graph

## Problem description

There is a **bi-directional** graph with `n` vertices, where each vertex is labeled from `0` to `n - 1`. The edges in the graph are represented as a 2D integer array `edges`, where `edges[i] = [ui, vi]` indicates that there is an edge between vertices `ui` and `vi`.

A valid path from vertex `source` to vertex `destination` is a sequence of vertices where each pair of adjacent vertices in the sequence shares an edge, and no vertex appears more than once.

Return `true` if there is a valid path from vertex `source` to vertex `destination`, otherwise return `false`.

## Examples

**Example 1:**

```plaintext
Input: n = 3, edges = [[0,1],[1,2],[2,0]], source = 0, destination = 2
Output: true
Explanation: There are two paths: 0 → 1 → 2 and 0 → 2.
```

**Example 2:**

```plaintext
Input: n = 6, edges = [[0,1],[0,2],[3,5],[5,4],[4,3]], source = 0, destination = 5
Output: false
Explanation: There is no path from 0 to 5. The graph has two separate components.
```

## Constraints

- `1 <= n <= 2 * 10^5`
- `0 <= edges.length <= 2 * 10^5`
- `edges[i].length == 2`
- `0 <= ui, vi <= n - 1`
- `ui != vi`
- `0 <= source, destination <= n - 1`
- There are no duplicate edges.
- There are no self-loops.

## Hints

<details>
<summary>Hint 1</summary>

Start at `source` and explore neighbors. If you reach `destination` at any point, return `True`.

</details>

<details>
<summary>Hint 2</summary>

Use a `visited` set to avoid revisiting nodes — without it, the traversal loops forever in a cyclic graph.

</details>

## Solution 1: BFS

### Intuition

BFS explores all neighbors at the current distance before going deeper. Because the problem only asks whether `destination` is reachable (not the shortest path), BFS and DFS are equally valid. BFS tends to find nearby destinations faster.

```plaintext
n=6, edges: 0-1, 0-2, 3-5, 5-4, 4-3   source=0, destination=5

Graph:  0 -- 1     3 -- 5
        |         |    |
        2         4 --

BFS from 0: visit 0 → enqueue 1, 2
            visit 1 → no new neighbors
            visit 2 → no new neighbors
Queue empty — 5 never reached → False
```

### Complexity analysis

- Time: $O(V + E)$ — each vertex and edge visited at most once.
- Space: $O(V + E)$ — adjacency list and visited set.

```python
from collections import defaultdict, deque
from typing import List


class Solution:
    def valid_path(self, n: int, edges: List[List[int]], source: int, destination: int) -> bool:
        if source == destination:
            return True

        graph = defaultdict(list)
        for u, v in edges:
            graph[u].append(v)
            graph[v].append(u)

        visited = {source}
        queue = deque([source])

        while queue:
            node = queue.popleft()
            if node == destination:
                return True

            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)

        return False
```

## Solution 2: DFS

### Intuition

DFS follows one path as deep as possible before backtracking. For pure reachability, it works just as well as BFS.

### Recursive

```python
from collections import defaultdict
from typing import List


class Solution:
    def validPath(self, n: int, edges: List[List[int]], source: int, destination: int) -> bool:
        graph = defaultdict(list)
        for u, v in edges:
            graph[u].append(v)
            graph[v].append(u)

        visited = set()

        def dfs(node) -> bool:
            if node == destination:
                return True

            visited.add(node)
            for neighbor in graph[node]:
                if neighbor not in visited:
                    if dfs(neighbor):
                        return True

            return False

        return dfs(source)
```

### Iterative

Uses an explicit stack instead of the call stack — avoids Python's recursion limit on large graphs.

```python
from collections import defaultdict
from typing import List


class Solution:
    def validPath(self, n: int, edges: List[List[int]], source: int, destination: int) -> bool:
        if source == destination:
            return True

        graph = defaultdict(list)
        for u, v in edges:
            graph[u].append(v)
            graph[v].append(u)

        visited = {source}
        stack = [source]

        while stack:
            node = stack.pop()
            if node == destination:
                return True

            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    stack.append(neighbor)

        return False
```
