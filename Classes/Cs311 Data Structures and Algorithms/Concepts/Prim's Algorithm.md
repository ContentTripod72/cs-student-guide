---
class: CS 311
stage: 6
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Prim's algorithm builds a minimum spanning tree by growing one tree outward, always adding the cheapest edge that reaches a new vertex.

## How it works

1. Start from any vertex.
2. Put its edges in a min priority queue.
3. Take the cheapest edge. If it leads to a vertex already in the tree, skip it.
4. Otherwise, add the vertex and put its edges in the queue.
5. Stop when every vertex is in the tree.

## Example

Edges A-B 1, B-C 2, A-C 3, C-D 4. From A, add B (1), then C (2), skip A-C (3), then add D (4). Total 7.

## Time and space cost

O(E log V) with a binary heap, or O(V^2) with a simple array, which suits dense graphs.

## When to use it

Use it on dense graphs, or when you want to grow from a particular vertex.

## Common mistake

Using the total distance from the start as the priority. That is Dijkstra's algorithm. Prim uses only the weight of the **one edge** being added.

## Related

[Minimum Spanning Trees](Minimum%20Spanning%20Trees.md), [Kruskal's Algorithm](Kruskal%27s%20Algorithm.md), [Priority Queues](Priority%20Queues.md)

---
Previous: [Minimum Spanning Trees](Minimum%20Spanning%20Trees.md) · Next: [Kruskal's Algorithm](Kruskal%27s%20Algorithm.md)
