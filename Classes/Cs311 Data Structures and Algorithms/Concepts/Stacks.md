---
class: CS 311
stage: 2
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A stack is last in, first out (LIFO). The newest item is the first one removed, like a stack of plates.

## How it works

- **push:** add to the top
- **pop:** remove the top
- **top:** look at the top

Build it on a vector (the top is the end) or a linked list (the top is the head).

## Example

Evaluate the postfix expression `3 4 + 2 *`. Push 3 and 4. On `+`, pop both and push 7. Push 2. On `*`, pop both and push 14. The answer is 14.

## Time and space cost

All three operations are O(1) (amortized when built on a vector).

## When to use it

Use one for matching brackets, evaluating expressions, undo, backtracking, and replacing recursion with a loop.

## Common mistake

Popping an empty stack. In postfix, also watch the order: the **first** value popped is the **right** operand, which matters for - and /.

## Related

[Queues](Queues.md), [Recursion](Recursion.md), [Depth-First Search](Depth-First%20Search.md)

---
Previous: [Doubly and Circular Linked Lists](Doubly%20and%20Circular%20Linked%20Lists.md) · Next: [Queues](Queues.md)
