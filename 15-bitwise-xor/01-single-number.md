---
title: Single Number
difficulty: Easy
leetcode_title: Single Number
leetcode: https://leetcode.com/problems/single-number/
tags:
  - Array
  - Bit Manipulation
---

# Single Number

## Problem description

Given a non-empty array of integers `nums`, every element appears **twice** except for one. Find that single one.

You must implement a solution with $O(n)$ time and $O(1)$ extra space.

## Examples

**Example 1:**

```plaintext
Input: nums = [2, 2, 1]
Output: 1
```

**Example 2:**

```plaintext
Input: nums = [4, 1, 2, 1, 2]
Output: 4
```

**Example 3:**

```plaintext
Input: nums = [1]
Output: 1
```

## Constraints

- `1 <= nums.length <= 3 * 10^4`
- `-3 * 10^4 <= nums[i] <= 3 * 10^4`
- Every element appears exactly twice except for one element which appears exactly once.

## Hints

<details>
<summary>Hint 1</summary>

If you XOR a number with itself you get 0. If you XOR a number with 0 you get the number back. What happens if you XOR every element in the array together?

</details>

<details>
<summary>Hint 2</summary>

Every duplicate pair cancels to 0. The single unpaired number XOR-ed with 0 returns itself. So XOR-ing the entire array leaves exactly the answer.

</details>

## Solution

### Intuition

XOR has two key properties: `a ^ a = 0` and `a ^ 0 = a`. Every element that appears twice contributes `x ^ x = 0` to the running total. The single element appears once, so it contributes `x ^ 0 = x`. All pairs cancel and the lone value survives.

```plaintext
nums = [1, 4, 2, 1, 3, 2, 3]

result = 0
  ^ 1 → 1
  ^ 4 → 5
  ^ 2 → 7
  ^ 1 → 6   (1^1=0, so 4^2 remains)
  ^ 3 → 5
  ^ 2 → 7
  ^ 3 → 4   (3^3=0, 2^2=0 → only 4 remains)

result = 4 ✓
```

### Complexity analysis

- Time: $O(n)$ — one pass through the array.
- Space: $O(1)$ — no extra storage.

```python
from typing import List


class Solution:
    def singleNumber(self, nums: List[int]) -> int:
        result = 0
        for num in nums:
            result ^= num
        return result
```
