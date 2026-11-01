---
title: Longest Cycle in a Graph
difficulty: Hard
leetcode_title: Longest Cycle in a Graph
leetcode: https://leetcode.com/problems/longest-cycle-in-a-graph/
tags:
  - Graph
  - DFS
  - Cycle Detection
  - Topological Sort
---

# Longest Cycle in a Graph

## Problem description

You are given a directed graph of `n` nodes numbered from `0` to `n - 1`, where each node has **at most one** outgoing edge.

The graph is represented by a 0-indexed integer array `edges` of length `n`, where `edges[i]` indicates the node that node `i` has an edge to. If node `i` has no outgoing edge, `edges[i] == -1`.

Return the **length of the longest cycle** in the graph. If no cycle exists, return `-1`.

The length of a cycle is the number of nodes in it.

## Examples

**Example 1:**

```plaintext
Input: edges = [3,3,4,2,3]
Output: 3

Graph:
  0 → 3
  1 → 3
  2 → 4 → 3 → 2   ← cycle of length 3
```

**Example 2:**

```plaintext
Input: edges = [2,-1,3,1]
Output: -1

Graph: 0 → 2 → 3 → 1 → (none)   no cycle
```

## Constraints

- `n == edges.length`
- `2 <= n <= 10^5`
- `-1 <= edges[i] < n`
- `edges[i] != i`

## Hints

<details>
<summary>Hint 1</summary>

Model this as cycle detection on a directed graph. Use 3-color DFS: white (unvisited), gray (on the current path), black (fully explored). A back edge to a **gray** node means you've found a cycle.

</details>

<details>
<summary>Hint 2</summary>

When you find a cycle (back edge to a gray node), you need its **length**. Keep a `path` list of nodes currently on the DFS stack. Track each node's index in that path. When you land on a gray neighbor, the cycle length is `len(path) - path_index[neighbor]`.

</details>

<details>
<summary>Hint 3</summary>

Since each node has at most one outgoing edge, DFS from each node follows a single chain — no branching. Run DFS from every white node; nodes already colored black are fully resolved and can be skipped.

</details>

## Solution: DFS with 3-color cycle detection + path tracking

### Intuition

The classic approach: use 3-color DFS to detect cycles (white → gray → black), and when a back edge to a gray node is found, reconstruct the cycle length from the current path.

- **White (0)**: unvisited.
- **Gray (1)**: currently on the DFS path (in the recursion stack).
- **Black (2)**: fully explored, no unresolved cycle.

When DFS reaches a gray neighbor, we've found a back edge — that neighbor is an ancestor on the current path. The cycle consists of all nodes from that ancestor up to the current node. Track the index of each gray node in the path to compute the length in O(1).

```plaintext
edges = [3,3,4,2,3]   →   0→3, 1→3, 2→4, 3→2, 4→3

DFS from 0:
  path=[0] color[0]=gray
    path=[0,3] color[3]=gray
      path=[0,3,2] color[2]=gray
        path=[0,3,2,4] color[4]=gray
          neighbor 3: color[3]=gray → cycle!
          path_index[3]=1, current path length = 4
          cycle length = 4 - 1 = 3  ✓
```

Each node's position in the path is tracked via a `path_index` dict. When a back edge to a gray node is found: `cycle_length = len(path) - path_index[neighbor]`.

### Complexity analysis

- Time: $O(n)$ — each node visited at most once; each edge followed at most once (each node has ≤1 outgoing edge).
- Space: $O(n)$ — color array, path, path_index.

```python
from typing import List


class Solution:
    def longestCycle(self, edges: List[int]) -> int:
        n = len(edges)
        WHITE, GRAY, BLACK = 0, 1, 2
        color = [WHITE] * n
        ans = -1

        path = []
        path_index = {}

        def dfs(node):
            nonlocal ans
            color[node] = GRAY
            path_index[node] = len(path)
            path.append(node)

            neighbor = edges[node]
            if neighbor != -1:
                if color[neighbor] == WHITE:
                    dfs(neighbor)
                elif color[neighbor] == GRAY:
                    # Back edge to a gray node — cycle found
                    cycle_len = len(path) - path_index[neighbor]
                    ans = max(ans, cycle_len)

            path.pop()
            del path_index[node]
            color[node] = BLACK

        for node in range(n):
            if color[node] == WHITE:
                dfs(node)

        return ans
```

### Tracing through Example 1

```plaintext
edges = [3,3,4,2,3]   →   0→3, 1→3, 2→4, 3→2, 4→3
color = [W,W,W,W,W]   path=[]   ans=-1

DFS from 0:
  color[0]=G, path_index[0]=0, path=[0]
    neighbor=3, color[3]=W → DFS(3)
    color[3]=G, path_index[3]=1, path=[0,3]
      neighbor=2, color[2]=W → DFS(2)
      color[2]=G, path_index[2]=2, path=[0,3,2]
        neighbor=4, color[4]=W → DFS(4)
        color[4]=G, path_index[4]=3, path=[0,3,2,4]
          neighbor=3, color[3]=G → cycle!
          cycle_len = len(path)(4) - path_index[3](1) = 3
          ans = max(-1, 3) = 3
        path.pop() → path=[0,3,2], color[4]=B
      path.pop() → path=[0,3], color[2]=B
    path.pop() → path=[0], color[3]=B
  path.pop() → path=[], color[0]=B

DFS from 1:
  color[1]=G, path_index[1]=0, path=[1]
    neighbor=3, color[3]=B → skip (already fully explored)
  path.pop() → path=[], color[1]=B

DFS from 2, 3, 4: color != W → skip

Return ans = 3 ✓
```

### Tracing through Example 2

```plaintext
edges = [2,-1,3,1]   →   0→2, 1→(none), 2→3, 3→1
color = [W,W,W,W]   path=[]   ans=-1

DFS from 0:
  color[0]=G, path_index[0]=0, path=[0]
    neighbor=2, color[2]=W → DFS(2)
    color[2]=G, path_index[2]=1, path=[0,2]
      neighbor=3, color[3]=W → DFS(3)
      color[3]=G, path_index[3]=2, path=[0,2,3]
        neighbor=1, color[1]=W → DFS(1)
        color[1]=G, path_index[1]=3, path=[0,2,3,1]
          neighbor=-1 → dead end, no cycle
        path.pop() → path=[0,2,3], color[1]=B
      path.pop() → path=[0,2], color[3]=B
    path.pop() → path=[0], color[2]=B
  path.pop() → path=[], color[0]=B

DFS from 1, 2, 3: color != W → skip

Return ans = -1 ✓
```
