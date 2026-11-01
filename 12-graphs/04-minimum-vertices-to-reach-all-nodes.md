---
title: Minimum Number of Vertices to Reach All Nodes
difficulty: Medium
leetcode_title: Minimum Number of Vertices to Reach All Nodes
leetcode: https://leetcode.com/problems/minimum-number-of-vertices-to-reach-all-nodes/
tags:
  - Graph
  - In-degree
---

# Minimum Number of Vertices to Reach All Nodes

## Problem description

Given a **directed acyclic graph** (DAG) with `n` vertices labeled from `0` to `n - 1`, and a list of directed `edges` where `edges[i] = [from_i, to_i]` represents a directed edge from vertex `from_i` to vertex `to_i`.

Find the **smallest set of vertices** from which all nodes in the graph are reachable. The answer is guaranteed to be unique.

## Examples

**Example 1:**

```plaintext
Input: n = 6, edges = [[0,1],[0,2],[2,5],[3,4],[4,2]]
Output: [0,3]
Explanation:
  From 0: reach 0, 1, 2, 5
  From 3: reach 3, 4, 2, 5
  Together they cover all 6 nodes.
```

**Example 2:**

```plaintext
Input: n = 5, edges = [[0,1],[2,1],[3,1],[1,4],[2,4]]
Output: [0,2,3]
Explanation: Nodes 0, 2, 3 all have no incoming edges — no one can "feed into" them.
```

## Constraints

- `2 <= n <= 10^5`
- `1 <= edges.length <= min(10^5, n * (n - 1) / 2)`
- `edges[i].length == 2`
- `0 <= from_i, to_i < n`
- All pairs `(from_i, to_i)` are distinct.

## Hints

<details>
<summary>Hint 1</summary>

A node with at least one incoming edge can be reached from another node — it doesn't need to be in the starting set. Which nodes *cannot* be reached from any other node?

</details>

<details>
<summary>Hint 2</summary>

A node with **in-degree 0** has no incoming edges. The only way to reach it is to start there. Every other node can potentially be reached by starting somewhere else.

</details>

## Solution

### Intuition

This is a pure insight problem. Ask: which nodes **must** be in the starting set?

- A node with **in-degree > 0** has at least one incoming edge. That means there exists some other node that can reach it — we might not need to start there.
- A node with **in-degree 0** has no incoming edges whatsoever. It is unreachable from any other node. If we want to visit it, we *must* include it in our starting set.

Since the graph is a DAG, this is both necessary and sufficient: starting from all in-degree-0 nodes is the minimum set that can reach everything.

```plaintext
n=6, edges: 0→1, 0→2, 2→5, 3→4, 4→2

In-degrees: 0→0, 1→1, 2→2, 3→0, 4→1, 5→1

In-degree 0: nodes 0 and 3 → they must be starting points
Reachable from 0: 0, 1, 2, 5
Reachable from 3: 3, 4, 2, 5
Together: all 6 nodes ✓
```

### Algorithm

1. Count `in_degree[v]` for every vertex `v` — increment for each edge `u→v`.
2. Collect every node where `in_degree[node] == 0`.

### Complexity analysis

- Time complexity: $O(V + E)$ — one pass over the edge list.
- Space complexity: $O(V)$ — in-degree array.

```python
from typing import List


class Solution:
    def find_smallest_set_of_vertices(self, n: int, edges: List[List[int]]) -> List[int]:
        in_degree = [0] * n
        for _, to in edges:
            in_degree[to] += 1
        return [node for node in range(n) if in_degree[node] == 0]
```

---

## Variation: what if the graph has cycles?

The in-degree-0 trick works only on DAGs. If cycles are allowed, it breaks.

### Why it breaks

Consider a cycle: A→B→C→A.

Every node in the cycle has in-degree ≥ 1 (B has an incoming edge from A, C from B, A from C). The in-degree-0 rule would say: "no node here needs to be in the starting set." But that's wrong — you clearly must start somewhere in the cycle to reach any of A, B, or C.

At the same time, you don't need to start at *all three*. Once you're at any one of them, you can follow edges around the cycle and reach the others. So one node from the cycle is enough.

### Key insight

Inside a **strongly connected component (SCC)**, every node can reach every other node. So the entire SCC behaves like a single "super-node" — you only need one entry point into it.

If we collapse each SCC into a super-node, the resulting graph (called the **condensation**) is always a DAG. We're back to the original problem: find all super-nodes with no incoming edges, then pick one real node from each.

```plaintext
Original graph (with cycle):
  0 → 1 → 2 → 0   (cycle: SCC_A = {0,1,2})
  0 → 3            (3 has no outgoing edge back: SCC_B = {3})
  4 → 3            (SCC_C = {4})

Condensation:
  SCC_A → SCC_B ← SCC_C

In the condensation:
  SCC_A: in-degree 0 → must start here → pick node 0
  SCC_B: in-degree 2 → reachable from SCC_A and SCC_C
  SCC_C: in-degree 0 → must start here → pick node 4

Minimum starting set: {0, 4}
```

### Algorithm

1. Find all SCCs using **Kosaraju's algorithm** (two DFS passes).
2. Assign every node an SCC id.
3. Compute in-degree for each SCC in the condensation — increment when an edge crosses from one SCC to a different one.
4. For each SCC with in-degree 0, pick any one of its nodes as a starting point.

### Kosaraju's algorithm (two-pass DFS)

**Pass 1** — DFS on the original graph, recording each node's *finish time* (append to a list when backtracking).

**Pass 2** — DFS on the *transposed* graph (all edges reversed), processing nodes in reverse finish order. Each DFS tree in pass 2 is exactly one SCC.

Why does this work? Reversing the graph flips which SCCs are "reachable" from which. The node that finished last in pass 1 is the root of the SCC with no incoming edges in the condensation. Starting pass 2 there visits exactly that SCC — and because the graph is transposed, the DFS can't escape into another SCC.

### Complexity analysis

- Time: $O(V + E)$ — two DFS passes, one over the original graph and one over the transposed graph.
- Space: $O(V + E)$ — transposed graph storage, finish-order list, SCC labels.

```python
from collections import defaultdict
from typing import List


def min_vertices_with_cycles(n: int, edges: List[List[int]]) -> List[int]:
    # Build original and transposed graph
    graph = defaultdict(list)
    transposed = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        transposed[v].append(u)

    # Pass 1: DFS on original graph, record finish order
    visited = [False] * n
    finish_order = []

    def dfs1(node):
        visited[node] = True
        for neighbor in graph[node]:
            if not visited[neighbor]:
                dfs1(neighbor)
        finish_order.append(node)

    for node in range(n):
        if not visited[node]:
            dfs1(node)

    # Pass 2: DFS on transposed graph in reverse finish order
    scc_id = [-1] * n
    current_scc = 0

    def dfs2(node, scc):
        scc_id[node] = scc
        for neighbor in transposed[node]:
            if scc_id[neighbor] == -1:
                dfs2(neighbor, scc)

    for node in reversed(finish_order):
        if scc_id[node] == -1:
            dfs2(node, current_scc)
            current_scc += 1

    # Count in-degree of each SCC in the condensation
    scc_in_degree = [0] * current_scc
    for u, v in edges:
        if scc_id[u] != scc_id[v]:        # edge crosses SCC boundary
            scc_in_degree[scc_id[v]] += 1

    # For each SCC with in-degree 0, pick one representative node
    scc_representative = {}
    for node in range(n):
        scc = scc_id[node]
        if scc not in scc_representative:
            scc_representative[scc] = node  # first node seen = representative

    return [
        scc_representative[scc]
        for scc in range(current_scc)
        if scc_in_degree[scc] == 0
    ]
```

### Tracing through the example

```plaintext
n=5, edges: 0→1, 1→2, 2→0, 0→3, 4→3

graph:     0→[1,3], 1→[2], 2→[0], 3→[], 4→[3]
transposed: 1→[0], 2→[1], 0→[2,4], 3→[0,4], 4→[]

Pass 1 finish order (one possible ordering):
  dfs1(0) → dfs1(1) → dfs1(2) → back to 2 → finish 2
           → back to 1 → finish 1
  → dfs1(3) → finish 3
  → back to 0 → finish 0
  dfs1(4) → 3 already visited → finish 4
  finish_order = [2, 1, 3, 0, 4]

Pass 2 (reverse finish order: 4, 0, 3, 1, 2) on transposed:
  dfs2(4): transposed[4]=[] → SCC 0 = {4}
  dfs2(0): transposed[0]=[2,4] → 4 done, dfs2(2) → transposed[2]=[1] → dfs2(1)
           SCC 1 = {0, 2, 1}
  dfs2(3): transposed[3]=[0,4] → all done → SCC 2 = {3}

scc_id: 0→1, 1→1, 2→1, 3→2, 4→0

Condensation in-degrees:
  edge 0→3: scc_id[0]=1, scc_id[3]=2 → scc_in_degree[2]++
  edge 4→3: scc_id[4]=0, scc_id[3]=2 → scc_in_degree[2]++
  (edges 0→1, 1→2, 2→0 are within SCC 1 — ignored)
  scc_in_degree = [0, 0, 2]

SCCs with in-degree 0: SCC 0 (pick node 4), SCC 1 (pick node 0)
Result: [4, 0]
```

Nodes 4 and 0 cover everything:

- From 0: reach 0→1→2→0 (cycle), 0→3.
- From 4: reach 4→3.
