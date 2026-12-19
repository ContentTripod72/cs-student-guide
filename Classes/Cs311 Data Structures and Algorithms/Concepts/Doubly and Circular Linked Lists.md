---
class: CS 311
stage: 2
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

- **Doubly linked:** each node points to both the next and previous node.
- **Circular:** the last node points back to the first.

## How it works

To remove a node from a doubly linked list:
1. Set the previous node's next to the following node.
2. Set the following node's previous to the previous node.
3. Free the node.

Placeholder **sentinel** nodes at the ends remove most of the special cases.

## Example

In 3 <-> 5 <-> 8, removing 5 makes 3's next point to 8 and 8's previous point to 3.

## Time and space cost

| Operation | Time |
|---|---|
| Insert or remove at either end | O(1) |
| Remove a node you already hold | O(1) |
| Find | O(n) |

Doubly linked lists use one extra pointer per node.

## When to use it

Use doubly linked for deques, undo history and LRU caches. Use circular for anything that takes turns repeatedly.

## Common mistake

Updating only one of the two directions. In a circular list, testing for null never ends, so stop when you return to the start.

## Related

[Linked Lists](Linked%20Lists.md), [Deques](Deques.md)

---
Previous: [Linked Lists](Linked%20Lists.md) · Next: [Stacks](Stacks.md)
