---
class: CS 311
stage: 2
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A deque (double-ended queue, pronounced "deck") allows adding and removing at **both** ends.

## How it works

Build it on a circular array or a doubly linked list. It can act as a stack (use one end) or a queue (use opposite ends).

## Example

Start empty. Push back 1, push back 2, push front 0. The deque is 0, 1, 2. Pop back removes 2.

## Time and space cost

Adding or removing at either end is O(1) (amortized with a resizing array).

## When to use it

Use one for sliding-window problems and for work that can arrive at either end.

## Common mistake

Using a singly linked list. Removing from the back is O(n), because you cannot step backward to the previous node.

## Related

[Queues](Queues.md), [Stacks](Stacks.md), [Doubly and Circular Linked Lists](Doubly%20and%20Circular%20Linked%20Lists.md)

---
Previous: [Queues](Queues.md) · Next: [Linear and Binary Search](Linear%20and%20Binary%20Search.md)
