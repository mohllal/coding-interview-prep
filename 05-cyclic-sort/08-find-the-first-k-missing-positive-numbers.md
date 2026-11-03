---
title: Find the First K Missing Positive Numbers
difficulty: Easy
leetcode_title: Kth Missing Positive Number
leetcode: https://leetcode.com/problems/kth-missing-positive-number/
tags:
  - Array
  - Binary Search
---

# Find the First K Missing Positive Numbers

## Problem description

Given an unsorted array `nums` (which can contain duplicates and negative numbers) and an integer `k`, return the first `k` missing positive numbers.

## Examples

**Example 1:**

```plaintext
Input: nums = [3, -1, 4, 5, 5], k = 3
Output: [1, 2, 6]
Explanation: The smallest missing positive numbers are 1, 2 and 6.
```

**Example 2:**

```plaintext
Input: nums = [2, 3, 4], k = 3
Output: [1, 5, 6]
Explanation: The smallest missing positive numbers are 1, 5 and 6.
```

**Example 3:**

```plaintext
Input: nums = [-2, -3, 4], k = 2
Output: [1, 2]
Explanation: The smallest missing positive numbers are 1 and 2.
```

## Constraints

- `n == len(nums)`
- `1 <= k`
- `nums` may contain duplicates and negative values

## Hints

<details>
<summary>Hint 1</summary>

Start with the placement pass from the first-missing-positive problem, but do not stop at the first gap.

</details>

<details>
<summary>Hint 2</summary>

After the array runs out you may still need more numbers. Those continue past `n`, but you must skip any that are already present as out-of-range values — so remember what those were.

</details>

## Solution

### Intuition

After cyclic-sorting values `1..n` into their home indices, every index `i` where `nums[i] != i + 1` indicates that `i + 1` is missing.

That gives us missing numbers within `1..n`. If we still need more, the remaining missing positives must be `> n`. To avoid returning a number that actually exists in the array (e.g. `n + 1` might be present), we track the “extra” values we saw after placement using a set.

### Algorithm

Three distinct phases:

1. **Placement**: cyclic-sort values in `1..n` to their home index (`x → x - 1`). Skip out-of-range values (negatives, zeros, values > n) — they have no home. Also skip duplicates trying to land on a slot already occupied by the same value.
2. **Scan within `1..n`**: any index `i` where `nums[i] != i + 1` means `i + 1` never arrived — it's missing. Collect any out-of-range values (`> n`) found sitting in those wrong slots into an `extras` set; those could appear as candidates later and must be skipped.
3. **Extend beyond `n`**: if we still need more missing numbers, count upward from `n + 1`, skipping anything in `extras`.

Why `extras` only tracks values `> n`: after placement, a slot's displaced value is either a duplicate (already counted elsewhere) or a value that was never placeable. Duplicates ≤ n can't appear as candidates since we only count upward from `n + 1`. Only values `> n` can collide.

### Complexity analysis

- Time: $O(n + k)$ — $O(n)$ for placement and scan, plus up to $O(k)$ to extend beyond `n`.
- Space: $O(n)$ — `extras` set, plus the output list.

```python
from typing import List


class Solution:
    def first_k_missing_positive(self, nums: List[int], k: int) -> List[int]:
        n = len(nums)
        i = 0

        # Phase 1: place every in-range value at its home index
        while i < n:
            correct_idx = nums[i] - 1
            if 1 <= nums[i] <= n and nums[i] != nums[correct_idx]:
                nums[i], nums[correct_idx] = nums[correct_idx], nums[i]
            else:
                i += 1  # out-of-range, duplicate, or already home — move on

        # Phase 2: every mismatch within 1..n marks a missing number
        missing = []
        extras = set()

        for i in range(n):
            if nums[i] != i + 1:
                missing.append(i + 1)
                if nums[i] > n:             # only values > n can collide with future candidates
                    extras.add(nums[i])

                if len(missing) == k:
                    return missing

        # Phase 3: remaining missing positives are beyond n — skip any already in the array
        candidate = n + 1
        while len(missing) < k:
            if candidate not in extras:
                missing.append(candidate)
            candidate += 1

        return missing
```

---

## Variation: sorted array

When the input is already sorted, no cyclic sort is needed. We walk a `candidate` counter (starting at 1) alongside an index into `arr`. If `arr[i] == candidate`, the number exists — advance `i`. Otherwise `candidate` is missing — collect it.

Phases 2 and 3 from the unsorted solution merge into one loop: the same pass naturally continues past the end of the array without needing an `extras` set, because the array is already in order and we're reading from it directly.

```python
from typing import List


def first_k_missing_sorted(arr: List[int], k: int) -> List[int]:
    missing = []
    candidate = 1
    i = 0

    while len(missing) < k:
        if i < len(arr) and arr[i] == candidate:
            i += 1          # candidate exists in arr — not missing
        else:
            missing.append(candidate)   # candidate is absent — it's missing

        candidate += 1

    return missing
```
