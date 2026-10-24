---
title: Number Range
difficulty: Medium
leetcode_title: Find First and Last Position of Element in Sorted Array
leetcode: https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/
tags:
  - Array
  - Binary Search
---

# Number Range

## Problem description

Given a sorted array of numbers, find the range (start and end index) of a given number `key` in the array. Return `[-1, -1]` if the number is not found.

## Examples

**Example 1:**

```plaintext
Input: arr = [4, 6, 6, 6, 9], key = 6
Output: [1, 3]
Explanation: 6 appears at indices 1, 2, and 3.
```

**Example 2:**

```plaintext
Input: arr = [1, 3, 8, 10, 15], key = 10
Output: [3, 3]
Explanation: 10 appears only at index 3.
```

**Example 3:**

```plaintext
Input: arr = [1, 3, 8, 10, 15], key = 12
Output: [-1, -1]
Explanation: 12 is not in the array.
```

## Constraints

- `0 <= arr.length <= 10^5`
- `-10^9 <= arr[i] <= 10^9`
- `arr` is sorted in non-decreasing order.

## Hints

<details>
<summary>Hint 1</summary>

A single binary search stops at any occurrence of the key. You need the leftmost and rightmost occurrences specifically. How would you modify the search to always land on one or the other?

</details>

<details>
<summary>Hint 2</summary>

Run binary search twice. For the first occurrence: when you find the key, record it and keep searching left (`right = mid - 1`). For the last occurrence: when you find the key, record it and keep searching right (`left = mid + 1`).

</details>

## Solution

### Intuition

Standard binary search stops at *any* index where `arr[mid] == key`. To get the first and last, run it twice with opposite biases:

- **First occurrence**: on a match, save `mid` but then set `right = mid - 1` to keep searching left — there might be an earlier occurrence.
- **Last occurrence**: on a match, save `mid` but set `left = mid + 1` to keep searching right.

```plaintext
arr = [4, 6, 6, 6, 9], key = 6

--- first occurrence ---
left=0 right=4  mid=2  arr[2]=6 == 6  →  first=2, right=1
left=0 right=1  mid=0  arr[0]=4 < 6   →  left=1
left=1 right=1  mid=1  arr[1]=6 == 6  →  first=1, right=0
loop ends. first = 1 ✓

--- last occurrence ---
left=0 right=4  mid=2  arr[2]=6 == 6  →  last=2, left=3
left=3 right=4  mid=3  arr[3]=6 == 6  →  last=3, left=4
left=4 right=4  mid=4  arr[4]=9 > 6   →  right=3
loop ends. last = 3 ✓
```

### Algorithm

1. Run binary search biased left: on a match record `mid` and set `right = mid - 1`. After the loop, `first` holds the first occurrence (or `-1` if the key was never found).
2. Run binary search biased right: on a match record `mid` and set `left = mid + 1`. After the loop, `last` holds the last occurrence.
3. Return `[first, last]`.

### Complexity analysis

- Time complexity: $O(\log n)$ — two binary search passes, each $O(\log n)$.
- Space complexity: $O(1)$ — only a handful of variables.

```python
from typing import List


class Solution:
    def find_range(self, arr: List[int], key: int) -> List[int]:
        result = [-1, -1]

        # first occurrence: keep searching left after a match
        left, right = 0, len(arr) - 1
        while left <= right:
            mid = left + (right - left) // 2
            if arr[mid] < key:
                left = mid + 1
            elif arr[mid] > key:
                right = mid - 1
            else:
                result[0] = mid
                right = mid - 1

        # last occurrence: keep searching right after a match
        left, right = 0, len(arr) - 1
        while left <= right:
            mid = left + (right - left) // 2
            if arr[mid] < key:
                left = mid + 1
            elif arr[mid] > key:
                right = mid - 1
            else:
                result[1] = mid
                left = mid + 1

        return result
```
