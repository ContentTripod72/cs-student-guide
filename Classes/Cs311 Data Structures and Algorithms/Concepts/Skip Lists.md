---
class: CS 311
stage: 4
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A skip list is a sorted linked list with extra "express lanes" above it that let a search skip over many items.

## How it works

1. The bottom level holds every item in order.
2. Each item is also promoted to the next level up with a fixed chance, often 1/2.
3. To search, start at the top. Move right while the next key is not past the target, then drop down a level.

## Example

Bottom: 1 3 4 7 9. Upper: 1 4 9. To find 7, move from 1 to 4 on top, see that 9 is too far, drop down, and step to 7.

## Time and space cost

| Operation | Expected | Worst |
|---|---|---|
| Find, insert, delete | O(log n) | O(n) |

Expected space is O(n).

## When to use it

Use one as a simpler alternative to a balanced tree when you need sorted order.

## Common mistake

Thinking bad input causes the worst case. It comes from unlucky coin flips, not from the order of the keys.

## Related

[Linked Lists](Linked%20Lists.md), [Randomized Algorithms](Randomized%20Algorithms.md), [Dictionaries and Maps](Dictionaries%20and%20Maps.md)

---
Previous: [Tries](Tries.md) · Next: [Selection, Insertion and Bubble Sort](Selection%2C%20Insertion%20and%20Bubble%20Sort.md)
