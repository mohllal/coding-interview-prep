---
title: Find Eventual Safe States
difficulty: Medium
leetcode_title: Find Eventual Safe States
leetcode: https://leetcode.com/problems/find-eventual-safe-states/
tags:
  - Graph
  - DFS
  - BFS
  - Cycle Detection
  - Reverse Graph
---

# Find Eventual Safe States

## Problem description

There is a directed graph of `n` nodes with index from `0` to `n - 1`, where each node has some number of outgoing edges.

The graph is given as a 0-indexed 2D integer array `graph` where `graph[i]` is an integer array of nodes that node `i` is adjacent to, meaning there is an edge from node `i` to each node in `graph[i]`.

A node is a **terminal node** if there are no outgoing edges. A node is a **safe node** if every possible path starting from that node leads to a terminal node (or another safe node).

Return an array containing all safe nodes in sorted ascending order.

## Examples

**Example 1:**

```plaintext
Input: graph = [[1,2],[2,3],[5],[0],[5],[],[]]
Output: [2,4,5,6]
Explanation:
  Nodes 5 and 6 are terminal nodes.
  Node 2 leads to 5 → safe.
  Node 4 leads to 5 → safe.
  Nodes 0, 1, 3 form a cycle (0→1→3→0) → unsafe.
```

**Example 2:**

```plaintext
Input: graph = [[1,2,3,4],[1,2],[3,4],[0,4],[]]
Output: [4]
```

## Constraints

- `n == graph.length`
- `1 <= n <= 10^4`
- `0 <= graph[i].length <= n`
- `0 <= graph[i][j] <= n - 1`
- `graph[i]` is sorted in a strictly increasing order.
- The graph may contain self-loops.
- The number of edges in the graph will be in the range `[1, 4 * 10^4]`.

## Hints

<details>
<summary>Hint 1</summary>

A node is unsafe if and only if a cycle is reachable from it. How can you identify those nodes?

</details>

<details>
<summary>Hint 2</summary>

For the BFS approach: reverse the graph and propagate "safe" backward. Terminal nodes in the original graph (out-degree 0) are confirmed safe first. A node becomes safe once all of its original outgoing neighbors are confirmed safe.

</details>

<details>
<summary>Hint 3</summary>

For the DFS approach: use 3-color marking — unvisited (white), on the current path (gray), fully explored (black). If DFS reaches a gray node, a cycle exists and the path is unsafe. A node becomes black only after all its neighbors are confirmed safe.

</details>

## Solution 1: BFS on reverse graph

### Intuition

Start from what we know for certain: **terminal nodes are safe** (no outgoing edges means no path can reach a cycle from there).

Now ask: can we spread this "safe" label to other nodes? Yes — if **every** outgoing path from a node leads to a confirmed-safe destination, then that node is safe too.

The challenge is detecting that moment efficiently. This is where two ideas come together:

1. **Track how many "unresolved" destinations each node has.** Call it `out_degree[node]` — initially equal to the actual out-degree (number of outgoing edges). When one of node's destinations gets confirmed safe, decrement `out_degree`. When it hits 0, all destinations are safe → the node is safe.

2. **Use the reverse graph to find who to notify.** When we confirm node X is safe, we need to tell every node Y that has an edge Y→X: "one of your destinations is now confirmed safe, decrement your count." The reverse graph stores exactly this — `reverse_graph[X]` = all nodes Y where Y→X exists in the original.

This is essentially Kahn's topological sort, but instead of processing nodes with no prerequisites, we're propagating "safety" backward through the graph.

**Why cycle nodes never become safe:**

Nodes in a cycle only have outgoing edges to other cycle nodes. Those nodes are waiting on each other — none ever gets confirmed safe first. Their `out_degree` never reaches 0, so they stay unresolved forever.

### Example

```plaintext
graph = [[1,2],[2,3],[5],[0],[5],[],[]]
```

**Step 1 — Draw the original graph:**

```plaintext
  ┌─────────────┐
  │             ↓
  0 ──→ 1 ────→ 3
  │     │
  ↓     ↓
  2 ←───┘
  │
  ↓
  5 (terminal)          6 (terminal)
  ↑
  4

Compute initial out_degrees and build reverse graph:
out_degree:  0→2   1→2   2→1   3→1   4→1   5→0   6→0

reverse_graph (flip every edge):
  original 0→1  →  reverse 1→[0]
  original 0→2  →  reverse 2→[0]
  original 1→2  →  reverse 2→[0,1]
  original 1→3  →  reverse 3→[1]
  original 2→5  →  reverse 5→[2]
  original 3→0  →  reverse 0→[3]
  original 4→5  →  reverse 5→[2,4]

reverse_graph: {0:[3], 1:[0], 2:[0,1], 3:[1], 5:[2,4]}
```

**Step 2 — BFS starting from safe nodes:**

```plaintext
Queue: [5, 6]       safe: {5, 6}
out_degree: [2, 2, 1, 1, 1, 0, 0]

Terminals (out_degree=0): 5, 6 → seed queue

Process 5: predecessors in reverse graph = {2, 4}
  out_degree[2]: 1 → 0 → safe, enqueue 2
  out_degree[4]: 1 → 0 → safe, enqueue 4
Process 6: no predecessors.
Process 2: predecessors = {0, 1}
  out_degree[0]: 2 → 1 (still has edge to 1)
  out_degree[1]: 2 → 1 (still has edge to 3)
Process 4: predecessors = {} (nothing points to 4)

Queue empty. Safe = {5, 6, 2, 4}
Nodes 0, 1, 3 stuck at out_degree > 0 — they're in a cycle.
```

Why did 0, 1, 3 get stuck? Because:

- Node 0 is waiting on node 1 to become safe.
- Node 1 is waiting on node 3 to become safe.
- Node 3 is waiting on node 0 to become safe.

They form a cycle — none can ever confirm all its destinations safe first.

### Complexity analysis

- Time: $O(V + E)$ — each node and edge processed once.
- Space: $O(V + E)$ — reverse graph.

```python
from collections import defaultdict, deque
from typing import List


class Solution:
    def eventualSafeNodes(self, graph: List[List[int]]) -> List[int]:
        n = len(graph)

        reverse_graph = defaultdict(list)
        out_degree = [0] * n

        for node, neighbors in enumerate(graph):
            out_degree[node] = len(neighbors)
            for neighbor in neighbors:
                reverse_graph[neighbor].append(node)

        queue = deque(node for node in range(n) if out_degree[node] == 0)
        safe = set(queue)

        while queue:
            node = queue.popleft()
            for predecessor in reverse_graph[node]:
                out_degree[predecessor] -= 1
                if out_degree[predecessor] == 0:
                    safe.add(predecessor)
                    queue.append(predecessor)

        return sorted(safe)
```

## Solution 2: DFS with 3-color marking

### Intuition

A node is safe if DFS from it never revisits a node that is **currently on the active path**. Use three colors to track state:

- **White (0)**: unvisited.
- **Gray (1)**: currently on the DFS path (in the call stack).
- **Black (2)**: fully explored — all paths from this node lead safely to a terminal.

If DFS reaches a **gray** node, we've found a back edge → cycle → unsafe. If it reaches a **black** node, that path is already confirmed safe. A node turns black only after all its neighbors are resolved without a cycle.

```plaintext
graph = [[1,2],[2,3],[5],[0],[5],[],[]]

DFS(0): color[0]=gray
  DFS(1): color[1]=gray
    DFS(2): color[2]=gray
      DFS(5): color[5]=gray → no neighbors → color[5]=black ✓
    color[2]=black ✓
    DFS(3): color[3]=gray
      neighbor 0: color[0]=gray → cycle! return unsafe
    (3 stays gray = unsafe)
  (1 stays gray = unsafe, because 3 was unsafe)
(0 stays gray = unsafe)

DFS(4): color[4]=gray
  neighbor 5: color[5]=black → safe, continue
  → color[4]=black ✓

DFS(6): color[6]=gray → no neighbors → color[6]=black ✓

Safe (color=black): {2, 4, 5, 6}
```

### Complexity analysis

- Time: $O(V + E)$ — each node colored at most once; each edge traversed once.
- Space: $O(V)$ — color array and $O(V)$ recursion depth worst case.

### Recursive

```python
from typing import List


class Solution:
    def eventual_safe_nodes(self, graph: List[List[int]]) -> List[int]:
        n = len(graph)
        color = [0] * n  # 0=white, 1=gray, 2=black

        def is_safe(node) -> bool:
            if color[node] == 2:
                return True   # already confirmed safe

            if color[node] == 1:
                return False  # back edge = cycle

            color[node] = 1  # mark gray: on current path
            for neighbor in graph[node]:
                if not is_safe(neighbor):
                    return False  # unsafe path found; node stays gray

            color[node] = 2  # mark black: all paths are safe
            return True

        return [node for node in range(n) if is_safe(node)]
```

### Iterative

Recursive `is_safe` pauses in the middle of a node's neighbor list, visits a child, then resumes the loop. An explicit stack of `(node, neighbor_iterator)` stores the same thing: who we are visiting, and which outgoing edges are still unused.

`iter(graph[node])` is a cursor over that node's adjacency list. `next(neighbors)` returns the next unused neighbor, or raises `StopIteration` when the list is exhausted — the same moment the recursive `for` loop would end. Peek at `stack[-1]` instead of popping: the parent must stay on the stack while its child is processed, so its iterator still points at the remaining neighbors when control returns.

Each `next` result is handled like the recursive color check:

- Gray: back edge, cycle — return `False`. The node stays gray (unsafe).
- White: mark gray and push `(neighbor, iter(graph[neighbor]))`. The next loop iteration processes the child.
- Black: already safe — do nothing; the next loop asks `next` for the following neighbor.
- `StopIteration`: every outgoing edge was processed with no cycle. Pop the frame and mark the node black.

A plain `for neighbor in graph[node]` cannot pause. If you pop the node, visit one child, then want the next child, the index is gone. The iterator *is* that saved index.

```plaintext
graph = [[1, 2], [2], [], []]     # 0 → 1, 0 → 2;  1 → 2;  2 and 3 terminal

is_safe(0):
  stack: (0, iter([1, 2]))                    color[0]=gray
  next → 1 (white)  push 1
  stack: (0, leftover:[2])
         (1, iter([2]))                       color[1]=gray
  next → 2 (white)  push 2
  stack: (0, leftover:[2])
         (1, leftover:[])
         (2, iter([]))                        color[2]=gray
  next on 2 → StopIteration
         pop 2, color[2]=black                # no neighbors
  stack: (0, leftover:[2])
         (1, leftover:[])
  next on 1 → StopIteration
         pop 1, color[1]=black                # only child 2 was black
  stack: (0, leftover:[2])
  next → 2 (already black)  skip
  next on 0 → StopIteration
         pop 0, color[0]=black
  stack empty → True
```

If `1` pointed back at `0` while `0` was still gray, `next` would see `color[0] == 1` and return `False` immediately — the recursive back-edge check.

```python
from typing import List


class Solution:
    def eventual_safe_nodes(self, graph: List[List[int]]) -> List[int]:
        n = len(graph)
        color = [0] * n  # 0=white, 1=gray, 2=black

        def is_safe(start) -> bool:
            if color[start] != 0:
                return color[start] == 2

            stack = [(start, iter(graph[start]))]
            color[start] = 1  # gray

            while stack:
                node, neighbors = stack[-1]
                try:
                    neighbor = next(neighbors)
                    if color[neighbor] == 1:
                        return False  # gray = back edge = cycle

                    if color[neighbor] == 0:
                        color[neighbor] = 1  # gray
                        stack.append((neighbor, iter(graph[neighbor])))
                    # color == 2: already safe, continue to next neighbor
                except StopIteration:
                    stack.pop()
                    color[node] = 2  # all neighbors safe → node is safe

            return True

        for node in range(n):
            is_safe(node)

        return [node for node in range(n) if color[node] == 2]
```
