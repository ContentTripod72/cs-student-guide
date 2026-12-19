---
class: CS 311
stage: 5
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Quicksort picks a **pivot**, moves smaller items to its left and larger items to its right, then sorts each side.

## How it works

1. Choose a pivot, ideally at random.
2. Partition: after this step, the pivot is in its final position.
3. Recursively sort the left and right parts.

## Example

[7, 2, 9, 4, 5] with pivot 5. After partitioning, 2 and 4 are left of 5, and 7 and 9 are right of it. The value 5 never moves again.

## Time and space cost

| Case | Time |
|---|---|
| Best, average | O(n log n) |
| Worst | O(n^2) |

It sorts in place, using O(log n) stack space on average. The usual version is not stable.

## When to use it

Use it for general sorting of arrays in memory. It is often faster in practice than merge sort because it uses the cache well.

## Common mistake

Always picking the first or last item as the pivot. On already-sorted input, that gives the O(n^2) worst case.

## Related

[Merge Sort](Merge%20Sort.md), [Median and Selection](Median%20and%20Selection.md), [Randomized Algorithms](Randomized%20Algorithms.md), [Divide and Conquer](Divide%20and%20Conquer.md)

---
Previous: [Merge Sort](Merge%20Sort.md) · Next: [Heapsort](Heapsort.md)
