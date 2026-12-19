---
class: CS 311
stage: 6
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Kruskal's algorithm builds a minimum spanning tree by adding edges from cheapest to most expensive, skipping any that would form a cycle.

## How it works

1. Sort all edges by weight.
2. For each edge, use [Union-Find](Union-Find.md) to check whether its two ends are already connected.
3. If not, add the edge and merge the two groups.
4. Stop after V - 1 edges.

## Example

Edges A-B 1, B-C 2, A-C 3, C-D 4. Add A-B and B-C. Skip A-C, since A and C are already connected. Add C-D. Total 7.

## Time and space cost

O(E log E), mostly from sorting. This is the same as O(E log V).

## When to use it

Use it on sparse graphs, or when the edges are already sorted.

## Common mistake

Checking only whether both ends have been **seen**. Two seen vertices can still be in separate pieces that need joining.

## Related

[Minimum Spanning Trees](Minimum%20Spanning%20Trees.md), [Prim's Algorithm](Prim%27s%20Algorithm.md), [Union-Find](Union-Find.md), [Greedy Algorithms](Greedy%20Algorithms.md)

---
Previous: [Prim's Algorithm](Prim%27s%20Algorithm.md) · Next: [Shortest Paths](Shortest%20Paths.md)
