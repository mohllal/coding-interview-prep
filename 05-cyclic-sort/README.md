# Pattern: Cyclic Sort

## Overview

Cyclic Sort is an in-place array technique for problems where values fall in a known range.

## Core idea

While scanning index `i`, keep swapping `nums[i]` into its correct position until the current index is resolved. Because the values are a permutation of a known range, every value has exactly one home index, so "correct position" is something you can compute rather than search for.

### Why does this work?

Each swap moves at least one value into its final position, its home index. That means the number of misplaced values strictly decreases, so the process must finish in a linear number of swaps.

Once placement is done, the remaining mismatches directly tell you the answer:

- **Missing**: an index `i` where the expected value never arrived — `nums[i] != i + 1`.
- **Duplicate or corrupt**: a value sitting in a position that doesn't match its home.

```plaintext
nums = [3, 1, 5, 4, 2]   (values 1..5, home of x is index x-1)

i=0: nums[0]=3, home=2, nums[2]=5 → different → swap
     [5, 1, 3, 4, 2]   still at i=0

i=0: nums[0]=5, home=4, nums[4]=2 → different → swap
     [2, 1, 3, 4, 5]   still at i=0

i=0: nums[0]=2, home=1, nums[1]=1 → different → swap
     [1, 2, 3, 4, 5]   still at i=0

i=0: nums[0]=1, home=0 → already in place → advance
i=1: nums[1]=2, home=1 → already in place → advance
i=2: nums[2]=3, home=2 → already in place → advance
i=3: nums[3]=4, home=3 → already in place → advance
i=4: nums[4]=5, home=4 → already in place → advance

Result: [1, 2, 3, 4, 5] — sorted. Now scan for mismatches.
```

## Variations

### 1. Find what's missing

After sorting, scan for the first index where `nums[i] != i + 1`. That's the missing value.

```plaintext
[3, 4, -1, 1]  →  sort  →  [1, -1, 3, 4]
                              ↑
                            i=1: nums[1]=-1 ≠ 2 → missing is 2
```

### 2. Find duplicates

After sorting, scan for the first index where `nums[i] != i + 1`. The value sitting there is the duplicate — it occupied someone else's slot during placement.

```plaintext
[3, 1, 3, 4, 2]  →  sort  →  [1, 2, 3, 4, 3]
                                          ↑
                             i=4: nums[4]=3 ≠ 5 → 3 is the duplicate
```

### 3. Out-of-range values

Some arrays contain values outside `1..n` (negatives, values > n). These have no home index — skip them during placement rather than trying to place them.

```plaintext
nums = [3, -1, 5, 4]   only 3 and 4 have valid homes in 1..4

i=0: nums[0]=3 → home=2, swap → [5, -1, 3, 4] → still at i=0
i=0: nums[0]=5 → out of range → advance
i=1: nums[1]=-1 → out of range → advance
...
After sort: [-1, 5, 3, 4]   nums[0] ≠ 1, nums[1] ≠ 2 → 1 and 2 are missing
```

### 4. First missing positive (ignore everything ≤ 0 or > n)

Even when the array is polluted with negatives or huge values, place only `1..n` values. After sorting, the first index where `nums[i] != i + 1` gives the answer.

```plaintext
[7, 8, 9, 11, 12]  →  all out of range → no swaps happen
nums[0] ≠ 1 → first missing positive is 1

[1, 2, 0]  →  place 1 and 2  →  [1, 2, 0]
nums[2]=0 ≠ 3 → first missing positive is 3
```

## Template

```python
i = 0
while i < n:
    correct_idx = f(nums[i])  # x-1 or x depending on the range

    if nums[i] is placeable and nums[i] != nums[correct_idx]:
        swap(nums[i], nums[correct_idx])
    else:
        i += 1
```

## Recognize it when

- The values and the indices are drawn from the same set. Once a value can be mapped to a position arithmetically, the array becomes its own hash table: constant-time lookup with no memory allocated for it. Phrasings like "a permutation of `1..n`" or "`n + 1` integers in the range `1..n`" are announcing exactly this.
- A hash set would obviously solve it, but you are held to $O(1)$ extra space. The bijection is what lets the input replace the set you were about to allocate.
- Sorting would solve it, and you need to beat $O(n \log n)$ without leaving the array. A general sort cannot exploit the value range; this placement scan can, which is why it reaches linear time.
- The question is about what is missing, duplicated, or out of place — a positional question rather than a comparative one. After placement, the answer is read off the indices instead of being computed.

## Pitfalls

- Don't increment `i` after swapping: you need to re-check the new value at `i`.
- Watch the bounds: in `0..n` problems, ignore `n`. It is valid as a value but not as an index.
- Ignoring invalid values: some variants contain negative or very large values that have no home index.

## Problems

See [PROBLEMS.md](./PROBLEMS.md) for the full list, including a short set to revise when time is tight.
