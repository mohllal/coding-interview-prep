# Modified Binary Search: Problems

## If I'm in a hurry

| #  | Problem                                                                     | Why this one                                                                  | Difficulty |
|----|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------|------------|
| 01 | [Order-agnostic Binary Search](./01-order-agnostic-binary-search.md)        | Core template: handle ascending and descending input with one check           | Easy       |
| 02 | [Ceiling of a Number](./02-ceiling-of-a-number.md)                          | Find-leftmost variant; shows how the loop exit pins `left` to the answer      | Easy       |
| 04 | [Number Range](./04-number-range.md)                                        | First and last occurrence: run binary search twice with opposite biases       | Medium     |
| 07 | [Bitonic Array Maximum](./07-bitonic-array-maximum.md)                      | Clean find-leftmost on `arr[mid]` vs `arr[mid+1]`; pure template exercise     | Medium     |
| 09 | [Search in Rotated Array](./09-search-in-rotated-array.md)                  | Classic rotated-array search; the sorted-half trick                           | Medium     |

## All problems

| #    | Problem                                                                                      | Variant                                         | Difficulty |
|------|----------------------------------------------------------------------------------------------|-------------------------------------------------|------------|
| 01   | [Order-agnostic Binary Search](./01-order-agnostic-binary-search.md)                         | Ascending or descending sorted array            | Easy       |
| 02   | [Ceiling of a Number](./02-ceiling-of-a-number.md)                                           | Find-leftmost (ceiling)                         | Medium     |
| 02.1 | [Floor of a Number](./02.1-floor-of-a-number.md)                                             | Same loop as ceiling; read `right` not `left`   | Easy       |
| 03   | [Next Letter](./03-next-letter.md)                                                           | Ceiling with circular wrap-around               | Medium     |
| 04   | [Number Range](./04-number-range.md)                                                         | First and last occurrence (two passes)          | Medium     |
| 05   | [Search in a Sorted Infinite Array](./05-search-in-a-sorted-infinite-array.md)               | Expand then binary search                       | Medium     |
| 06   | [Minimum Difference Element](./06-minimum-difference-element.md)                             | Floor and ceiling neighbors; compare both       | Medium     |
| 07   | [Bitonic Array Maximum](./07-bitonic-array-maximum.md)                                       | Find-leftmost on adjacent element comparison    | Medium     |
| 08   | [Search Bitonic Array](./08-search-bitonic-array.md)                                         | Find peak, then binary search each half         | Hard       |
| 09   | [Search in Rotated Array](./09-search-in-rotated-array.md)                                   | Rotated sorted array; sorted-half test          | Medium     |
| 10   | [Rotation Count](./10-rotation-count.md)                                                     | Index of minimum = number of rotations          | Medium     |
| 10.1 | [Rotation Count with Duplicates](./10.1-rotation-count-with-duplicates.md)                   | Same loop; add `right -= 1` for equal case      | Medium     |
