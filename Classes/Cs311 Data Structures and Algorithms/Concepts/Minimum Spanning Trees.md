---
class: CS 311
stage: 6
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A minimum spanning tree (MST) connects every vertex of a weighted, undirected, connected graph with the smallest total edge weight and no cycles.

## How it works

An MST always has exactly V - 1 edges. Both standard algorithms are greedy and rely on the **cut property**: split the vertices into two groups, and a cheapest edge crossing between them is safe to use.

| | [Prim's Algorithm](Prim%27s%20Algorithm.md) | [Kruskal's Algorithm](Kruskal%27s%20Algorithm.md) |
|---|---|---|
| Grows | one tree from a start vertex | many pieces that merge |
| Key structure | [priority queue](Priority%20Queues.md) | [Union-Find](Union-Find.md) |
| Often suits | dense graphs | sparse graphs |

## Example

Edges A-B 1, B-C 2, A-C 3, C-D 4. The MST is A-B, B-C, C-D, with total weight 7.

## Time and space cost

O(E log V) with the usual versions of either algorithm.

## When to use it

Use it to connect things at the lowest total cost, such as cable, pipe or road networks.

## Common mistake

Confusing it with shortest paths. An MST makes the **total** weight small. The path between two particular vertices inside it may not be the shortest.

## Related

[Prim's Algorithm](Prim%27s%20Algorithm.md), [Kruskal's Algorithm](Kruskal%27s%20Algorithm.md), [Shortest Paths](Shortest%20Paths.md), [Greedy Algorithms](Greedy%20Algorithms.md)

---
Previous: [Union-Find](Union-Find.md) · Next: [Prim's Algorithm](Prim%27s%20Algorithm.md)
