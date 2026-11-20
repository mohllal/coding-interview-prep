# Python Problem Solving Cheat Sheet

## Collections

### list

```python
nums = [3, 1, 4, 1, 5]

nums.sort()                         # in-place
nums.sort(reverse=True)
nums.sort(key=lambda x: -x)

sorted(nums)                        # returns new list
sorted(nums, key=lambda x: x[1])   # sort tuples by second element

nums.append(x)
nums.pop()          # remove last
nums.pop(i)         # remove at index i — O(n)
nums[-1]            # last element
nums[i:j]           # slice [i, j)
nums[::-1]          # reversed copy

# 2D grid
grid = [[0] * cols for _ in range(rows)]
```

### deque

```python
from collections import deque

q = deque()
q = deque([1, 2, 3])

q.append(x)         # push right
q.appendleft(x)     # push left
q.pop()             # pop right
q.popleft()         # pop left — O(1), unlike list.pop(0)
q[0]                # peek left
q[-1]               # peek right
```

### dict / defaultdict

```python
from collections import defaultdict

d = defaultdict(int)        # missing key → 0
d = defaultdict(list)       # missing key → []
d = defaultdict(set)        # missing key → set()

d[key] += 1
d.get(key, default)
d.items()
d.keys()
d.values()

# ordered by insertion (Python 3.7+)
# most recent access: use collections.OrderedDict + move_to_end for LRU
```

### Counter

```python
from collections import Counter

c = Counter("aabbbc")           # {'b': 3, 'a': 2, 'c': 1}
c = Counter([1, 2, 2, 3])

c[key]                          # 0 for missing keys (no KeyError)
c.most_common(k)                # k most frequent as [(val, count), ...]
c.most_common()[:-k-1:-1]       # k least frequent

# arithmetic
c1 + c2     # combine counts
c1 - c2     # subtract, drop zeros and negatives
c1 & c2     # min of counts
c1 | c2     # max of counts
```

### set

```python
s = set()
s.add(x)
s.remove(x)         # KeyError if missing
s.discard(x)        # silent if missing
x in s              # O(1)

s1 | s2             # union
s1 & s2             # intersection
s1 - s2             # difference
s1 ^ s2             # symmetric difference
```

### heapq (min-heap)

```python
import heapq

h = []
heapq.heappush(h, val)
smallest = heapq.heappop(h)
peek = h[0]

heapq.heapify(lst)              # in-place, O(n)

# Max-heap: negate values
heapq.heappush(h, -val)
largest = -heapq.heappop(h)

# Heap of tuples — sorted by first element
heapq.heappush(h, (priority, item))

# K largest / K smallest
heapq.nlargest(k, iterable)
heapq.nsmallest(k, iterable)
```

---

## Strings

```python
s.split()           # split on whitespace
s.split(",")        # split on delimiter
" ".join(lst)       # join list into string

s.strip()           # remove leading/trailing whitespace
s.lower()
s.upper()
s.isalnum()         # True if all alphanumeric
s.isdigit()
s.isalpha()

s[::-1]             # reverse
ord("a")            # 97
chr(97)             # "a"
ord(c) - ord("a")   # 0-based index of lowercase letter

import string
string.ascii_lowercase      # "abcdefghijklmnopqrstuvwxyz"
string.ascii_uppercase
string.digits               # "0123456789"
```

---

## Math

```python
import math

math.inf            # float("inf") works too
-math.inf

math.floor(x)       # round down
math.ceil(x)        # round up
math.sqrt(x)        # or x ** 0.5

x // y              # integer floor division
x % y               # modulo
abs(x)

math.gcd(a, b)
math.lcm(a, b)      # Python 3.9+

# Ceiling division without import
(a + b - 1) // b    # ceil(a / b)

# Modular arithmetic
(a + b) % MOD
(a * b) % MOD
pow(base, exp, mod) # fast modular exponentiation

# Integer limits
float("inf")        # use for min tracking
float("-inf")       # use for max tracking
```

---

## Binary search

```python
import bisect

# Sorted list operations — all O(log n)
bisect.bisect_left(lst, x)      # leftmost index where x can be inserted
bisect.bisect_right(lst, x)     # rightmost index (= bisect.bisect)
bisect.insort_left(lst, x)      # insert x keeping sorted order

# Manual binary search template
lo, hi = 0, n - 1
while lo <= hi:
    mid = lo + (hi - lo) // 2
    if condition(mid):
        hi = mid - 1    # or lo = mid + 1
    else:
        lo = mid + 1    # or hi = mid - 1

# Search on answer (binary search on range, not array)
lo, hi = min_possible, max_possible
while lo < hi:
    mid = (lo + hi) // 2
    if feasible(mid):
        hi = mid
    else:
        lo = mid + 1
```

---

## Sorting patterns

```python
# Sort by multiple keys
intervals.sort(key=lambda x: (x[0], x[1]))

# Custom comparator (use functools.cmp_to_key)
from functools import cmp_to_key

def compare(a, b):
    return -1 if a < b else (1 if a > b else 0)

lst.sort(key=cmp_to_key(compare))

# Decorate-sort-undecorate (Schwartzian transform)
indexed = sorted(enumerate(nums), key=lambda x: x[1])
```

---

## BFS template

```python
from collections import deque

def bfs(graph, start):
    visited = {start}
    queue = deque([start])

    while queue:
        node = queue.popleft()

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

# BFS shortest path
def shortest_path(graph, start, end):
    visited = {start}
    queue = deque([(start, 0)])   # (node, distance)

    while queue:
        node, dist = queue.popleft()
        if node == end:
            return dist
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, dist + 1))
    return -1
```

---

## DFS template

```python
# Recursive
def dfs(graph, node, visited):
    visited.add(node)
    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)

# Iterative
def dfs(graph, start):
    visited = {start}
    stack = [start]
    while stack:
        node = stack.pop()
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                stack.append(neighbor)

# Memoized recursion
from functools import lru_cache

@lru_cache(maxsize=None)
def dp(i, j):
    ...

# Or with cache (Python 3.9+)
from functools import cache

@cache
def dp(state):
    ...
```

---

## Prefix sum

```python
# 1D prefix sum
prefix = [0] * (n + 1)
for i in range(n):
    prefix[i + 1] = prefix[i] + nums[i]

# Sum of nums[i..j] (inclusive)
range_sum = prefix[j + 1] - prefix[i]

# 2D prefix sum
prefix = [[0] * (cols + 1) for _ in range(rows + 1)]
for r in range(rows):
    for c in range(cols):
        prefix[r+1][c+1] = (grid[r][c]
                            + prefix[r][c+1]
                            + prefix[r+1][c]
                            - prefix[r][c])

# Submatrix sum [r1,c1]..[r2,c2]
total = (prefix[r2+1][c2+1]
       - prefix[r1][c2+1]
       - prefix[r2+1][c1]
       + prefix[r1][c1])
```

---

## Sliding window

```python
# Fixed-size window of length k
for r in range(len(nums)):
    # add nums[r] to window
    if r >= k:
        # remove nums[r - k] from window
    if r >= k - 1:
        # record answer

# Variable-size window (shrink when invalid)
l = 0
for r in range(len(nums)):
    # expand: add nums[r]
    while window_invalid():
        # shrink: remove nums[l]
        l += 1
    # record answer for window [l, r]
```

---

## Two pointers

```python
# Opposite ends
l, r = 0, len(nums) - 1
while l < r:
    if condition:
        l += 1
    else:
        r -= 1

# Same direction (fast/slow)
slow = fast = 0
while fast < len(nums):
    if condition:
        slow += 1
    fast += 1
```

---

## Stack patterns

```python
# Monotonic stack (next greater element)
stack = []
result = [-1] * n
for i in range(n):
    while stack and nums[stack[-1]] < nums[i]:
        idx = stack.pop()
        result[idx] = nums[i]
    stack.append(i)

# Parenthesis matching
stack = []
for ch in s:
    if ch in "([{":
        stack.append(ch)
    else:
        if not stack or stack[-1] != matching[ch]:
            return False
        stack.pop()
return len(stack) == 0
```

---

## Graph building

```python
from collections import defaultdict

# Adjacency list from edge list
graph = defaultdict(list)
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)   # remove for directed

# In-degree (for topological sort / Kahn's)
in_degree = [0] * n
for u, v in edges:
    graph[u].append(v)
    in_degree[v] += 1
```

---

## Union-Find (DSU)

```python
parent = list(range(n))
rank = [0] * n

def find(x):
    if parent[x] != x:
        parent[x] = find(parent[x])    # path compression
    return parent[x]

def union(x, y):
    px, py = find(x), find(y)
    if px == py:
        return False                    # already connected
    if rank[px] < rank[py]:
        px, py = py, px
    parent[py] = px                     # union by rank
    if rank[px] == rank[py]:
        rank[px] += 1
    return True
```

---

## Itertools

```python
from itertools import (
    combinations,       # C(n, r) — order doesn't matter
    permutations,       # P(n, r) — order matters
    product,            # Cartesian product (nested loops)
    accumulate,         # running prefix sum/product
    chain,              # flatten iterables
    groupby,            # group consecutive equal elements
)

list(combinations([1,2,3], 2))      # [(1,2),(1,3),(2,3)]
list(permutations([1,2,3], 2))      # all ordered pairs
list(product([0,1], repeat=3))      # all 3-bit combos

import itertools
accumulate([1,2,3,4], initial=0)    # [0,1,3,6,10]
```

---

## Miscellaneous

```python
# Enumerate
for i, val in enumerate(lst):
    ...

# Zip (stops at shortest)
for a, b in zip(lst1, lst2):
    ...

# zip_longest
from itertools import zip_longest
for a, b in zip_longest(lst1, lst2, fillvalue=0):
    ...

# Unpack min/max with index
min_val = min(nums)
min_idx = nums.index(min_val)
min_idx, min_val = min(enumerate(nums), key=lambda x: x[1])

# any / all
any(x > 0 for x in nums)
all(x > 0 for x in nums)

# Flatten one level
flat = [x for row in matrix for x in row]

# Recursion limit (for deep DFS)
import sys
sys.setrecursionlimit(10**6)

# Direction vectors (4-directional grid)
dirs = [(0,1),(0,-1),(1,0),(-1,0)]

# Direction vectors (8-directional grid)
dirs = [(dr, dc) for dr in [-1,0,1] for dc in [-1,0,1] if (dr, dc) != (0,0)]
```
