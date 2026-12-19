---
class: CS 311
stage: 4
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A binary heap is a **complete** binary tree (filled level by level, left to right) where every parent comes before its children. In a min-heap, every parent is less than or equal to its children, so the minimum is at the root.

## How it works

It is stored in an array with no pointers. For index i, starting at 0:
- parent: (i - 1) / 2, rounded down
- children: 2i + 1 and 2i + 2

Operations:
- **Insert:** add at the end, then swap up while it is smaller than its parent.
- **Remove min:** move the last item to the root, then swap down with the smaller child.
- **Build:** swap down from the last parent back to the root.

## Example

Insert 2 into the min-heap [3, 5, 9]. It starts at index 3, swaps with 5, then swaps with 3. The result is [2, 3, 9, 5].

## Time and space cost

| Operation | Time |
|---|---|
| Look at the min | O(1) |
| Insert, remove min | O(log n) |
| Build from n items | O(n) |
| Find any other item | O(n) |

## When to use it

Use one whenever you repeatedly need the smallest or largest item.

## Common mistake

Expecting a heap to be sorted. Only the root is guaranteed. Also, in remove-min, swap with the **smaller** child, or the heap rule breaks.

## Related

[Priority Queues](Priority%20Queues.md), [Heapsort](Heapsort.md), [Huffman Coding](Huffman%20Coding.md), [Trees and Tree Traversal](Trees%20and%20Tree%20Traversal.md)

---
Previous: [2-3 and 2-4 Trees](2-3%20and%202-4%20Trees.md) · Next: [Priority Queues](Priority%20Queues.md)
