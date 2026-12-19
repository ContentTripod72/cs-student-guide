---
class: CS 311
stage: 1
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

An abstract data type (ADT) describes **what** a collection can do, not **how** it does it. A stack is an ADT: it promises push, pop and top. Whether it is built on an array or a linked list is a separate decision.

## How it works

1. List the operations the ADT must support.
2. Pick a data structure that implements those operations.
3. Compare implementations by the cost of the operations you use most.

## Example

A priority queue (ADT) can be implemented three ways. An unsorted array has O(1) insert and O(n) remove-min. A sorted array has O(n) insert and fast removal from the end. A heap has O(log n) for both.

## Time and space cost

An ADT has no cost of its own. Only an implementation does.

## When to use it

Think in ADTs when designing a program, then choose the implementation last. This lets you swap it later without rewriting the code that uses it.

## Common mistake

Mixing up the two levels. "Queue" is an ADT. "Circular array" is one way to build it.

## Related

[Arrays and Vectors](Arrays%20and%20Vectors.md), [Stacks](Stacks.md), [Queues](Queues.md), [Dictionaries and Maps](Dictionaries%20and%20Maps.md), [Priority Queues](Priority%20Queues.md)

---
Next: [Big-O and Complexity Analysis](Big-O%20and%20Complexity%20Analysis.md)
