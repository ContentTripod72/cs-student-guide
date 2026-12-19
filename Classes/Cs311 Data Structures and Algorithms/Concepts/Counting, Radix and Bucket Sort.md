---
class: CS 311
stage: 5
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

These sorts avoid comparing items with each other. They use the values themselves to decide positions, so they can beat O(n log n) on suitable data.

## How it works

- **Counting:** count how often each value appears, then use the counts to place items.
- **Radix:** sort by the last digit, then the next, using a **stable** sort each time.
- **Bucket:** spread items into ranges, sort each bucket, then join them.

## Example

Radix sort on 170, 45, 75, 90:
- By ones: 170, 90, 45, 75
- By tens: 45, 170, 75, 90
- By hundreds: 45, 75, 90, 170

## Time and space cost

| Sort | Time | Meaning |
|---|---|---|
| Counting | O(n + k) | k = range of values |
| Radix | O(d(n + b)) | d = digits, b = base |
| Bucket | O(n) average, O(n^2) worst | average needs evenly spread values |

## When to use it

Use them for integers in a small range, or fixed-length keys such as ZIP codes.

## Common mistake

Counting sort on a huge range. Sorting 10 numbers that go up to 1 billion would need a billion counters.

## Related

[Sorting Lower Bound](Sorting%20Lower%20Bound.md), [Hash Tables](Hash%20Tables.md), [Merge Sort](Merge%20Sort.md)

---
Previous: [Heapsort](Heapsort.md) · Next: [Sorting Lower Bound](Sorting%20Lower%20Bound.md)
