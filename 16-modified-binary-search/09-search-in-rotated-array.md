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

## Solution 1: Sorted-half test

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

## Solution 2: Find rotation point, then binary search each half

### Intuition

A rotated sorted array is two sorted subarrays glued at the rotation point (the index of the minimum):

```plaintext
[4, 5, 7, 9, 10, -1, 2]
                 ^
                 rotation point (index 5, value -1)

left half:  [4, 5, 7, 9, 10]  →  arr[0..4]   (sorted ascending)
right half: [-1, 2]           →  arr[5..6]   (sorted ascending)
```

If you know the rotation index, both halves are ordinary sorted arrays — plain binary search works on each.

This trades the per-step "which half is sorted?" reasoning of Solution 1 for an explicit upfront step, making each search itself simpler.

```plaintext
nums = [4, 5, 7, 9, 10, -1, 2], target = 10

rotation = 5  (index of -1)

binary search [0..4] = [4, 5, 7, 9, 10]:
  mid=2  7 < 10   →  left=3
  mid=3  9 < 10   →  left=4
  mid=4  10 == 10  →  return 4 ✓

nums = [4, 5, 7, 9, 10, -1, 2], target = -1

rotation = 5

binary search [0..4]: not found
binary search [5..6] = [-1, 2]:
  mid=5  -1 == -1  →  return 5 ✓
```

Edge case: if rotation = 0 the array is not rotated. The first call searches `[0..-1]` (empty range, returns -1 immediately) and the second searches the whole array.

### Algorithm

1. Find the rotation index: binary search for the minimum using `nums[mid] > nums[right]` → `left = mid + 1`, else `right = mid`.
2. Binary search `nums[0..rotation-1]` (left sorted half).
3. If not found, binary search `nums[rotation..n-1]` (right sorted half).
4. Return the index found, or `-1`.

### Complexity analysis

- Time complexity: $O(\log n)$ — three passes, each $O(\log n)$.
- Space complexity: $O(1)$.

```python
from typing import List


class Solution:
    def search(self, nums: List[int], target: int) -> int:
        rotation = self._find_rotation(nums)

        result = self._binary_search(nums, target, 0, rotation - 1)
        if result != -1:
            return result

        return self._binary_search(nums, target, rotation, len(nums) - 1)

    def _find_rotation(self, nums: List[int]) -> int:
        left, right = 0, len(nums) - 1
        while left < right:
            mid = left + (right - left) // 2
            if nums[mid] > nums[right]:
                left = mid + 1
            else:
                right = mid
        return left

    def _binary_search(self, nums: List[int], target: int, left: int, right: int) -> int:
        while left <= right:
            mid = left + (right - left) // 2
            if nums[mid] == target:
                return mid
            elif target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        return -1
```
