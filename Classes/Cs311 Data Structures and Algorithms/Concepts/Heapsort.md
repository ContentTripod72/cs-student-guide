---
class: CS 311
stage: 5
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Heapsort uses a max-heap to repeatedly move the largest remaining item to the end of the array.

## How it works

1. Build a max-heap from the array, in O(n).
2. Swap the root (the largest) with the last item of the heap.
3. Shrink the heap by one and swap the new root down.
4. Repeat until one item is left.

## Example

The max-heap [9, 5, 4] swaps 9 to the end, giving [4, 5 | 9]. Fix the heap to [5, 4 | 9], then swap again to get [4, 5, 9].

## Time and space cost

O(n log n) worst case, with O(1) extra space when swapping down uses a loop. It is not stable.

## When to use it

Use it when you need both a guaranteed time and almost no extra memory.

## Common mistake

Using a min-heap to sort in ascending order in place. You need a **max**-heap, because the largest item goes to the end first.

## Related

[Heaps](Heaps.md), [Quicksort](Quicksort.md), [Merge Sort](Merge%20Sort.md)

---
Previous: [Quicksort](Quicksort.md) · Next: [Counting, Radix and Bucket Sort](Counting%2C%20Radix%20and%20Bucket%20Sort.md)
