---
title: Next Letter
difficulty: Easy
leetcode_title: Find Smallest Letter Greater Than Target
leetcode: https://leetcode.com/problems/find-smallest-letter-greater-than-target/
tags:
  - Array
  - Binary Search
---

# Next Letter

## Problem description

Given an array of lowercase letters sorted in ascending order and a target letter, find the smallest letter in the array that is strictly greater than the target. The array is considered circular: if every letter in the array is less than or equal to the target, return the first letter.

## Examples

**Example 1:**

```plaintext
Input: letters = ['a', 'c', 'f', 'h'], target = 'f'
Output: 'h'
Explanation: 'h' is the smallest letter strictly greater than 'f'.
```

**Example 2:**

```plaintext
Input: letters = ['a', 'c', 'f', 'h'], target = 'b'
Output: 'c'
Explanation: 'c' is the smallest letter strictly greater than 'b'.
```

**Example 3:**

```plaintext
Input: letters = ['a', 'c', 'f', 'h'], target = 'h'
Output: 'a'
Explanation: 'h' >= every letter, so wrap around and return 'a'.
```

**Example 4:**

```plaintext
Input: letters = ['a', 'c', 'f', 'h'], target = 'm'
Output: 'a'
Explanation: 'm' > every letter, so wrap around and return 'a'.
```

## Constraints

- `2 <= letters.length <= 10^4`
- `letters[i]` is a lowercase English letter.
- `letters` is sorted in non-decreasing order and contains at least two distinct characters.

## Hints

<details>
<summary>Hint 1</summary>

This is a ceiling search, but strictly greater than (not greater-than-or-equal). How does that change the comparison in the binary search loop?

</details>

<details>
<summary>Hint 2</summary>

After the loop, `left` is the index of the next letter — but `left` might equal `len(letters)`, meaning no letter in the array is strictly greater than the target. Handle that with a modulo to wrap around.

</details>

## Solution

### Intuition

This is the ceiling problem with two small changes:

1. The search is for strictly greater than (`>` not `>=`), so an exact match does not count — treat it the same as "target is too big, look further right."
2. The result wraps: if `left` lands past the end of the array, return `letters[0]`.

```plaintext
letters = ['a', 'c', 'f', 'h'], target = 'f'

left=0 right=3  mid=1  letters[1]='c' <= 'f'  →  left=2
left=2 right=3  mid=2  letters[2]='f' <= 'f'  →  left=3  (equal: still go right)
left=3 right=3  mid=3  letters[3]='h' > 'f'   →  right=2

loop ends: left=3  →  letters[3] = 'h'  ✓
```

```plaintext
letters = ['a', 'c', 'f', 'h'], target = 'h'

left=0 right=3  mid=1  'c' <= 'h'  →  left=2
left=2 right=3  mid=2  'f' <= 'h'  →  left=3
left=3 right=3  mid=3  'h' <= 'h'  →  left=4

loop ends: left=4  →  4 % 4 = 0  →  letters[0] = 'a'  ✓
```

### Algorithm

1. Run binary search: if `letters[mid] <= target`, go right (`left = mid + 1`); otherwise go left (`right = mid - 1`).
2. After the loop, `left` is the index of the first letter strictly greater than target.
3. Return `letters[left % len(letters)]` to handle the wrap-around.

### Complexity analysis

- Time complexity: $O(\log n)$ — the window halves each iteration.
- Space complexity: $O(1)$ — only the two pointers.

```python
from typing import List


class Solution:
    def next_letter(self, letters: List[str], target: str) -> str:
        left, right = 0, len(letters) - 1

        while left <= right:
            mid = left + (right - left) // 2
            if letters[mid] <= target:
                left = mid + 1
            else:
                right = mid - 1

        # left % len wraps around when every letter is <= target
        return letters[left % len(letters)]
```
