---
class: CS 311
stage: 6
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Bellman-Ford finds shortest paths from one start vertex, even when some edges are negative. It also detects negative cycles.

## How it works

1. Set the start's distance to 0 and all others to infinity.
2. Relax **every** edge. Repeat this V - 1 times.
3. Go through the edges once more. If any distance still improves, a negative cycle can be reached from the start.

V - 1 rounds are enough because a shortest path with no cycle uses at most V - 1 edges.

## Example

Edges A->B 4, A->C 5, C->B -3. The direct route to B costs 4, but going through C costs 5 - 3 = 2. Bellman-Ford finds 2.

## Time and space cost

O(VE) time and O(V) space.

## When to use it

Use it when weights can be negative, or to detect a negative cycle. Otherwise Dijkstra is faster.

## Common mistake

Reporting distances when a negative cycle is reachable. Going around it again always lowers the cost, so no shortest path exists for the vertices it can reach.

## Related

[Shortest Paths](Shortest%20Paths.md), [Floyd-Warshall](Floyd-Warshall.md), [Dynamic Programming](Dynamic%20Programming.md)

---
Previous: [Shortest Paths](Shortest%20Paths.md) · Next: [Floyd-Warshall](Floyd-Warshall.md)
