---
class: CS 311
stage: 4
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A tree is a set of nodes connected from a **root** down to **leaves**, with no cycles. In a binary tree, each node has at most two children. A traversal visits every node once.

## How it works

Vocabulary: the **depth** of a node is its distance from the root. The **height** of a tree is the number of edges on its longest root-to-leaf path.

| Traversal | Order |
|---|---|
| Preorder | node, left, right |
| Inorder | left, node, right |
| Postorder | left, right, node |
| Level order | top to bottom, using a queue |

## Example

Root 4, with left child 2 (children 1, 3) and right child 6 (children 5, 7):
- Preorder: 4 2 1 3 6 5 7
- Inorder: 1 2 3 4 5 6 7
- Postorder: 1 3 2 5 7 6 4
- Level order: 4 2 6 1 3 5 7

## Time and space cost

Every traversal is O(n) time. The depth-first ones use O(height) space for the stack.

## When to use it

Use preorder to copy a tree, inorder to read a search tree in sorted order, postorder to delete a tree or evaluate an expression tree, and level order to go by distance from the root.

## Common mistake

Assuming inorder is always sorted. That is only true for a [binary search tree](Binary%20Search%20Trees.md).

## Related

[Binary Search Trees](Binary%20Search%20Trees.md), [Recursion](Recursion.md), [Depth-First Search](Depth-First%20Search.md), [Breadth-First Search](Breadth-First%20Search.md)

---
Previous: [Hash Tables](Hash%20Tables.md) · Next: [Binary Search Trees](Binary%20Search%20Trees.md)
