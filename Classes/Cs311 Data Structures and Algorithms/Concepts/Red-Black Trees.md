---
class: CS 311
stage: 4
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A red-black tree is a self-balancing binary search tree that colors each node red or black and uses the colors to limit its height.

## How it works

The rules:
1. Every node is red or black.
2. The root is black.
3. Empty (null) children count as black.
4. A red node cannot have a red child.
5. Every path from a node down to a null child has the same number of black nodes.

New nodes start red. If that puts two reds in a row, fix it by recoloring (when the uncle is red) or rotating (when the uncle is black).

## Example

Insert 10, 20, 30. Node 10 is black and 20 is red. Adding red 30 under red 20 breaks rule 4, and the uncle is null (black). Rotate left and recolor: 20 becomes the black root with red children 10 and 30.

## Time and space cost

Find, insert and delete are O(log n) worst case. The height is at most 2 log2(n + 1).

## When to use it

It is the common choice for ordered maps. C++ std::map is usually built this way. It changes faster than an AVL tree but can be slightly taller.

## Common mistake

Trying to memorize every case. Learn it through [2-3 and 2-4 Trees](2-3%20and%202-4%20Trees.md): a black node together with its red children acts as one 2-4 tree node.

## Related

[AVL Trees](AVL%20Trees.md), [2-3 and 2-4 Trees](2-3%20and%202-4%20Trees.md), [Binary Search Trees](Binary%20Search%20Trees.md)

---
Previous: [AVL Trees](AVL%20Trees.md) · Next: [2-3 and 2-4 Trees](2-3%20and%202-4%20Trees.md)
