---
title: Bus Routes
difficulty: Hard
leetcode_title: Bus Routes
leetcode: https://leetcode.com/problems/bus-routes/
tags:
  - Graph
  - BFS
  - Layered BFS
---

# Bus Routes

## Problem description

You are given an array `routes` representing bus routes where `routes[i]` is a bus route that the `i`th bus repeats forever.

- For example, if `routes[0] = [1, 5, 7]`, this means that the `0`th bus travels in the sequence `1 → 5 → 7 → 1 → 5 → 7 → ...` forever.

You will start at the bus stop `source`. You want to reach bus stop `target`. You can travel between bus stops by buses only.

Return the **least number of buses** you must take to travel from `source` to `target`. Return `-1` if it is not possible.

## Examples

**Example 1:**

```plaintext
Input: routes = [[1,2,7],[3,6,7]], source = 1, target = 6
Output: 2
Explanation:
  Take bus 0 from stop 1 to stop 7.
  Take bus 1 from stop 7 to stop 6.
  2 buses total.
```

**Example 2:**

```plaintext
Input: routes = [[7,12],[4,5,15],[6],[15,19],[9,12,13]], source = 15, target = 12
Output: -1
```

## Constraints

- `1 <= routes.length <= 500`
- `1 <= routes[i].length <= 10^5`
- All the values of `routes[i]` are unique.
- `sum(routes[i].length) <= 10^5`
- `0 <= routes[i][j] < 10^6`
- `0 <= source, target < 10^6`

## Hints

<details>
<summary>Hint 1</summary>

If you model stops as nodes and edges as "same route", the graph is enormous. Think about what the real unit of cost is. Each *bus ride* costs 1. Can you model BFS over bus routes rather than individual stops?

</details>

<details>
<summary>Hint 2</summary>

Build a map from each stop to the list of routes that serve it. BFS level by level: one level = one bus taken. From a set of reachable stops, find all routes that pass through them; from those routes, reach all their stops.

</details>
