---
class: CS 311
stage: 4
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

These are balanced search trees whose nodes can hold more than one key. A 2-3 tree node has 2 or 3 children (1 or 2 keys). A 2-4 tree node has 2 to 4 children (1 to 3 keys). All leaves are at the same depth.

## How it works

1. Search down to the correct leaf and add the key there.
2. If the node has too many keys, split it and move a middle key up to the parent.
3. Repeat upward. If the root splits, the tree gets one level taller.

## Example

2-3 tree: insert 10, 20, 30. The node would hold three keys, which is too many. Split it: 20 moves up to become the root, with 10 and 30 as children.

## Time and space cost

Find, insert and delete are O(log n) worst case.

## When to use it

Learn these to understand [Red-Black Trees](Red-Black%20Trees.md) and [B-Trees](../../Cs443%20Fundamentals%20of%20Database%20Systems/Concepts/B-Trees.md), which use the same idea with much larger nodes suited to disks.

## Common mistake

Growing the tree downward. These trees grow **upward**, from splits at the root, which is why all leaves stay level.

## Related

[Red-Black Trees](Red-Black%20Trees.md), [B-Trees](../../Cs443%20Fundamentals%20of%20Database%20Systems/Concepts/B-Trees.md), [B+ Trees](../../Cs443%20Fundamentals%20of%20Database%20Systems/Concepts/B%2B%20Trees.md), [AVL Trees](AVL%20Trees.md)

---
Previous: [Red-Black Trees](Red-Black%20Trees.md) · Next: [Heaps](Heaps.md)
