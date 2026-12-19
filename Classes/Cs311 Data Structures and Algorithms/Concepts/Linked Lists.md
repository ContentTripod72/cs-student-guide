---
class: CS 311
stage: 2
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A linked list is a chain of nodes. Each node holds a value and a pointer to the next node. The list keeps a pointer to the first node, the head.

## How it works

- **Insert after a node:** point the new node to the next node, then point the current node to the new one.
- **Remove after a node:** point the current node past the removed one, then free the removed node.
- **Find:** walk from the head.

## Example

To insert 7 into 5 -> 9 after 5: set 7's next to 9, then set 5's next to 7. The result is 5 -> 7 -> 9.

## Time and space cost

| Operation | Time |
|---|---|
| Insert or remove at the head | O(1) |
| Insert after a node you already hold | O(1) |
| Find, or reach position k | O(n) |

## When to use it

Use one when you insert and remove often at positions you already hold, and rarely need an index.

## Common mistake

Reversing the order of the two insert steps, which loses the rest of the list. Always test the empty list, one node, and changes at the head and tail.

## Related

[Doubly and Circular Linked Lists](Doubly%20and%20Circular%20Linked%20Lists.md), [Arrays and Vectors](Arrays%20and%20Vectors.md), [Stacks](Stacks.md), [Queues](Queues.md)

---
Previous: [Matrices](Matrices.md) · Next: [Doubly and Circular Linked Lists](Doubly%20and%20Circular%20Linked%20Lists.md)
