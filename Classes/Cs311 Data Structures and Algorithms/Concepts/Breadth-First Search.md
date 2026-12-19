---
class: CS 311
stage: 6
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Breadth-first search (BFS) explores a graph in rings: first the start, then everything 1 edge away, then 2 edges away, and so on.

## How it works

1. Put the start in a queue and mark it visited.
2. Remove the front vertex.
3. Add each unvisited neighbor to the queue, marking it visited **as you add it**.
4. Repeat until the queue is empty.

## Example

Edges A-B, A-C, B-D, C-D. BFS from A visits A, B, C, D, with distances 0, 1, 1, 2.

## Time and space cost

O(V + E) time with adjacency lists, and O(V) space.

## When to use it

Use it for the shortest path when every edge counts the same, for connected parts of a graph, and for level-by-level exploration.

## Common mistake

Marking a vertex when it leaves the queue instead of when it enters. The same vertex then gets queued many times. Also, do not use it for weighted shortest paths.

## Related

[Queues](Queues.md), [Depth-First Search](Depth-First%20Search.md), [Shortest Paths](Shortest%20Paths.md), [Graph Representation](Graph%20Representation.md)

---
Previous: [Graph Representation](Graph%20Representation.md) · Next: [Depth-First Search](Depth-First%20Search.md)
