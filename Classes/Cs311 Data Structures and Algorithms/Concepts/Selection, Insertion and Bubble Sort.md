---
class: CS 311
stage: 5
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

These are three simple sorts that compare items with nested loops.

## How it works

- **Selection:** find the smallest remaining item and swap it into the next position.
- **Insertion:** take the next item and slide it left into its place among the sorted items.
- **Bubble:** swap neighbors that are out of order, and repeat until a pass makes no swaps.

## Example

Insertion sort on [5, 2, 4]: insert 2 to get [2, 5, 4], then insert 4 to get [2, 4, 5].

## Time and space cost

| Sort | Best | Worst | Stable |
|---|---|---|---|
| Selection | O(n^2) | O(n^2) | no (usual version) |
| Insertion | O(n) | O(n^2) | yes |
| Bubble, with early stop | O(n) | O(n^2) | yes |

All use O(1) extra space. **Stable** means equal items keep their original order.

## When to use it

Use insertion sort for small or nearly sorted lists. Many fast library sorts switch to it for small pieces.

## Common mistake

Saying all three behave the same. Selection sort does the full O(n^2) comparisons even on sorted input.

## Related

[Merge Sort](Merge%20Sort.md), [Quicksort](Quicksort.md), [Proving Algorithms Correct](Proving%20Algorithms%20Correct.md)

---
Previous: [Skip Lists](Skip%20Lists.md) · Next: [Merge Sort](Merge%20Sort.md)
