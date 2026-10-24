# Modified Binary Search

## Overview

Binary search finds an exact value in a sorted array in $O(\log n)$ by repeatedly discarding the half that cannot contain the target.

The modified pattern generalises this: any problem where you can compare a midpoint to a condition and confidently discard one half admits a binary-search solution — regardless of whether you are searching for an exact value, the closest value, a position in a rotated array, or the smallest answer that satisfies a constraint.

> Core idea: if the search space is ordered and you can tell from the midpoint which half to discard, binary search it.

## Core idea

The template is always the same:

1. Define `left` and `right` to bound the search space.
2. Compute `mid = left + (right - left) // 2`.
3. Decide whether the answer is to the left of, at, or to the right of `mid`.
4. Narrow the window accordingly.
5. Stop when the window closes.

What changes across variations is what the space *contains* (array indices, candidate answer values) and what the *comparison* tests (exact match, feasibility predicate, sorted-half test).

## Variations

### 1. Order-agnostic search

A sorted array might be ascending or descending. Check `arr[left]` vs `arr[right]` once to determine direction, then apply the same template with the comparison flipped for descending input.

### 2. Floor and ceiling

Instead of an exact match, find the largest `value ≤ target` (floor) or smallest `value ≥ target` (ceiling). After the loop ends normally, `right` holds the floor index and `left` holds the ceiling index — the final crossover pins each to the correct side.

### 3. First and last occurrence

Run binary search twice: once biased left (on a match, set `right = mid - 1` to keep searching left) and once biased right (`left = mid + 1`). Two passes, two results.

### 4. Infinite array

When the array size is unknown, double the right boundary starting from 1 until `arr[right] >= key`, then binary search in `[left, right]`. The expansion costs $O(\log i)$ where `i` is the key's index, so the total stays logarithmic.

### 5. Rotated sorted array

A rotated array has exactly one break point. At any midpoint, one of the two halves — `[left, mid]` or `[mid+1, right]` — is always contiguous and sorted. Use the sorted half to decide which side the target is on and discard the other.

### 6. Binary search on the answer

When a feasibility question is monotonic — once the answer is large enough the problem becomes solvable, and it stays solvable for all larger values — binary search over the answer space directly. Define `feasible(mid)` and find the leftmost value where it returns `True`.

## Templates

### Classic binary search (exact match)

```python
left, right = 0, len(arr) - 1
while left <= right:
    mid = left + (right - left) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        left = mid + 1
    else:
        right = mid - 1
return -1
```

### Find-leftmost (ceiling / first satisfying element)

```python
left, right = lo, hi          # inclusive bounds on the answer space
while left < right:           # strict: stop when the window has one element
    mid = left + (right - left) // 2
    if condition(mid):        # mid is a candidate answer
        right = mid           # keep mid and search left for a smaller one
    else:
        left = mid + 1        # mid is ruled out
return left                   # leftmost position where condition is True
```

Use `while left < right` (not `<=`) when `mid` itself can be the final answer. The loop closes on a single-element window and you return `left` outside rather than from inside the loop.

### Binary search on the answer

```python
def feasible(candidate: int) -> bool:
    ...  # True if candidate is a valid answer

left, right = min_answer, max_answer
while left < right:
    mid = left + (right - left) // 2
    if feasible(mid):
        right = mid        # mid works; look for a smaller valid answer
    else:
        left = mid + 1     # mid is too small
return left
```

## Recognize it when

- The input is sorted, rotated-sorted, or a sorted array of unknown size.
- The problem asks for floor, ceiling, first occurrence, or last occurrence.
- A "can we do it with at most X?" question is monotonic in X — once `True`, always `True` as X grows.
- The answer lies on a bounded number line and a linear scan would be $O(n)$ or worse.

## Reach for something else when

- The array is unsorted and sorting would change the problem.
- You need a count of total occurrences (a hash map scan is simpler and two binary-search passes work but add complexity).
- The feasibility function is not monotonic — binary search on the answer only works when there is a clean false→true transition.

## Pitfalls

- `left <= right` vs `left < right`: use `<=` for exact-match (you may return from inside the loop); use `<` for find-leftmost (the loop closes on one element and you return `left` outside).
- Always advance past `mid`: use `left = mid + 1`, not `left = mid`. With `left = mid`, the window never shrinks when `left + 1 == right` and the loop runs forever.
- Ceiling boundary check: after the exact-match loop, `left` is the insertion point. If `left == len(arr)`, no ceiling exists in the array.
- Floor boundary check: after the exact-match loop, `right` is the insertion point. If `right == -1`, no floor exists in the array.
- Rotated-array tie: when `arr[mid] == arr[right]`, you cannot determine which half is sorted — shrink `right` by one and continue.

## Key takeaways

- Binary search works on any ordered search space where one half can be discarded at each step — not just sorted arrays.
- The find-leftmost template (`while left < right`, `right = mid` on success) is more versatile than exact-match and worth memorising as the default form.
- Binary search on the answer converts a hard optimization problem into a series of feasibility checks, often reducing $O(n^2)$ brute force to $O(n \log n)$.

## Problems

See [PROBLEMS.md](./PROBLEMS.md).
