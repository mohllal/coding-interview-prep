---
title: Order-agnostic Binary Search
difficulty: Easy
leetcode_title: Binary Search
leetcode: https://leetcode.com/problems/binary-search/
tags:
  - Array
  - Binary Search
---

# Order-agnostic Binary Search

## Problem description

Given a sorted array of numbers, find if a given number `key` is present in the array. The array can be sorted in ascending or descending order. Return the index of `key` if found, `-1` otherwise.

## Examples

**Example 1:**

```plaintext
Input: arr = [1, 3, 8, 10, 15], key = 10
Output: 3
Explanation: 10 is at index 3. The array is ascending.
```

**Example 2:**

```plaintext
Input: arr = [15, 10, 8, 3, 1], key = 10
Output: 1
Explanation: 10 is at index 1. The array is descending.
```

**Example 3:**

```plaintext
Input: arr = [1, 3, 8, 10, 15], key = 12
Output: -1
Explanation: 12 is not in the array.
```

## Constraints

- `1 <= arr.length <= 10^4`
- `-10^4 <= arr[i] <= 10^4`
- All elements of `arr` are unique.
- `arr` is sorted in ascending or descending order.

## Hints

<details>
<summary>Hint 1</summary>

Classic binary search compares `arr[mid]` to the target to decide which half to discard. The comparison assumes ascending order. What single check before the loop lets you handle descending order with the same comparisons?

</details>

<details>
<summary>Hint 2</summary>

Check `arr[left] < arr[right]` once to learn the direction. Then flip the `left = mid + 1` and `right = mid - 1` assignments when the array is descending.

</details>

## Solution

### Intuition

Standard binary search works because "the target is smaller than `arr[mid]`" implies the target is in the left half — but only in an ascending array. In a descending array, the same comparison implies the opposite.

Detect the direction once from `arr[left]` vs `arr[right]`, then run the same loop with the two branches swapped when the array is descending.

```plaintext
arr = [15, 10, 8, 3, 1], key = 10   (descending)

left=0 right=4  mid=2  arr[2]=8
  descending and 10 > 8  →  right half is smaller → go left: right = 1

left=0 right=1  mid=0  arr[0]=15
  descending and 10 < 15 → go right: left = 1

left=1 right=1  mid=1  arr[1]=10 == 10 → return 1
```

### Algorithm

1. Set `left = 0`, `right = len(arr) - 1`.
2. Check once whether the array is ascending (`arr[left] < arr[right]`).
3. In the loop:
   - If `arr[mid] == key`, return `mid`.
   - For ascending: if `key < arr[mid]` go left, else go right.
   - For descending: if `key > arr[mid]` go left, else go right.
4. Return `-1` if the loop ends without a match.

### Complexity analysis

- Time complexity: $O(\log n)$ — the window halves each iteration.
- Space complexity: $O(1)$ — only the two pointers.

```python
from typing import List


class Solution:
    def search(self, arr: List[int], key: int) -> int:
        left, right = 0, len(arr) - 1
        ascending = arr[left] < arr[right]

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
