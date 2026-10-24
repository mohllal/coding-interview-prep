---
title: Ceiling of a Number
difficulty: Easy
leetcode_title: Search Insert Position
leetcode: https://leetcode.com/problems/search-insert-position/
tags:
  - Array
  - Binary Search
---

# Ceiling of a Number

## Problem description

Given a sorted array and a target number `key`, find the smallest element in the array that is greater than or equal to `key`. Return its index, or `-1` if no such element exists.

## Examples

**Example 1:**

```plaintext
Input: arr = [4, 6, 10], key = 6
Output: 1
Explanation: arr[1] = 6 is the smallest element >= 6.
```

**Example 2:**

```plaintext
Input: arr = [1, 3, 8, 10, 15], key = 12
Output: 4
Explanation: arr[4] = 15 is the smallest element >= 12.
```

**Example 3:**

```plaintext
Input: arr = [4, 6, 10], key = 17
Output: -1
Explanation: No element >= 17 exists.
```

**Example 4:**

```plaintext
Input: arr = [4, 6, 10], key = -1
Output: 0
Explanation: arr[0] = 4 is the smallest element >= -1.
```

## Constraints

- `1 <= arr.length <= 10^4`
- `-10^4 <= arr[i] <= 10^4`
- `arr` is sorted in ascending order with distinct elements.

## Hints

<details>
<summary>Hint 1</summary>

Try standard binary search. When the loop ends without finding an exact match, where do `left` and `right` land relative to the target?

</details>

<details>
<summary>Hint 2</summary>

When the loop exits normally, `left > right`. At that point, `left` is the first index where `arr[left] >= key` — the ceiling. `right` is the last index where `arr[right] < key` — the floor. No extra work needed.

</details>

## Solution

### Intuition

Run a standard binary search. On an exact match, return immediately. Otherwise, let the loop run to completion.

When the loop exits without a match, `left` and `right` have crossed: `left > right`. The final state is:

```plaintext
arr = [1, 3, 8, 10, 15], key = 12

left=0 right=4  mid=2  arr[2]=8  < 12  →  left=3
left=3 right=4  mid=3  arr[3]=10 < 12  →  left=4
left=4 right=4  mid=4  arr[4]=15 > 12  →  right=3

loop ends: left=4, right=3
arr[4] = 15  ← ceiling (smallest >= 12)
arr[3] = 10  ← floor   (largest  <= 12)
```

`left` always lands at the insertion point: the first position where `arr[left] >= key`. That is the ceiling. If `left == len(arr)`, every element is smaller than `key` and no ceiling exists.

### Algorithm

1. If `key > arr[-1]`, return `-1` (no ceiling exists).
2. Run standard binary search: return `mid` on an exact match.
3. After the loop, return `left` — the ceiling index.

### Complexity analysis

- Time complexity: $O(\log n)$ — the window halves each iteration.
- Space complexity: $O(1)$ — only the two pointers.

```python
from typing import List


class Solution:
    def ceiling(self, arr: List[int], key: int) -> int:
        if key > arr[-1]:
            return -1

        left, right = 0, len(arr) - 1

        while left <= right:
            mid = left + (right - left) // 2

            if arr[mid] == key:
                return mid
            elif key < arr[mid]:
                right = mid - 1
            else:
                left = mid + 1

        # left is the first index where arr[left] >= key
        return left
```
