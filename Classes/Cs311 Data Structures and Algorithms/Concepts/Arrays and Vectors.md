---
class: CS 311
stage: 2
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

An array stores items side by side in memory, so any index can be reached directly. A vector (dynamic array) is an array that grows when it fills up.

## How it works

- **Access:** the address is start + index x item size, so it takes one step.
- **Insert or remove in the middle:** shift everything after it.
- **Grow:** allocate a larger block (often double), copy the items, free the old block.

## Example

Inserting at the front of [5, 8, 9] shifts all three items right before the new one can be placed.

## Time and space cost

| Operation | Time |
|---|---|
| Access by index | O(1) |
| Append to a vector | O(1) amortized |
| Insert or remove in the middle | O(n) |
| Search, unsorted | O(n) |

## When to use it

Make this your default. It is fast to index and scan, and memory-friendly because the items are contiguous.

## Common mistake

Going past the last valid index, which is n-1 and not n. In C++, also avoid keeping a pointer into a vector across an append, because a resize can move the data.

## Related

[Linked Lists](Linked%20Lists.md), [Amortized Analysis](Amortized%20Analysis.md), [Matrices](Matrices.md), [Linear and Binary Search](Linear%20and%20Binary%20Search.md)

---
Previous: [Proving Algorithms Correct](Proving%20Algorithms%20Correct.md) · Next: [Matrices](Matrices.md)
