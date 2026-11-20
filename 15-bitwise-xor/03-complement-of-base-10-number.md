---
title: Complement of Base 10 Number
difficulty: Medium
leetcode_title: Complement of Base 10 Integer
leetcode: https://leetcode.com/problems/complement-of-base-10-integer/
tags:
  - Bit Manipulation
---

# Complement of Base 10 Number

## Problem description

The **complement** of an integer is the integer you get by flipping all the bits in its binary representation.

Given an integer `n`, return its complement.

## Examples

**Example 1:**

```plaintext
Input: n = 5
Output: 2
Explanation: 5 is 101 in binary. Its complement is 010 = 2.
```

**Example 2:**

```plaintext
Input: n = 7
Output: 0
Explanation: 7 is 111 in binary. Its complement is 000 = 0.
```

**Example 3:**

```plaintext
Input: n = 10
Output: 5
Explanation: 10 is 1010 in binary. Its complement is 0101 = 5.
```

## Constraints

- `0 <= n < 10^9`

## Hints

<details>
<summary>Hint 1</summary>

XOR with a value flips bits where the mask has a 1. If you XOR `n` with a mask of all 1s that is exactly as wide as `n`, every bit flips — that's the complement.

</details>

<details>
<summary>Hint 2</summary>

How do you build a mask of all 1s that is exactly `b` bits wide? `2^b - 1` gives you that mask. Figure out `b` from the number of bits in `n`.

</details>

<details>
<summary>Hint 3</summary>

Handle `n = 0` as a special case — it has no set bits, so the bit-length formula doesn't apply. By convention its complement is 1.

</details>

## Solution

### Intuition

XOR-ing a bit with 1 flips it: `0 ^ 1 = 1`, `1 ^ 1 = 0`. So to complement `n`, XOR it with a mask of all 1s that spans exactly `n`'s bit width.

If `n` has `b` bits, the mask is `2^b - 1` (all bits set up to position `b - 1`). XOR-ing `n` with this mask flips every bit.

```plaintext
n = 10   →   1010  (4 bits)
mask     →   1111  = 2^4 - 1 = 15
n ^ mask →   0101  = 5 ✓

n = 5    →   101   (3 bits)
mask     →   111   = 2^3 - 1 = 7
n ^ mask →   010   = 2 ✓
```

Python's `n.bit_length()` gives the number of bits needed to represent `n`, which is exactly `b`.

Edge case: `n = 0` has `bit_length() = 0`, so the formula gives `mask = 0` and `0 ^ 0 = 0`, not 1. Handle it explicitly.

### Complexity analysis

- Time: $O(\log n)$ — `bit_length()` runs in proportion to the number of bits.
- Space: $O(1)$.

```python
class Solution:
    def bitwiseComplement(self, n: int) -> int:
        if n == 0:
            return 1

        bit_length = n.bit_length()
        all_bits_set = (1 << bit_length) - 1   # 2^b - 1

        return n ^ all_bits_set
```
