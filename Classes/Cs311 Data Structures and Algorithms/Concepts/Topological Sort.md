---
class: CS 311
stage: 6
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A topological sort lines up the vertices of a directed graph so that every edge points forward. It is an order in which every requirement comes before whatever needs it.

## How it works

**Kahn's algorithm:**
1. Count the incoming edges of every vertex.
2. Put every vertex with a count of 0 in a queue.
3. Remove one, add it to the order, and lower the count of each vertex it points to.
4. Queue any vertex whose count reaches 0.

**DFS version:** run DFS and reverse the order in which vertices finish.

## Example

Course plan: CS 111 -> CS 211 -> CS 311. That order is the only valid one here. Graphs with more freedom can have several.

## Time and space cost

O(V + E).

## When to use it

Use it for course prerequisites, build systems and task scheduling.

## Common mistake

Running it on a graph with a cycle, where no valid order exists. With Kahn's algorithm, you can detect this: fewer than V vertices come out.

## Related

[Depth-First Search](Depth-First%20Search.md), [Queues](Queues.md), [Strongly Connected Components](Strongly%20Connected%20Components.md)

---
Previous: [Depth-First Search](Depth-First%20Search.md) · Next: [Strongly Connected Components](Strongly%20Connected%20Components.md)
