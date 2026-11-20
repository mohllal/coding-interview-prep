# Pattern: Bitwise XOR

## Overview

XOR is a bitwise operation that returns 1 when the two bits differ and 0 when they are equal. Its algebraic properties make it a powerful tool for problems involving pairs, missing numbers, and bit manipulation — often replacing a hash set with O(1) extra space.

## XOR properties

| Property          | Rule                        | Meaning                         |
|-------------------|-----------------------------|---------------------------------|
| Self-cancellation | `a ^ a = 0`                 | Identical values cancel out     |
| Identity          | `a ^ 0 = a`                 | Zero leaves a value unchanged   |
| Commutativity     | `a ^ b = b ^ a`             | Order doesn't matter            |
| Associativity     | `(a^b)^c = a^(b^c)`         | Grouping doesn't matter         |
| Self-inverse      | `a ^ b ^ b = a`             | XOR-ing a value twice undoes it |
| Bit toggling      | `1 ^ 1 = 0` and `0 ^ 1 = 1` | XORing a bit with 1 flips it    |

The self-cancellation and self-inverse properties are the core of most XOR tricks: if every value appears an even number of times, XOR-ing everything together gives 0, and any value appearing an odd number of times "survives".

## Core idea

XOR the entire input (or a combined input + reference sequence). Paired values cancel. Unpaired values remain.

```plaintext
[1, 4, 2, 1, 3, 2, 3]

XOR everything:
1 ^ 4 ^ 2 ^ 1 ^ 3 ^ 2 ^ 3
= (1^1) ^ (2^2) ^ (3^3) ^ 4
=  0    ^  0    ^  0    ^ 4
= 4
```

## Common use cases

- Find the single unpaired number: XOR all elements — pairs cancel, the lone value survives.
- Find two unpaired numbers: XOR all elements to get `a ^ b`, use the rightmost set bit to split into two groups, XOR each group separately.
- Find a missing number in a range: XOR the range `1..n` with all array elements — duplicates cancel, the missing number survives.
- Bit complement: mask with `2^(bit_length) - 1` via XOR to flip all bits.
- In-place bit flips: XOR each element with 1 to toggle between 0 and 1 without a conditional.

## Template

```python
result = 0
for x in nums:
    result ^= x
# result now holds the XOR of all unpaired values
```

## Recognize it when

- Every element appears twice (or an even number of times) except for one or two outliers.
- The problem asks to find the missing or unique element in $O(n)$ time and $O(1)$ extra space.
- A hash set or sorting would obviously work, but constant space is required.
- The problem involves toggling, flipping, or complementing bits.

## Pitfalls

- Two surviving values: XOR-ing all elements gives `a ^ b`, not the two values directly. Need a second pass using a distinguishing bit.
- Complement mask: the number of bits in the input must be known to build the right mask (`2^b - 1`). Handle the edge case `n = 0` separately since `0` has no bits.
- XOR is not addition: `a ^ b` does not equal `a + b` — don't confuse them in counting or arithmetic contexts.

## Problems

See [PROBLEMS.md](./PROBLEMS.md) for the full list, including a short set to revise when time is tight.
