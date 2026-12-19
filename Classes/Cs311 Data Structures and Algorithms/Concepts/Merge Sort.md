---
class: CS 311
stage: 5
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Merge sort splits the list in half, sorts each half recursively, and merges the two sorted halves.

## How it works

1. If the list has 0 or 1 items, it is already sorted.
2. Split it in half and sort each half.
3. Merge: compare the front items of the halves, take the smaller, and repeat.

## Example

[5, 2, 4, 1] splits into [5, 2] and [4, 1]. These sort to [2, 5] and [1, 4]. Merging takes 1, 2, 4, 5.

## Time and space cost

O(n log n) in the best, average and worst case. It needs O(n) extra space for arrays. It is stable.

## When to use it

Use it when you need a guaranteed time or stability, for linked lists, and for data too large for memory.

## Common mistake

Forgetting to copy what is left in one half after the other runs out. To keep it stable, take from the left half when items are equal.

## Related

[Divide and Conquer](Divide%20and%20Conquer.md), [Recurrences and the Master Theorem](Recurrences%20and%20the%20Master%20Theorem.md), [Quicksort](Quicksort.md), [Sorting Lower Bound](Sorting%20Lower%20Bound.md)

---
Previous: [Selection, Insertion and Bubble Sort](Selection%2C%20Insertion%20and%20Bubble%20Sort.md) · Next: [Quicksort](Quicksort.md)
