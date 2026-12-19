---
class: CS 311
stage: 6
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A graph is a set of **vertices** joined by **edges**. Edges can be directed or undirected, and weighted or unweighted. V is the number of vertices and E is the number of edges.

## How it works

- **Adjacency list:** each vertex keeps a list of its neighbors.
- **Adjacency matrix:** a V x V grid, where entry (u, v) says whether the edge exists or gives its weight.

## Example

Undirected edges A-B and A-C. The list is A: B, C; B: A; C: A. The matrix is a 3 x 3 grid with four entries set, because each undirected edge appears twice.

## Time and space cost

| | Adjacency list | Adjacency matrix |
|---|---|---|
| Space | O(V + E) | O(V^2) |
| Is there an edge u-v? | O(degree of u) | O(1) |
| Visit all neighbors of u | O(degree of u) | O(V) |

## When to use it

Use a list for **sparse** graphs (few edges), which covers most real ones. Use a matrix for dense graphs or constant edge checks.

## Common mistake

Adding an undirected edge in only one direction.

## Related

[Breadth-First Search](Breadth-First%20Search.md), [Depth-First Search](Depth-First%20Search.md), [Matrices](Matrices.md), [Relations](Relations.md)

---
Previous: [Relations](Relations.md) · Next: [Breadth-First Search](Breadth-First%20Search.md)
