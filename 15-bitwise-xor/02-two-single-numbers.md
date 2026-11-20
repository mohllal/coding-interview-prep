---
title: Two Single Numbers
difficulty: Medium
leetcode_title: Single Number III
leetcode: https://leetcode.com/problems/single-number-iii/
tags:
  - Array
  - Bit Manipulation
---

# Two Single Numbers

## Problem description

Given an integer array `nums`, in which exactly two elements appear only once and all the other elements appear exactly twice, find the two elements that appear only once.

You must write an algorithm that runs in $O(n)$ time and uses $O(1)$ extra space.

## Examples

**Example 1:**

```plaintext
Input: nums = [1, 4, 2, 1, 3, 5, 6, 2, 3, 5]
Output: [4, 6]
```

**Example 2:**

```plaintext
Input: nums = [2, 1, 3, 2]
Output: [1, 3]
```

## Constraints

- `2 <= nums.length <= 3 * 10^4`
- `-2^31 <= nums[i] <= 2^31 - 1`
- Each integer in `nums` will appear twice, only two integers will appear once.

## Hints

<details>
<summary>Hint 1</summary>

XOR-ing everything gives `num1 ^ num2`. You can't split them from that alone. But `num1 ^ num2` is nonzero — what does a set bit in it tell you about `num1` and `num2`?

</details>

<details>
<summary>Hint 2</summary>

A set bit at position `k` in `num1 ^ num2` means `num1` and `num2` differ at bit `k` — one has a 1 there, the other has a 0. Use that bit to split the entire array into two groups: numbers with bit `k` set, and numbers without. Each group contains exactly one of the two single numbers, so XOR each group independently to find them.

</details>

## Solution

### Intuition

XOR-ing everything gives `xor = num1 ^ num2`. Since `num1 != num2`, `xor != 0` — at least one bit differs. Take the **rightmost set bit** of `xor`: this bit is 1 in one of the two numbers and 0 in the other. Use it to partition the array into two groups:

- Group A: numbers with that bit set.
- Group B: numbers without that bit set.

Every duplicate pair lands in the same group (both copies share the same bits), so they cancel within their group. Each group ends up with exactly one unpaired number. XOR each group to extract it.

```plaintext
nums = [1, 4, 2, 1, 3, 5, 6, 2, 3, 5]

Step 1 — XOR everything:
  pairs cancel: (1^1), (2^2), (3^3), (5^5) → 0
  survivors:    4 ^ 6 = 100 ^ 110 = 010 = 2
  xor = 2

Step 2 — rightmost set bit of xor=2:
  2 & (-2) = 010 & 110 = 010 = 2   (bit position 1)

Step 3 — partition on bit 1, XOR each group:
  num  bin   bit1
   1   001    0  → group B
   4   100    0  → group B
   2   010    1  → group A
   1   001    0  → group B
   3   011    1  → group A
   5   101    0  → group B
   6   110    1  → group A
   2   010    1  → group A
   3   011    1  → group A
   5   101    0  → group B

  Group A: [2, 3, 6, 2, 3] → (2^2) ^ (3^3) ^ 6 = 6
  Group B: [1, 4, 1, 5, 5] → (1^1) ^ (5^5) ^ 4 = 4

Result: [6, 4] ✓
```

The rightmost set bit is extracted with `diff & (-diff)`: negation in two's complement flips all bits and adds 1, so the result isolates the lowest set bit.

### Complexity analysis

- Time: $O(n)$ — two passes through the array.
- Space: $O(1)$ — only a few integer variables.

```python
from typing import List


class Solution:
    def singleNumber(self, nums: List[int]) -> List[int]:
        # Step 1: XOR everything → num1 ^ num2
        xor = 0
        for num in nums:
            xor ^= num

        # Step 2: rightmost set bit (1 bit) — where num1 and num2 differ
        diff_bit = xor & (-xor)

        # Step 3: partition on that bit and XOR each group
        num1 = 0
        for num in nums:
            if num & diff_bit:
                num1 ^= num

        num2 = xor ^ num1   # since num1 ^ num2 = xor

        return [num1, num2]
```
