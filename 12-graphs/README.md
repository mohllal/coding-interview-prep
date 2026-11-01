# Pattern: Graphs

## Key idea

A graph is a collection of vertices connected by edges. Unlike trees, graphs have no inherent root or hierarchy and can contain cycles.

The pattern covers the two fundamental traversal algorithms — **BFS** and **DFS** — and how to apply them to problems involving reachability, connected components, shortest paths, and safe state detection.

## General approach

1. **Build the adjacency list** from the given edge list or matrix.
2. **Decide BFS or DFS**:
   - BFS: shortest path (fewest hops), level-by-level processing.
   - DFS: connectivity, cycle detection, exploring all paths.
3. **Track visited** to avoid revisiting nodes in cyclic graphs.
4. **Handle disconnected graphs**: iterate over all vertices, not just from one start node.

## Templates

`graph` is an adjacency list. `process(node)` is the problem-specific work — record a value, update a distance, check a target. Swap it; the walk stays the same.

Mark a node visited the moment it is discovered (enqueue / push / recurse), not when it is processed. That stops the same node entering the frontier twice.

### BFS

Level-order from `start`. Use when distance in hops, or "nearest", matters.

```plaintext
function bfs(graph, start):
    visited ← {start}
    queue ← [start]

    while queue is not empty:
        node ← dequeue
        process(node)
        for each neighbor of node:
            if neighbor not in visited:
                visited.add(neighbor)
                enqueue neighbor
```

### DFS (recursive)

Follow one path as far as it goes, then backtrack. Use for reachability, components, and cycle detection.

```plaintext
function dfs(graph, start):
    visited ← empty set

    function explore(node):
        visited.add(node)
        process(node)
        for each neighbor of node:
            if neighbor not in visited:
                explore(neighbor)

    explore(start)
```

### DFS (iterative)

Same component as recursive DFS, different visit order. The stack replaces the call stack.

```plaintext
function dfs(graph, start):
    visited ← {start}
    stack ← [start]

    while stack is not empty:
        node ← stack.pop()
        process(node)
        for each neighbor of node:
            if neighbor not in visited:
                visited.add(neighbor)
                stack.push(neighbor)
```

### Disconnected graphs

One start node only covers its component. Scan every vertex and launch a traversal from each unvisited one, sharing the same `visited` set:

```plaintext
visited ← empty set
for each node in graph:
    if node not in visited:
        traverse(graph, node)    # bfs or dfs, mutating visited
```

## Recognize it when

- Is the problem about connections or relationships between items? → Graph.
- Are you finding shortest path / fewest steps? → BFS.
- Are you exploring all possibilities or checking reachability? → DFS or BFS.
- Are there dependencies (A must come before B)? → Topological sort (DAG).
- Are you grouping connected items? → Connected components.

## Pitfalls

- Forgetting `visited` — you'll loop forever in a cyclic graph.
- Treating a directed graph as undirected (or vice versa) when building the adjacency list. In undirected graphs, add edges in both directions when building the adjacency list.
- Only starting traversal from one node when the graph can be disconnected.
- For BFS shortest-path: marking visited **when enqueuing**, not when dequeuing — otherwise you enqueue the same node multiple times.
