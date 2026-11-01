---
title: Number of Provinces
difficulty: Medium
leetcode_title: Number of Provinces
leetcode: https://leetcode.com/problems/number-of-provinces/
tags:
  - Graph
  - DFS
  - BFS
  - Connected Components
---

# Number of Provinces

## Problem description

There are `n` cities. Some of them are connected, while some are not. If city `a` is connected directly with city `b`, and city `b` is connected directly with city `c`, then city `a` is connected indirectly with city `c`.

A **province** is a group of directly or indirectly connected cities, with no other cities outside the group.

You are given an `n x n` matrix `connections` where `connections[i][j] = 1` if the `i`th city and the `j`th city are directly connected, and `connections[i][j] = 0` otherwise.

Return the total number of provinces.

## Examples

**Example 1:**

```plaintext
Input: connections = [[1,1,0],[1,1,0],[0,0,1]]
Output: 2
Explanation: Cities 0 and 1 are connected → one province. City 2 is isolated → another province.
```

**Example 2:**

```plaintext
Input: connections = [[1,0,0],[0,1,0],[0,0,1]]
Output: 3
Explanation: Each city is isolated → three provinces.
```

## Constraints

- `1 <= n <= 200`
- `n == connections.length`
- `n == connections[i].length`
- `connections[i][j]` is `1` or `0`.
- `connections[i][i] == 1`
- `connections[i][j] == connections[j][i]`

## Hints

<details>
<summary>Hint 1</summary>

A "province" is just another name for a **connected component**. The answer is the number of connected components in the graph.

</details>

<details>
<summary>Hint 2</summary>

Iterate through every city. When you find one that hasn't been visited yet, you've found a new province — start a traversal to mark all cities in that province as visited.

</details>

## Solution 1: DFS

### Intuition

A province is a connected component — a maximal set of nodes where every node is reachable from every other. The classic way to count components:

- Iterate over all vertices.
- When you find an unvisited vertex, you've found a new component — traverse from it to mark every node in that component visited.
- Count how many times you start a fresh traversal.

The input is an adjacency matrix, so neighbors of city `i` are all `j` where `connections[i][j] == 1` and `j != i`.

```plaintext
connections:       Cities:
1 1 0              0 -- 1    2
1 1 0
0 0 1

Unvisited: {0, 1, 2}
Start DFS from 0 → visit 0, visit 1 → component 1
Start DFS from 2 (still unvisited) → visit 2 → component 2
Answer: 2
```

### Complexity analysis

- Time: $O(n^2)$ — we read every cell of the matrix once.
- Space: $O(n)$ — the visited set and recursion/stack depth.

### Recursive

```python
from typing import List


class Solution:
    def find_circle_num(self, connections: List[List[int]]) -> int:
        n = len(connections)
        visited = set()

        def dfs(city):
            visited.add(city)
            for neighbor in range(n):
                if connections[city][neighbor] == 1 and neighbor not in visited:
                    dfs(neighbor)

        provinces = 0
        for city in range(n):
            if city not in visited:
                dfs(city)
                provinces += 1

        return provinces
```

### Iterative

```python
from typing import List


class Solution:
    def find_circle_num(self, connections: List[List[int]]) -> int:
        n = len(connections)
        visited = set()
        provinces = 0

        def dfs(city):
            stack = [city]
            visited.add(city)

            while stack:
                node = stack.pop()
                for neighbor in range(n):
                    if connections[node][neighbor] == 1 and neighbor not in visited:
                        visited.add(neighbor)
                        stack.append(neighbor)

        for city in range(n):
            if city not in visited:
                provinces += 1
                dfs(city)

        return provinces
```

## Solution 2: BFS

### Intuition

BFS works identically for counting components — replace the stack with a queue. The answer is the same; the order in which nodes are visited differs.

```python
from collections import deque
from typing import List


class Solution:
    def find_circle_num(self, connections: List[List[int]]) -> int:
        n = len(connections)
        visited = set()
        provinces = 0

        def bfs(city):
            queue = deque([city])
            visited.add(city)

            while queue:
                node = queue.popleft()
                for neighbor in range(n):
                    if connections[node][neighbor] == 1 and neighbor not in visited:
                        visited.add(neighbor)
                        queue.append(neighbor)

        for city in range(n):
            if city not in visited:
                provinces += 1
                bfs(city)

        return provinces
```
