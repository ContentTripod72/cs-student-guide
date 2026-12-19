---
class: CS 311
stage: 2
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A queue is first in, first out (FIFO). Items leave in the order they arrived, like a checkout line.

## How it works

- **enqueue:** add at the back
- **dequeue:** remove from the front

A good array version is **circular**: front and back move forward and wrap around with (index + 1) mod capacity.

## Example

Capacity 4, back at index 3. The next enqueue goes to (3 + 1) mod 4 = index 0, if that slot is free.

## Time and space cost

Enqueue and dequeue are O(1) with a circular array or a linked list that has a tail pointer.

## When to use it

Use one for scheduling, buffering, and [Breadth-First Search](Breadth-First%20Search.md).

## Common mistake

Dequeuing by shifting every item of a plain array, which makes it O(n). In a circular array, also decide how to tell full from empty, for example by storing a count.

## Related

[Stacks](Stacks.md), [Deques](Deques.md), [Priority Queues](Priority%20Queues.md), [Breadth-First Search](Breadth-First%20Search.md)

---
Previous: [Stacks](Stacks.md) · Next: [Deques](Deques.md)
