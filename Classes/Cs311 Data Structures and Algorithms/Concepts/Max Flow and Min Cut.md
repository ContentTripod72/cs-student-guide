---
class: CS 311
stage: 6
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Max flow asks how much can be pushed from a source to a sink through a network where each edge has a limited capacity.

## How it works

**Ford-Fulkerson method:**
1. Find any path from source to sink with room left.
2. Push as much as its tightest edge allows.
3. Update the **residual graph**: lower the room going forward and add the same amount going backward, so a later path can undo it.
4. Repeat until no path is left.

The **max-flow min-cut theorem** says the largest flow equals the smallest total capacity you could cut to separate source from sink.

## Example

S->A 3, S->B 2, A->T 2, B->T 3, A->B 1. Push 2 along S-A-T, 2 along S-B-T and 1 along S-A-B-T. The total is 5. Cutting both edges out of S also costs 5, which proves it is the maximum.

## Time and space cost

With whole-number capacities, Ford-Fulkerson is O(E x max flow). Choosing paths with BFS (Edmonds-Karp) gives O(V E^2).

## When to use it

Use it for network capacity, and for matching problems such as assigning workers to jobs.

## Common mistake

Leaving out the backward edges. Without them, an early bad choice cannot be undone, and the result can be too small.

## Related

[Breadth-First Search](Breadth-First%20Search.md), [Graph Representation](Graph%20Representation.md)

---
Previous: [Floyd-Warshall](Floyd-Warshall.md) · Next: [Problem-Solving Strategies](Problem-Solving%20Strategies.md)
