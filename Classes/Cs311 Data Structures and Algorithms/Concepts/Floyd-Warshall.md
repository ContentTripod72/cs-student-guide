---
class: CS 311
stage: 6
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Floyd-Warshall finds the shortest distance between **every pair** of vertices using three nested loops.

## How it works

1. Start with a matrix of direct edge weights, 0 on the diagonal, and infinity where there is no edge.
2. For each vertex k, and for every pair (i, j), check whether going through k is shorter:

   dist(i, j) = min(dist(i, j), dist(i, k) + dist(k, j))

After step k, the matrix holds the best routes that pass only through the first k vertices.

## Example

A->B 3 and B->C 2, with no direct A->C edge. When k = B, the distance A to C drops from infinity to 5.

## Time and space cost

O(V^3) time and O(V^2) space.

## When to use it

Use it on small, dense graphs when you need all pairs. Negative edges are fine, but negative cycles are not. A negative number on the diagonal reveals one.

## Common mistake

Putting k in an inner loop. The intermediate vertex k **must** be the outermost loop.

## Related

[Shortest Paths](Shortest%20Paths.md), [Bellman-Ford](Bellman-Ford.md), [Dynamic Programming](Dynamic%20Programming.md), [Matrices](Matrices.md)

---
Previous: [Bellman-Ford](Bellman-Ford.md) · Next: [Max Flow and Min Cut](Max%20Flow%20and%20Min%20Cut.md)
