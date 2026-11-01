---
title: Course Schedule
difficulty: Medium
leetcode_title: Course Schedule
leetcode: https://leetcode.com/problems/course-schedule/
tags:
  - Graph
  - DFS
  - BFS
  - Cycle Detection
  - Topological Sort
---

# Course Schedule

## Problem description

There are a total of `n` courses you have to take, labeled from `0` to `n - 1`. You are given an array `prerequisites` where `prerequisites[i] = [ai, bi]` indicates that you must take course `bi` first if you want to take course `ai`.

Return `true` if you can finish all courses, otherwise return `false`.

## Examples

**Example 1:**

```plaintext
Input: n = 2, prerequisites = [[1,0]]
Output: true
Explanation: Take course 0, then course 1.
```

**Example 2:**

```plaintext
Input: n = 2, prerequisites = [[1,0],[0,1]]
Output: false
Explanation: To take course 1 you need course 0, and to take course 0 you need course 1 — a cycle.
```

## Constraints

- `1 <= n <= 2000`
- `0 <= prerequisites.length <= 5000`
- `prerequisites[i].length == 2`
- `0 <= ai, bi < n`
- All pairs `prerequisites[i]` are unique.

## Hints

<details>
<summary>Hint 1</summary>

Model the problem as a directed graph: draw an edge from `bi` to `ai` (bi must come before ai). You can finish all courses if and only if this graph has **no cycle**.

</details>

<details>
<summary>Hint 2</summary>

For the DFS approach: use 3-color marking — unvisited, in progress (gray), done (black). A gray node you reach again means you found a back edge, which is a cycle.

</details>

<details>
<summary>Hint 3</summary>

For the BFS approach: use topological sort (Kahn's algorithm). Start from courses with no prerequisites (in-degree 0) and keep removing them. If you process all courses, the graph had no cycle.

</details>

## Solution 1: DFS with 3-color cycle detection

### Intuition

Build a directed graph where `bi → ai` means "bi must come before ai". The question becomes: **does this graph contain a cycle?**

Use 3-color DFS:

- **White (0)**: not yet visited.
- **Gray (1)**: currently being explored (on the active DFS path).
- **Black (2)**: fully explored, no cycle found from here.

If DFS reaches a **gray** node, we've followed a chain back to a course we haven't finished exploring — that's a cycle, so we can't finish all courses.

```plaintext
n=4, prerequisites: [[1,0],[2,1],[3,2],[1,3]]
Graph: 0→1, 1→2, 2→3, 3→1

DFS(0): gray
  DFS(1): gray
    DFS(2): gray
      DFS(3): gray
        neighbor 1: color[1]=gray → cycle! return False
```

### Complexity analysis

- Time: $O(V + E)$ — each node and edge visited once.
- Space: $O(V + E)$ — graph and color array.

```python
from collections import defaultdict
from typing import List


class Solution:
    def can_finish(self, n: int, prerequisites: List[List[int]]) -> bool:
        graph = defaultdict(list)
        for course, prereq in prerequisites:
            graph[prereq].append(course)

        color = [0] * n  # 0=white, 1=gray, 2=black

        def dfs(node) -> bool:
            if color[node] == 1:
                return False  # reached a gray node = cycle

            if color[node] == 2:
                return True   # already fully explored = safe

            color[node] = 1  # mark gray: currently on path
            for neighbor in graph[node]:
                if not dfs(neighbor):
                    return False

            color[node] = 2  # mark black: fully explored, no cycle
            return True

        return all(dfs(node) for node in range(n))
```

## Solution 2: BFS — topological sort (Kahn's algorithm)

### Intuition

Topological sort orders nodes so every directed edge points forward (from earlier to later in the order). A cycle makes this impossible — there is no valid starting point in a cyclic dependency.

Kahn's algorithm simulates taking courses in order:

1. Start with every course that has no prerequisites (in-degree 0).
2. "Take" each such course — decrement the in-degree of the courses that depended on it.
3. Whenever a course reaches in-degree 0, it's now unlocked; add it to the queue.
4. If we manage to take every course, there was no cycle. If some courses remain locked, they form a cycle.

```plaintext
n=4, prerequisites: [[1,0],[2,0],[3,1],[3,2]]
Graph: 0→1, 0→2, 1→3, 2→3

in-degree: 0→0, 1→1, 2→1, 3→2

Queue: [0]  (only course with no prereqs)
Take 0 → unlock 1 (in-degree 1→0) and 2 (1→0)
Queue: [1, 2]
Take 1 → unlock 3 (2→1)
Take 2 → unlock 3 (1→0)
Queue: [3]
Take 3
completed = 4 == n → True ✓
```

When every node in a cycle has at least one incoming edge, none of them can ever be the first to be "taken" — the queue never gets seeded and they remain locked forever.

```python
from collections import defaultdict, deque
from typing import List


class Solution:
    def canFinish(self, n: int, prerequisites: List[List[int]]) -> bool:
        graph = defaultdict(list)
        in_degree = [0] * n

        for course, prereq in prerequisites:
            graph[prereq].append(course)
            in_degree[course] += 1

        queue = deque(c for c in range(n) if in_degree[c] == 0)
        completed = 0

        while queue:
            course = queue.popleft()
            completed += 1
            for next_course in graph[course]:
                in_degree[next_course] -= 1
                if in_degree[next_course] == 0:
                    queue.append(next_course)

        return completed == n
```
