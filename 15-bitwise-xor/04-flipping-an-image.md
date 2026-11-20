---
title: Flipping an Image
difficulty: Easy
leetcode_title: Flipping an Image
leetcode: https://leetcode.com/problems/flipping-an-image/
tags:
  - Array
  - Bit Manipulation
  - Matrix
---

# Flipping an Image

## Problem description

Given an `n x n` binary matrix `image`, flip the image **horizontally**, then **invert** it.

- **Flip horizontally**: reverse each row. `[1, 1, 0]` becomes `[0, 1, 1]`.
- **Invert**: replace each `0` with `1` and each `1` with `0`. `[0, 1, 1]` becomes `[1, 0, 0]`.

Return the resulting matrix.

## Examples

**Example 1:**

```plaintext
Input:  image = [[1,1,0],[1,1,1],[0,1,1]]
Output:          [[1,0,0],[0,0,0],[0,0,1]]

Row 0: [1,1,0] → flip → [0,1,1] → invert → [1,0,0]
Row 1: [1,1,1] → flip → [1,1,1] → invert → [0,0,0]
Row 2: [0,1,1] → flip → [1,1,0] → invert → [0,0,1]
```

**Example 2:**

```plaintext
Input:  image = [[1,1,0,0],[1,0,0,1],[0,1,1,1],[1,0,1,0]]
Output:          [[1,1,0,0],[0,1,1,0],[0,0,0,1],[1,0,1,0]]
```

## Constraints

- `n == image.length == image[i].length`
- `1 <= n <= 20`
- `image[i][j]` is either `0` or `1`.

## Hints

<details>
<summary>Hint 1</summary>

The two operations — flip then invert — can be combined. When you swap two mirrored elements, if they are equal (both 0 or both 1), invert both after swapping. If they are different, swapping them already produces the flipped result, and inverting would just undo it. What does XOR with 1 do to a bit?

</details>

<details>
<summary>Hint 2</summary>

For a row of even length every element is part of a symmetric pair. For odd length the middle element has no partner — it only needs to be inverted, not swapped.

</details>

<details>
<summary>Hint 3</summary>

Work in-place: use two pointers (`l`, `r`) walking inward from both ends of each row. When `image[l] == image[r]`, XOR both with 1. When they differ, swapping them already achieves the flip; inverting would revert it — so leave them as is (or swap without XOR). Handle the middle element if `n` is odd by XOR-ing it with 1.

</details>
