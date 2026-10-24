---
title: Search Bitonic Array
difficulty: Hard
leetcode: https://leetcode.com/problems/find-in-mountain-array/
tags:
  - Array
  - Binary Search
---

# Search Bitonic Array

## Problem description

Given a **bitonic array** (strictly increases then strictly decreases) and a target `key`, find the index of `key`. Return `-1` if it does not exist.

## Examples

**Example 1:**

```plaintext
Input: arr = [1, 3, 8, 4, 3], key = 4
Output: 3
```

**Example 2:**

```plaintext
Input: arr = [3, 8, 3, 1], key = 8
Output: 1
```

**Example 3:**

```plaintext
Input: arr = [1, 3, 8, 12], key = 5
Output: -1
```

**Example 4:**

```plaintext
Input: arr = [10, 9, 8], key = 10
Output: 0
```

## Constraints

- `3 <= arr.length <= 10^4`
- All elements are distinct.
- The array is bitonic.

## Hints

<details>
<summary>Hint 1</summary>

A bitonic array is two sorted arrays glued together: an ascending half `[0, peak]` and a descending half `[peak+1, n-1]`. If you know where the peak is, you can binary search each half.

</details>

<details>
<summary>Hint 2</summary>

Find the peak index first using the [Bitonic Array Maximum](./07-bitonic-array-maximum.md) technique. Then run standard binary search on the ascending half; if not found, run binary search on the descending half with the comparison flipped.

</details>

## Solution

### Intuition

A bitonic array is really two sorted subarrays: ascending on the left (`[0, peak]`) and descending on the right (`[peak+1, n-1]`).

1. Find the peak index — the boundary between the two halves.
2. Binary search the ascending half with the normal comparison.
3. If not found, binary search the descending half with the comparison flipped (move right when key < arr[mid] instead of left).

```plaintext
arr = [1, 3, 8, 4, 3], key = 4

peak = 2  (arr[2] = 8)

ascending search [0..2]:  [1, 3, 8]
  mid=1  arr[1]=3 < 4  →  left=2
  mid=2  arr[2]=8 > 4  →  right=1
  left > right  →  not found

descending search [3..4]:  [4, 3]
  mid=3  arr[3]=4 == 4  →  return 3 ✓
```

### Algorithm

1. Find `peak` using the find-leftmost template on `arr[mid]` vs `arr[mid+1]`.
2. Binary search `arr[0..peak]` (ascending): standard comparisons.
3. If not found, binary search `arr[peak+1..n-1]` (descending): flip `<` and `>`.
4. Return the index found, or `-1`.

### Complexity analysis

- Time complexity: $O(\log n)$ — three passes, each $O(\log n)$.
- Space complexity: $O(1)$.

```python
from typing import List


class Solution:
    def search_bitonic_array(self, arr: List[int], key: int) -> int:
        peak = self._find_peak(arr)

        result = self._binary_search(arr, key, 0, peak, ascending=True)
        if result != -1:
            return result

        return self._binary_search(arr, key, peak + 1, len(arr) - 1, ascending=False)

    def _find_peak(self, arr: List[int]) -> int:
        left, right = 0, len(arr) - 1
        while left < right:
            mid = left + (right - left) // 2
            if arr[mid] > arr[mid + 1]:
                right = mid
            else:
                left = mid + 1
        return left

    def _binary_search(self, arr: List[int], key: int, left: int, right: int, ascending: bool) -> int:
        while left <= right:
            mid = left + (right - left) // 2
            if arr[mid] == key:
                return mid
            if ascending:
                if key < arr[mid]:
                    right = mid - 1
                else:
                    left = mid + 1
            else:
                if key > arr[mid]:
                    right = mid - 1
                else:
                    left = mid + 1
        return -1
```
