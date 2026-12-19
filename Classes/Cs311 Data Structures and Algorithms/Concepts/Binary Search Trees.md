---
class: CS 311
stage: 4
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A binary search tree (BST) is a binary tree where, for every node, all keys in the left subtree are smaller and all keys in the right subtree are larger.

## How it works

- **Find:** start at the root and go left or right by comparing keys.
- **Insert:** search for the key, and attach it where the search falls off the tree.
- **Delete**, three cases:
  1. No children: remove it.
  2. One child: replace it with that child.
  3. Two children: copy in the smallest key from the right subtree (the inorder successor), then delete that node.

## Example

Insert 5, 3, 8, 4. The root is 5, 3 goes left, 8 goes right, and 4 goes to the right of 3.

## Time and space cost

| Operation | Balanced | Worst |
|---|---|---|
| Find, insert, delete | O(log n) | O(n) |

## When to use it

Use it to learn the idea. In real use, choose a balanced version, such as [AVL Trees](AVL%20Trees.md) or [Red-Black Trees](Red-Black%20Trees.md).

## Common mistake

Inserting already-sorted keys. The tree becomes a straight line, as slow as a linked list. Another mistake is checking validity only against the direct children instead of the whole subtree.

## Related

[Trees and Tree Traversal](Trees%20and%20Tree%20Traversal.md), [AVL Trees](AVL%20Trees.md), [Red-Black Trees](Red-Black%20Trees.md), [Linear and Binary Search](Linear%20and%20Binary%20Search.md)

---
Previous: [Trees and Tree Traversal](Trees%20and%20Tree%20Traversal.md) · Next: [AVL Trees](AVL%20Trees.md)
