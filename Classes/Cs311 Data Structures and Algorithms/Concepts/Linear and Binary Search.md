---
class: CS 311
stage: 3
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

- **Linear search** checks items one at a time. It works on any list.
- **Binary search** halves a **sorted** array each step.

## How it works

Binary search:
1. Set low and high to the ends of the array.
2. Look at the middle item.
3. If it matches, stop. If the target is larger, search the right half. If smaller, search the left half.
4. If low passes high, the target is not there.

## Example

Find 23 in [2, 5, 8, 12, 16, 23, 38]. The middle is 12, so go right. The middle of [16, 23, 38] is 23. Found in 2 checks.

## Time and space cost

| Search | Time | Needs |
|---|---|---|
| Linear | O(n) | nothing |
| Binary | O(log n) | sorted data with O(1) indexing |

## When to use it

Use binary search on sorted data you search many times. For one search on unsorted data, linear is better, because sorting first costs more.

## Common mistake

Off-by-one errors. After checking the middle, move to mid + 1 or mid - 1, or the loop may never end. Do not use it on a linked list, where reaching the middle is O(n).

## Related

[Arrays and Vectors](Arrays%20and%20Vectors.md), [Divide and Conquer](Divide%20and%20Conquer.md), [Binary Search Trees](Binary%20Search%20Trees.md)

---
Previous: [Deques](Deques.md) · Next: [Dictionaries and Maps](Dictionaries%20and%20Maps.md)
