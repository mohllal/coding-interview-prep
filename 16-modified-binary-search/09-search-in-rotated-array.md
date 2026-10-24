---
title: Search in Rotated Array
difficulty: Medium
leetcode: https://leetcode.com/problems/search-in-rotated-sorted-array/
tags:
  - Array
  - Binary Search
---

# Search in Rotated Array

## Problem description

Given a sorted array that has been rotated at an unknown pivot, and a target value `target`, return the index of `target` or `-1` if not found.

## Examples

**Example 1:**

```plaintext
Input: nums = [4, 5, 7, 9, 10, -1, 2], target = 10
Output: 4
```

**Example 2:**

```plaintext
Input: nums = [4, 5, 7, 9, 10, -1, 2], target = 23
Output: -1
```

**Example 3:**

```plaintext
Input: nums = [1], target = 0
Output: -1
```

## Constraints

- `1 <= nums.length <= 5000`
- All elements are distinct.
- `nums` was originally sorted in ascending order and rotated between 1 and n times.

## Hints

<details>
<summary>Hint 1</summary>

A rotated sorted array has exactly one break point. At any `mid`, one of the two halves `[left, mid]` or `[mid+1, right]` is always fully sorted. Can you determine which one?

</details>

<details>
<summary>Hint 2</summary>

If `nums[left] <= nums[mid]`, the left half is sorted. Check if `target` falls in `[nums[left], nums[mid])`. If it does, search left; otherwise search right. Apply the same logic to the right half.

</details>

## Solution

### Intuition

A rotated sorted array always has one contiguous sorted half at every midpoint. The rotation break point can only be in one half — whichever half contains it is unsorted, and the other half is a normal sorted segment.

Identify the sorted half by comparing `nums[left]` to `nums[mid]`:

- If `nums[left] <= nums[mid]` → left half `[left, mid]` is sorted.
  - If `nums[left] <= target < nums[mid]` → target is in the sorted left half → search left.
  - Else → search right.
- Else → right half `[mid+1, right]` is sorted.
  - If `nums[mid] < target <= nums[right]` → target is in the sorted right half → search right.
  - Else → search left.

```plaintext
nums = [4, 5, 7, 9, 10, -1, 2], target = 10

left=0 right=6  mid=3  nums[3]=9
  nums[left]=4 <= nums[mid]=9  →  left half sorted
  target=10 not in [4, 9)  →  left=4

left=4 right=6  mid=5  nums[5]=-1
  nums[left]=10 > nums[mid]=-1  →  right half sorted
  target=10 not in (-1, 2]  →  right=4

left=4 right=4  mid=4  nums[4]=10 == target  →  return 4 ✓
```

### Algorithm

1. Use `left = 0`, `right = len(nums) - 1`.
2. While `left <= right`:
   - Compute `mid`. Return `mid` on an exact match.
   - If `nums[left] <= nums[mid]` (left half is sorted):
     - If `nums[left] <= target < nums[mid]` → `right = mid - 1`.
     - Else → `left = mid + 1`.
   - Else (right half is sorted):
     - If `nums[mid] < target <= nums[right]` → `left = mid + 1`.
     - Else → `right = mid - 1`.
3. Return `-1`.

### Complexity analysis

- Time complexity: $O(\log n)$ — standard binary search with one extra comparison per step.
- Space complexity: $O(1)$.

```python
from typing import List


class Solution:
    def search(self, nums: List[int], target: int) -> int:
        left, right = 0, len(nums) - 1

        while left <= right:
            mid = left + (right - left) // 2

            if nums[mid] == target:
                return mid

            # left half is sorted
            if nums[left] <= nums[mid]:
                if nums[left] <= target < nums[mid]:
                    right = mid - 1
                else:
                    left = mid + 1
            # right half is sorted
            else:
                if nums[mid] < target <= nums[right]:
                    left = mid + 1
                else:
                    right = mid - 1

        return -1
```
