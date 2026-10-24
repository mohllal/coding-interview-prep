---
title: Bitonic Array Maximum
difficulty: Medium
leetcode: https://leetcode.com/problems/peak-index-in-a-mountain-array/
tags:
  - Array
  - Binary Search
---

# Bitonic Array Maximum

## Problem description

Given a **bitonic array** (strictly increases then strictly decreases), find its maximum element.

## Examples

**Example 1:**

```plaintext
Input: arr = [1, 3, 8, 12, 4, 2]
Output: 12
Explanation: Array increases to 12 then decreases.
```

**Example 2:**

```plaintext
Input: arr = [3, 8, 3, 1]
Output: 8
```

**Example 3:**

```plaintext
Input: arr = [1, 3, 8, 12]
Output: 12
Explanation: Purely ascending — peak is the last element.
```

**Example 4:**

```plaintext
Input: arr = [10, 9, 8]
Output: 10
Explanation: Purely descending — peak is the first element.
```

## Constraints

- `3 <= arr.length <= 10^4`
- All elements are distinct.
- The array is bitonic (there exists exactly one peak).

## Hints

<details>
<summary>Hint 1</summary>

Compare `arr[mid]` to `arr[mid + 1]`. If `arr[mid] > arr[mid + 1]`, you are in the descending part (or at the peak itself). If `arr[mid] < arr[mid + 1]`, you are still in the ascending part. Which half holds the peak in each case?

</details>

<details>
<summary>Hint 2</summary>

Use the find-leftmost template (`while left < right`): when `arr[mid] > arr[mid + 1]`, set `right = mid`; otherwise set `left = mid + 1`. The loop closes on the peak index.

</details>

## Solution

### Intuition

At any midpoint:

- If `arr[mid] > arr[mid + 1]`, we are on the descending slope or exactly at the peak. The peak is at `mid` or to the left — shrink right to `mid`.
- If `arr[mid] < arr[mid + 1]`, we are on the ascending slope. The peak is strictly to the right — advance left to `mid + 1`.

```plaintext
arr = [1, 3, 8, 12, 4, 2]

left=0 right=5  mid=2  arr[2]=8  < arr[3]=12  →  left=3
left=3 right=5  mid=4  arr[4]=4  > arr[5]=2   →  right=4
left=3 right=4  mid=3  arr[3]=12 > arr[4]=4   →  right=3

left == right == 3  →  arr[3] = 12 ✓
```

Purely ascending (`[1, 3, 8, 12]`): every comparison finds `arr[mid] < arr[mid+1]`, so `left` advances until it reaches the last index. Purely descending (`[10, 9, 8]`): first comparison gives `arr[0] > arr[1]`, so `right` collapses to 0.

### Algorithm

1. Use `left = 0`, `right = len(arr) - 1`.
2. While `left < right`:
   - Compute `mid`.
   - If `arr[mid] > arr[mid + 1]`, set `right = mid`.
   - Else set `left = mid + 1`.
3. Return `arr[left]`.

### Complexity analysis

- Time complexity: $O(\log n)$ — one binary search pass.
- Space complexity: $O(1)$.

```python
from typing import List


class Solution:
    def find_max_in_bitonic_array(self, arr: List[int]) -> int:
        left, right = 0, len(arr) - 1

        while left < right:
            mid = left + (right - left) // 2
            if arr[mid] > arr[mid + 1]:
                right = mid
            else:
                left = mid + 1

        return arr[left]
```

## Relationship to Search Bitonic Array

This problem is the first step in [Search Bitonic Array](./08-search-bitonic-array.md): find the peak, then binary search both halves independently.
