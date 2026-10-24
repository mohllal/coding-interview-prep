---
title: Search in a Sorted Infinite Array
difficulty: Medium
leetcode_title: Search in a Sorted Array of Unknown Size
leetcode: https://leetcode.com/problems/search-in-a-sorted-array-of-unknown-size/
tags:
  - Array
  - Binary Search
  - Interactive
---

# Search in a Sorted Infinite Array

## Problem description

Given an infinite sorted array (or a sorted array whose size is unknown), find the index of a given number `key`. The array is accessed through a reader object: `reader.get(index)` returns the element at `index`, or a very large value (e.g. `2^31 - 1`) when `index` is out of bounds.

## Examples

**Example 1:**

```plaintext
Input: arr = [4, 6, 8, 10, 12, 14, 16, 18, 20, 22, ...], key = 16
Output: 6
Explanation: 16 is at index 6.
```

**Example 2:**

```plaintext
Input: arr = [4, 6, 8, 10, 12, 14, 16, 18, 20, 22, ...], key = 11
Output: -1
Explanation: 11 is not in the array.
```

## Constraints

- The array is sorted in ascending order and contains unique integers.
- `reader.get(index)` returns `2^31 - 1` for any out-of-bounds index.
- `-10^4 <= arr[i] <= 10^4`

## Hints

<details>
<summary>Hint 1</summary>

Binary search needs a bounded window. If you don't know the array's size, how do you find a right boundary that is guaranteed to contain the key?

</details>

<details>
<summary>Hint 2</summary>

Start with the window `[0, 1]`. If `arr[right] < key`, double both boundaries: `left = right + 1`, `right = right * 2`. Once `arr[right] >= key`, the key must be in `[left, right]` — then run a standard binary search.

</details>

## Solution

### Intuition

Binary search requires knowing `left` and `right`. For a finite sorted array you use `0` and `len - 1`. Here, the size is unknown, so you first locate a window that *contains* the key.

Start with the window `[0, 1]`. If `arr[right] < key`, the key is further right. Set `left = right + 1` (the new window starts just past the old right) and double `right`. Keep doing this until `arr[right] >= key`. At that point, the key — if it exists — is somewhere in `[left, right]`, and you run a standard binary search.

```plaintext
arr = [4, 6, 8, 10, 12, 14, 16, ...], key = 16

window [0, 1]:  arr[1]=6  < 16  →  left=2, right=2
window [2, 4]:  arr[4]=12 < 16  →  left=5, right=8
window [5, 8]:  arr[8]=20 >= 16 →  search [5, 8]

binary search [5, 8]:
  mid=6  arr[6]=16 == 16  →  return 6 ✓
```

The expansion doubles each time, so if the key is at index `i`, the expansion stops within $O(\log i)$ steps. The subsequent binary search is also $O(\log i)$. Total: $O(\log i)$.

### Algorithm

1. Start with `left = 0, right = 1`.
2. While `reader.get(right) < key`: set `left = right + 1`, then `right = right * 2`.
3. Run standard binary search in `[left, right]`.

### Complexity analysis

- Time complexity: $O(\log i)$ — where `i` is the index of the key. The expansion doubles `right` each step so it reaches `i` in $O(\log i)$ steps; the binary search on the resulting window is also $O(\log i)$.
- Space complexity: $O(1)$.

```python
class ArrayReader:
    def get(self, index: int) -> int: ...


class Solution:
    def search(self, reader: ArrayReader, key: int) -> int:
        left, right = 0, 1

        while reader.get(right) < key:
            left = right + 1
            right = right * 2

        while left <= right:
            mid = left + (right - left) // 2
            val = reader.get(mid)

            if val == key:
                return mid
            elif val < key:
                left = mid + 1
            else:
                right = mid - 1

        return -1
```
