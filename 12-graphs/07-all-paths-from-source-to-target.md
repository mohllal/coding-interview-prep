---
title: All Paths From Source to Target
difficulty: Medium
leetcode_title: All Paths From Source to Target
leetcode: https://leetcode.com/problems/all-paths-from-source-to-target/
tags:
  - Graph
  - DFS
  - Backtracking
  - DAG
---

# All Paths From Source to Target

## Problem description

Given a directed acyclic graph (DAG) of `n` nodes numbered from `0` to `n - 1`, where `graph[i]` is a list of nodes that node `i` points to, find all paths from node `0` to node `n - 1` and return them in any order.

## Examples

**Example 1:**

```plaintext
Input: graph = [[1,2],[3],[3],[]]
Output: [[0,1,3],[0,2,3]]

0 → 1 → 3
0 → 2 → 3
```

**Example 2:**

```plaintext
Input: graph = [[4,3,1],[3,2,4],[3],[4],[]]
Output: [[0,4],[0,3,4],[0,1,3,4],[0,1,2,3,4],[0,1,4]]
```

## Constraints

- `n == graph.length`
- `2 <= n <= 15`
- `0 <= graph[i][j] < n`
- `graph[i][j] != i` (no self-loops)
- All elements in `graph[i]` are unique.
- The input graph is guaranteed to be a DAG.

## Hints

<details>
<summary>Hint 1</summary>

Because it's a DAG, there are no cycles — you don't need a `visited` set to prevent infinite loops. You just need to track the current path.

</details>

<details>
<summary>Hint 2</summary>

Pass the current path as an argument to each DFS call. Using `path + [neighbor]` creates a new list for each branch, so different branches never interfere with each other and there's nothing to undo.

</details>

## Solution: DFS — pass path as argument

### Intuition

This is the "find all paths" template from the DFS path construction section of the intro, applied directly.

Because this is a DAG (no cycles), we don't need a `visited` set. There's no risk of going around in circles. We just explore every neighbor from the current node.

The clean approach is to pass the current path as an argument. `path + [neighbor]` creates a **new list** for each branch, so different branches never share the same list and nothing needs to be "undone" — the backtracking is implicit.

```plaintext
graph = [[1,2],[3],[3],[]]
target = 3

dfs(0, [0])
  dfs(1, [0,1])         ← path + [1] is a new list
    dfs(3, [0,1,3])     ← reached target, record [0,1,3]
  dfs(2, [0,2])         ← path + [2] is a different new list
    dfs(3, [0,2,3])     ← reached target, record [0,2,3]

Result: [[0,1,3], [0,2,3]]
```

Note how `[0,1]` and `[0,2]` are entirely separate lists — neither branch sees the other's nodes.

### Complexity analysis

- Time: $O(2^n \cdot n)$ — in the worst case (complete DAG), there are exponentially many paths, each of length up to $n$.
- Space: $O(2^n \cdot n)$ — storing all paths.

```python
from typing import List


class Solution:
    def all_paths_source_target(self, graph: List[List[int]]) -> List[List[int]]:
        target = len(graph) - 1
        result = []

        def dfs(node, path):
            if node == target:
                result.append(path)
                return
            for neighbor in graph[node]:
                dfs(neighbor, path + [neighbor])

        dfs(0, [0])
        return result
```

---

## Variation: what if the graph has cycles?

### What breaks

The DAG solution works because there are no cycles — DFS always terminates. In a cyclic graph, DFS would loop forever following cycles and never return.

```plaintext
graph with cycle: 0 → 1 → 2 → 1 (cycle between 1 and 2)

dfs(0, [0])
  dfs(1, [0,1])
    dfs(2, [0,1,2])
      dfs(1, [0,1,2,1])     ← back into 1
        dfs(2, [0,1,2,1,2]) ← back into 2
          ... infinite loop
```

### The fix: track what's on the current path

We need to avoid revisiting a node that's **already on the active path**. A node can appear on multiple different paths — that's fine — but it cannot appear twice on the same path.

Use a `visited` set that tracks exactly the nodes on the current path. Add a node when entering it, remove it when backtracking (so the next branch starts clean).

```plaintext
graph: 0→1, 0→2, 1→2, 2→3, 2→1 (1↔2 cycle), target=3

dfs(0, [0], visited={0})
  dfs(1, [0,1], visited={0,1})
    dfs(2, [0,1,2], visited={0,1,2})
      neighbor 3 → dfs(3) → target! record [0,1,2,3]
      neighbor 1 → 1 in visited → skip  ← cycle blocked
    ← backtrack: remove 2 from visited
  ← backtrack: remove 1 from visited
  dfs(2, [0,2], visited={0,2})
    dfs(3, [0,2,3]) → target! record [0,2,3]
    neighbor 1 → dfs(1, [0,2,1], visited={0,2,1})
      dfs(2) → 2 in visited → skip  ← cycle blocked
    ← backtrack: remove 1 from visited
  ← backtrack: remove 2 from visited

Result: [[0,1,2,3], [0,2,3]]
```

The `visited.remove(neighbor)` after each recursive call is the backtrack step — it gives back the slot so the next branch can use that node freely.

```python
from typing import List


def all_paths_cyclic(graph: List[List[int]], target: int) -> List[List[int]]:
    result = []
    visited = {0}

    def dfs(node, path):
        if node == target:
            result.append(path[:])
            return

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                path.append(neighbor)

                dfs(neighbor, path)

                path.pop()           # backtrack path
                visited.remove(neighbor)  # backtrack visited

    dfs(0, [0])
    return result
```

Note: `path.append/pop` instead of `path + [neighbor]` — since we're now managing state explicitly with `visited`, we keep one shared `path` list and undo changes on backtrack. This avoids creating a new list on every call.

### DAG vs cyclic: key differences

**DAG:**

- No cycle risk — DFS always terminates.
- No `visited` set needed.
- `path + [neighbor]` (new list per call) — backtracking is implicit.

**Cyclic graph:**

- Must guard against infinite loops.
- `visited` set tracking the current path — add on enter, remove on backtrack.
- Shared `path` with `append/pop` — explicit backtracking on both structures.
