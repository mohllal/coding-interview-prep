---
title: Find the First Missing Positive Number
difficulty: Hard
leetcode_title: First Missing Positive
leetcode: https://leetcode.com/problems/first-missing-positive/
tags:
  - Array
  - Hash Table
---

# Find the First Missing Positive Number

## Problem description

Given an unsorted integer array `nums`, return the smallest missing positive integer.

You must implement an algorithm that runs in $O(n)$ time and uses $O(1)$ extra space.

## Examples

**Example 1:**

```plaintext
Input: nums = [1,2,0]
Output: 3
```

**Example 2:**

```plaintext
Input: nums = [3,4,-1,1]
Output: 2
```

**Example 3:**

```plaintext
Input: nums = [7,8,9,11,12]
Output: 1
```

## Constraints

- `1 <= nums.length <= 10^5`
- `-2^31 <= nums[i] <= 2^31 - 1`

## Hints

<details>
<summary>Hint 1</summary>

The array may hold negatives and values beyond `n`. None of those can be the answer, because the answer is always in `1..n + 1`.

</details>

<details>
<summary>Hint 2</summary>

So place only the values that have a home, and ignore the rest. The first index without its home value gives the answer; if there is none, the answer is `n + 1`.

</details>

## Solution

### Intuition

If the array had all positives `1..n` present, the answer would be `n + 1`. So we only care about placing values in the range `1..n`.

Using cyclic sort, we try to place each value `x` at index `x - 1`. After placement, the first index `i` where `nums[i] != i + 1` implies `i + 1` is missing.

### Algorithm

1. For each index `i`, while `nums[i]` is in `[1..n]` and not in its correct place, swap it into index `nums[i] - 1`
2. Scan from left to right; return the first `i + 1` such that `nums[i] != i + 1`
3. If all positions match, return `n + 1`

### Complexity analysis

- Time complexity: $O(n)$ — each value is swapped into place at most once.
- Space complexity: $O(1)$ — in-place.

```python
from typing import List


class Solution:
    def first_missing_positive(self, nums: List[int]) -> int:
        n = len(nums)
        i = 0

        while i < n:
            correct_idx = nums[i] - 1
            if 1 <= nums[i] <= n and nums[i] != nums[correct_idx]:
                nums[i], nums[correct_idx] = nums[correct_idx], nums[i]
            else:
                i += 1

        for i in range(n):
            if nums[i] != i + 1:
                return i + 1

        return n + 1
```

---

## Variation: sorted array

When the input is sorted, no placement pass is needed. Walk a `candidate` counter starting at 1 alongside the array — whenever the current value equals `candidate`, the number exists so we advance.

Any gap means `candidate` is the answer. Negatives, zeros, and duplicates are automatically skipped since they'll never equal the current `candidate`.

```python
from typing import List


def first_missing_positive_sorted(arr: List[int]) -> int:
    candidate = 1
    for num in arr:
        if num == candidate:
            candidate += 1
    return candidate
```
