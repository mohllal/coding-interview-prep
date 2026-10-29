---
title: Introduction to Heap
tags:
  - Heap
  - Priority Queue
  - Data Structure
---

# Introduction to Heap

## What is a heap?

A heap is a **complete binary tree** (every level is fully filled except possibly the last, which fills left-to-right) that satisfies the **heap property**:

- **Max-heap**: every node is ≥ all of its descendants. The root holds the maximum.
- **Min-heap**: every node is ≤ all of its descendants. The root holds the minimum.

> The heap property constrains each node relative to its **own** subtree, not relative to other subtrees. A node's left child may be larger or smaller than its right child — that is fine.

The heap is also called a **priority queue**: you can always retrieve the highest-priority element (the root) in $O(1)$, and adding or removing elements costs $O(\log n)$.

## Array representation

A heap is stored as a flat array, not with pointers. For a node at index `i`:

```plaintext
parent      →  (i - 1) // 2
left child  →  2 * i + 1
right child →  2 * i + 2
```

This max-heap tree:

```plaintext
              10            index 0
            /    \
           7      9         index 1, 2
          / \    /
         3   5  8           index 3, 4, 5
```

is stored as:

```plaintext
index:  0   1   2   3   4   5
array: [10,  7,  9,  3,  5,  8]

node 1 (value 7):  parent = (1-1)//2 = 0  → 10 ✓
                   left   = 2*1+1    = 3  →  3
                   right  = 2*1+2    = 4  →  5
```

The completeness guarantee means there are no gaps in the array — the index formulas always land on valid positions.

## Core operations

Two internal procedures restore the heap property after every change:

### Bubble up — used after push

Insert the new element at the end of the array, then walk it upward: swap with its parent while the parent violates the heap property, stop when it doesn't.

```plaintext
push(11) into max-heap [10, 7, 9, 3, 5, 8]

append 11 at index 6:
              10
            /    \
           7      9
          / \    / \
         3   5  8  11   ← 11 > parent 9, violates max-heap

swap 11 ↔ 9:
              10
            /    \
           7      11   ← 11 > parent 10, violates max-heap
          / \    / \
         3   5  8   9

swap 11 ↔ 10:
              11         ← root, done
            /    \
           7      10
          / \    / \
         3   5  8   9  ✓
```

### Bubble down — used after pop

The root is what we return. Move the last element to the root to fill the gap, then walk it downward: swap with the larger child (max-heap) or smaller child (min-heap) until both children satisfy the property or it reaches a leaf.

```plaintext
pop() from max-heap [11, 7, 10, 3, 5, 8, 9]  → returns 11

move last element (9) to root, shrink array:
               9
            /    \
           7      10
          / \    /
         3   5  8

9 vs children 7 and 10 — larger child is 10, swap:
              10
            /    \
           7       9   ← 9 vs child 8 — 9 > 8, done
          / \    /
         3   5  8     ✓
```

### Heapify — building a heap from an array in O(n)

Inserting $n$ elements one by one costs $O(n \log n)$. Heapify is faster: start from the last internal node (index `n//2 - 1`) and bubble down every node toward the root. This runs in $O(n)$.

```plaintext
arr = [3, 1, 4, 1, 5, 9, 2]  →  build min-heap

last internal node at index 2 (value 4):
  bubble down 4 → swap with child 2 → [3, 1, 2, 1, 5, 9, 4]

index 1 (value 1):
  children are 1 and 5; 1 is not larger than 1, no swap

index 0 (value 3):
  children are 1 and 2; smaller child is 1, swap → [1, 3, 2, 1, 5, 9, 4]
  3 vs children 1 and 5; smaller child is 1, swap → [1, 1, 2, 3, 5, 9, 4]

result: [1, 1, 2, 3, 5, 9, 4] ✓  (root = 1 = minimum)
```

#### Why $O(n)$ and not $O(n \log n)$?

**Step 1 — Why push × n is O(n log n)**

When you push each element one by one, every element starts at the very bottom of the tree and might have to bubble all the way up to the root.

The root is $\log n$ levels away. So in the worst case, every one of the $n$ elements travels $\log n$ steps → $n \times \log n$ total.

**Step 2 — Heapify goes the other direction**

Heapify bubbles **down** instead of up. It starts at the last internal node and works toward the root. The key question is: how far does each node actually travel?

That depends on where the node sits. A node can only bubble down as far as the leaves below it — it can't go lower than that.

**Step 3 — Count the work on a small example**

Take a 7-node tree (3 levels). Call bubble-down on every internal node:

```plaintext
          [root]              ← height 2, can travel at most 2 levels down
         /      \
      [   ]    [   ]         ← height 1, can travel at most 1 level down
      /   \    /   \
    [L]  [L]  [L]  [L]       ← height 0 (leaves), can't travel at all
```

| Group       | Count | Max travel | Total work |
|-------------|-------|------------|------------|
| Leaves      | 4     | 0          | 0          |
| Level 1     | 2     | 1          | 2          |
| Root        | 1     | 2          | 2          |
| **Total**   |       |            | **4**      |

Compare that to pushing 7 elements: each can travel up to 2 levels → up to 14 total steps. Heapify did at most 4.

**Step 4 — Count swaps per level, not per node**

Each swap moves a node exactly one level down. So the total number of swaps = the total number of "level descents" across all nodes combined.

Instead of asking "how far does each node travel?", ask the equivalent question from the other direction: **for each level, how many nodes ever descend through it?**

A node can only descend through level $k$ if it **started at level $k+1$ or above**. Nodes that start lower than $k+1$ never reach level $k$ going downward, so they don't count.

```plaintext
                 [root]
                /      \
            [   ]      [   ]         ← level h-1: n/2 total nodes from here down
           /    \      /    \
         [  ]  [  ]  [  ]  [  ]      ← level h-2: n/4 nodes from here down
        ...
        [L][L][L][L][L][L][L][L]     ← leaves (level 0): no descent possible
```

For each level, the number of nodes that can possibly descend through it:

| Level (from bottom) | Who can descend through it?             | How many?   |
|---------------------|-----------------------------------------|-------------|
| 0 → leaves          | Any internal node (started at level 1+) | $\leq n/2$  |
| 1 → level 0         | Nodes that started at level 2 or above  | $\leq n/4$  |
| 2 → level 1         | Nodes that started at level 3 or above  | $\leq n/8$  |
| 3 → level 2         | Nodes that started at level 4 or above  | $\leq n/16$ |

Each row is half the row above it, because each time we go one level higher in the tree, the number of nodes that could have started there halves.

Add them all up:

$$\text{Total swaps} \leq \frac{n}{2} + \frac{n}{4} + \frac{n}{8} + \frac{n}{16} + \cdots$$

That is a geometric series where each term is half the previous. No matter how many levels the tree has, the whole series sums to less than $n$:

$$\frac{n}{2} + \frac{n}{4} + \frac{n}{8} + \cdots = n\left(\frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \cdots\right) < n \times 1 = n$$

Total swaps $< n$ → **O(n)**.

## Complexity

| Operation  | Time        | Why                                           |
|------------|-------------|-----------------------------------------------|
| `push`     | $O(\log n)$ | Bubble up travels at most the tree height     |
| `pop`      | $O(\log n)$ | Bubble down travels at most the tree height   |
| `peek`     | $O(1)$      | Root is always at index 0                     |
| `heapify`  | $O(n)$      | Bottom-up build, shorter paths for leaf nodes |

## Max-heap implementation

```python
class MaxHeap:
    def __init__(self, arr=None):
        self.heap = arr[:] if arr else []
        if self.heap:
            self._heapify()

    def push(self, value):
        self.heap.append(value)
        self._bubble_up(len(self.heap) - 1)

    def pop(self):
        if not self.heap:
            return None
        self._swap(0, len(self.heap) - 1)
        value = self.heap.pop()
        self._bubble_down(0)
        return value

    def peek(self):
        return self.heap[0] if self.heap else None

    def _heapify(self):
        for i in range(len(self.heap) // 2 - 1, -1, -1):
            self._bubble_down(i)

    def _bubble_up(self, i):
        while i > 0:
            parent = (i - 1) // 2
            if self.heap[i] > self.heap[parent]:
                self._swap(i, parent)
                i = parent
            else:
                break

    def _bubble_down(self, i):
        n = len(self.heap)
        while True:
            largest = i
            left, right = 2 * i + 1, 2 * i + 2
            if left < n and self.heap[left] > self.heap[largest]:
                largest = left
            if right < n and self.heap[right] > self.heap[largest]:
                largest = right
            if largest == i:
                break
            self._swap(i, largest)
            i = largest

    def _swap(self, i, j):
        self.heap[i], self.heap[j] = self.heap[j], self.heap[i]
```

## Min-heap implementation

Identical to max-heap; only the comparisons flip — bubble up swaps when the child is **smaller** than its parent, and bubble down swaps with the **smaller** child.

```python
class MinHeap:
    def __init__(self, arr=None):
        self.heap = arr[:] if arr else []
        if self.heap:
            self._heapify()

    def push(self, value):
        self.heap.append(value)
        self._bubble_up(len(self.heap) - 1)

    def pop(self):
        if not self.heap:
            return None
        self._swap(0, len(self.heap) - 1)
        value = self.heap.pop()
        self._bubble_down(0)
        return value

    def peek(self):
        return self.heap[0] if self.heap else None

    def _heapify(self):
        for i in range(len(self.heap) // 2 - 1, -1, -1):
            self._bubble_down(i)

    def _bubble_up(self, i):
        while i > 0:
            parent = (i - 1) // 2
            if self.heap[i] < self.heap[parent]:
                self._swap(i, parent)
                i = parent
            else:
                break

    def _bubble_down(self, i):
        n = len(self.heap)
        while True:
            smallest = i
            left, right = 2 * i + 1, 2 * i + 2
            if left < n and self.heap[left] < self.heap[smallest]:
                smallest = left
            if right < n and self.heap[right] < self.heap[smallest]:
                smallest = right
            if smallest == i:
                break
            self._swap(i, smallest)
            i = smallest

    def _swap(self, i, j):
        self.heap[i], self.heap[j] = self.heap[j], self.heap[i]
```

## Python's `heapq`

Python only ships a **min-heap**. To simulate a max-heap, negate values on the way in and out:

```python
import heapq

# Min-heap
min_heap = []
heapq.heappush(min_heap, 5)
heapq.heappush(min_heap, 2)
heapq.heappush(min_heap, 8)
heapq.heappop(min_heap)   # → 2 (smallest)

# Max-heap via negation
max_heap = []
heapq.heappush(max_heap, -5)
heapq.heappush(max_heap, -2)
heapq.heappush(max_heap, -8)
-heapq.heappop(max_heap)  # → 8 (largest)

# Build from an existing list in O(n)
arr = [3, 1, 4, 1, 5]
heapq.heapify(arr)         # transforms arr in place into a min-heap
```

### Tuples for priority queues

Push tuples — Python compares them lexicographically, so the first element is the primary key:

```python
import heapq

# (priority, item) — lower priority number = higher priority
tasks = []
heapq.heappush(tasks, (2, "write tests"))
heapq.heappush(tasks, (1, "fix bug"))
heapq.heappush(tasks, (3, "refactor"))

heapq.heappop(tasks)  # → (1, "fix bug")

# When priorities tie, the second element is compared:
heapq.heappush(tasks, (1, "deploy"))  # ties with (1, "fix bug") → "deploy" < "fix bug" alphabetically
```

If the item is not comparable (or you want to avoid comparing it), use a counter as a tie-breaker:

```python
import heapq, itertools

counter = itertools.count()
heap = []
heapq.heappush(heap, (priority, next(counter), item))
```

For a **max-heap of tuples**, negate the priority:

```python
heapq.heappush(max_heap, (-priority, item))
```
