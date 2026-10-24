---
title: Minimum Difference Element
difficulty: Medium
tags:
  - Array
  - Binary Search
---

# Minimum Difference Element

## Problem description

Given a sorted array of numbers and a target number `key`, find the element with the minimum absolute difference from `key`. If two elements have the same difference, return the smaller one.

## Examples

**Example 1:**

```plaintext
Input: arr = [4, 6, 10], key = 7
Output: 6
Explanation: |4-7|=3, |6-7|=1, |10-7|=3. Minimum difference is 1, at element 6.
```

**Example 2:**

```plaintext
Input: arr = [4, 6, 10], key = 4
Output: 4
Explanation: Exact match.
```

**Example 3:**

```plaintext
Input: arr = [1, 3, 8, 10, 15], key = 12
Output: 10
Explanation: |10-12|=2, |15-12|=3. Closest is 10.
```

**Example 4:**

```plaintext
Input: arr = [4, 6, 10], key = 8
Output: 6
Explanation: |6-8|=2, |10-8|=2. Tie — return the smaller element 6.
```

## Constraints

- `1 <= arr.length <= 10^4`
- `-10^4 <= arr[i] <= 10^4`
- `arr` is sorted in ascending order with distinct elements.

## Hints

<details>
<summary>Hint 1</summary>

After a failed binary search, where do `left` and `right` land relative to the key? Which two array elements are closest to the key at that point?

</details>

<details>
<summary>Hint 2</summary>

When the loop exits without a match, `arr[right]` is the floor (largest element ≤ key) and `arr[left]` is the ceiling (smallest element ≥ key). The answer is whichever of those two is closer — the minimum difference element must be one of these two neighbors.

</details>

## Solution

### Intuition

Run a standard binary search. Return immediately on an exact match. Otherwise, let the loop run to completion.

When the loop exits without a match, `left` and `right` have crossed: `left > right`. From the [ceiling](./02-ceiling-of-a-number.md) and [floor](./02.1-floor-of-a-number.md) analysis:

- `arr[right]` is the floor — the largest element ≤ key (or out of bounds if key is smaller than everything).
- `arr[left]` is the ceiling — the smallest element ≥ key (or out of bounds if key is larger than everything).

```plaintext
arr = [4, 6, 10], key = 7

left=0 right=2  mid=1  arr[1]=6 < 7  →  left=2
left=2 right=2  mid=2  arr[2]=10 > 7 →  right=1

loop ends: right=1, left=2
  arr[right]=6  |6-7|=1
  arr[left]=10  |10-7|=3
  → return 6 ✓

arr = [4, 6, 10], key = 8  (tie: both neighbors equidistant)

loop ends: right=1, left=2
  arr[right]=6  |6-8|=2
  arr[left]=10  |10-8|=2
  → tie: return arr[right]=6 (smaller) ✓

arr = [4, 6, 10], key = 2  (key smaller than all)

left=0 right=2  mid=1  arr[1]=6 > 2  →  right=0
left=0 right=0  mid=0  arr[0]=4 > 2  →  right=-1

loop ends: right=-1 (out of bounds)  →  clamp right=0
  arr[right]=arr[left]=4, same element  →  return 4 ✓

arr = [4, 6, 10], key = 15  (key larger than all)

loop ends: left=3 (out of bounds)  →  clamp left=2
  arr[right]=arr[left]=10, same element  →  return 10 ✓
```

Clamping the out-of-bounds pointer to the nearest edge collapses both candidates to the same element, so the comparison still works — `abs(x - key) <= abs(x - key)` is always true, returning that element. No separate branch needed.

### Algorithm

1. Run standard binary search; return `arr[mid]` on an exact match.
2. After the loop, clamp: if `left >= len(arr)` set `left = len(arr) - 1`; if `right < 0` set `right = 0`.
3. Compare `|arr[right] - key|` and `|arr[left] - key|`; return the closer one. On a tie, return `arr[right]` (the smaller value).

### Complexity analysis

- Time complexity: $O(\log n)$ — one binary search pass.
- Space complexity: $O(1)$ — only the two pointers.

```python
from typing import List


class Solution:
    def search_min_diff_element(self, arr: List[int], key: int) -> int:
        left, right = 0, len(arr) - 1

        while left <= right:
            mid = left + (right - left) // 2

            if arr[mid] == key:
                return arr[mid]
            elif key < arr[mid]:
                right = mid - 1
            else:
                left = mid + 1

        # clamp out-of-bounds pointers to the nearest edge
        if left >= len(arr):
            left = len(arr) - 1
        if right < 0:
            right = 0

        # arr[right] = floor, arr[left] = ceiling
        # <= keeps arr[right] on a tie (smaller value)
        if abs(arr[right] - key) <= abs(arr[left] - key):
            return arr[right]

        return arr[left]
```
