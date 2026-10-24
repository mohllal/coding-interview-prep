---
title: Rotation Count
difficulty: Medium
leetcode: https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/
tags:
  - Array
  - Binary Search
---

# Rotation Count

## Problem description

Given a sorted array that has been rotated at an unknown pivot, find how many times it has been rotated. All elements are distinct.

The rotation count equals the index of the minimum element.

## Examples

**Example 1:**

```plaintext
Input: arr = [10, 15, 1, 3, 8]
Output: 2
Explanation: Array was [1, 3, 8, 10, 15], rotated 2 times.
             Minimum is at index 2 → 2 rotations.
```

**Example 2:**

```plaintext
Input: arr = [4, 5, 7, 9, 10, -1, 2]
Output: 5
Explanation: Minimum (-1) is at index 5 → 5 rotations.
```

**Example 3:**

```plaintext
Input: arr = [1, 3, 8, 10]
Output: 0
Explanation: Not rotated; minimum is at index 0.
```

## Constraints

- `1 <= arr.length <= 10^4`
- All elements are distinct.

## Hints

<details>
<summary>Hint 1</summary>

The rotation count equals the index of the minimum element. How do you binary search for the minimum in a rotated sorted array?

</details>

<details>
<summary>Hint 2</summary>

Compare `arr[mid]` to `arr[right]`. If `arr[mid] > arr[right]`, the minimum is in the right half (the break point is there). Otherwise the minimum is at `mid` or in the left half.

</details>

## Solution

### Intuition

After rotating a sorted array, the minimum sits right at the break point. Everything before the break is larger than everything after it.

At any midpoint, compare `arr[mid]` to `arr[right]`:

- If `arr[mid] > arr[right]`, the break point (and minimum) is in the right half → `left = mid + 1`.
- Else, `arr[mid]` could itself be the minimum, or the minimum is to the left → `right = mid`.

Let's understand why comparing `arr[mid]` to `arr[right]` tells us where the rotation/break point is:

- If `arr[mid] > arr[right]`, since the array is rotated and all elements are unique, this is only possible if the smallest element (rotation point) lies strictly after `mid`. So we move the left boundary: `left = mid + 1`.
- If `arr[mid] <= arr[right]`, this means that everything from `mid` to `right` is sorted, and the minimum cannot be after `mid`. Therefore, the rotation point must be at mid or to its left, so we move the right boundary: `right = mid`.

This works because, after rotation, there is a "drop" in sorted order right at the rotation/minimum point. By always comparing the mid element to the rightmost, we're able to decide which half of the array contains this drop, and narrow our search accordingly.

```plaintext
arr = [10, 15, 1, 3, 8]

left=0 right=4  mid=2  arr[2]=1 <= arr[4]=8   →  right=2
left=0 right=2  mid=1  arr[1]=15 > arr[2]=1   →  left=2

left == right == 2  →  minimum at index 2  →  2 rotations ✓

arr = [1, 3, 8, 10]  (no rotation)

left=0 right=3  mid=1  arr[1]=3 <= arr[3]=10  →  right=1
left=0 right=1  mid=0  arr[0]=1 <= arr[1]=3   →  right=0

left == right == 0  →  minimum at index 0  →  0 rotations ✓
```

### Algorithm

1. Use `left = 0`, `right = len(arr) - 1`.
2. While `left < right`:
   - Compute `mid`.
   - If `arr[mid] > arr[right]` → `left = mid + 1`.
   - Else → `right = mid`.
3. Return `left` (the index of the minimum = rotation count).

### Complexity analysis

- Time complexity: $O(\log n)$ — one binary search pass.
- Space complexity: $O(1)$.

```python
from typing import List


class Solution:
    def count_rotations(self, arr: List[int]) -> int:
        left, right = 0, len(arr) - 1

        while left < right:
            mid = left + (right - left) // 2
            if arr[mid] > arr[right]:
                left = mid + 1
            else:
                right = mid

        return left
```

> **Pitfall — duplicates:** When `arr[mid] == arr[right]`, it is impossible to tell which half the minimum is in. The safe fallback is `right -= 1`, but this degrades to $O(n)$ in the worst case. The solution above assumes distinct elements.
