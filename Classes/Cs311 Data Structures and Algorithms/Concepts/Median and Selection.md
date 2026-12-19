---
class: CS 311
stage: 5
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

The selection problem asks for the k-th smallest item, such as the median, without sorting the whole list.

## How it works

**Quickselect:**
1. Partition around a pivot, as in quicksort.
2. If the pivot lands in position k, return it.
3. Otherwise, continue in **only** the side that contains position k.

**Median of medians** chooses a guaranteed good pivot by taking the median of groups of 5, which makes the worst case linear.

## Example

Find the 3rd smallest of [7, 2, 9, 4, 5]. Pivot 5 has two smaller items, so it is in 3rd place. The answer is 5 after one partition.

## Time and space cost

| Method | Average | Worst |
|---|---|---|
| Sort first | O(n log n) | O(n log n) |
| Quickselect | O(n) | O(n^2) |
| Median of medians | O(n) | O(n) |

## When to use it

Use quickselect for medians, percentiles and top-k questions.

## Common mistake

Recursing into both sides. That turns it back into quicksort and loses the linear time.

## Related

[Quicksort](Quicksort.md), [Divide and Conquer](Divide%20and%20Conquer.md), [Randomized Algorithms](Randomized%20Algorithms.md), [Heaps](Heaps.md)

---
Previous: [Sorting Lower Bound](Sorting%20Lower%20Bound.md) · Next: [Relations](Relations.md)
