---
class: CS 311
stage: 4
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

An AVL tree is a binary search tree that keeps itself balanced. At every node, the heights of the two subtrees differ by at most 1.

## How it works

1. Insert or delete as in a normal BST.
2. Walk back up, updating heights.
3. If a node's heights differ by 2, rotate:

| Shape of the problem | Fix |
|---|---|
| Left-left | rotate right |
| Right-right | rotate left |
| Left-right | rotate the left child left, then rotate right |
| Right-left | rotate the right child right, then rotate left |

## Example

Insert 30, 20, 10. Node 30 is now left-left heavy. Rotate right, and 20 becomes the root with children 10 and 30.

## Time and space cost

Find, insert and delete are all O(log n), even in the worst case. An insert needs at most one single or double rotation. A delete can need O(log n) of them.

## When to use it

Use it when lookups greatly outnumber changes, since it is more strictly balanced than a red-black tree.

## Common mistake

Using a single rotation on a zig-zag (left-right or right-left) shape. Those need two rotations.

## Related

[Binary Search Trees](Binary%20Search%20Trees.md), [Red-Black Trees](Red-Black%20Trees.md), [2-3 and 2-4 Trees](2-3%20and%202-4%20Trees.md)

---
Previous: [Binary Search Trees](Binary%20Search%20Trees.md) · Next: [Red-Black Trees](Red-Black%20Trees.md)
