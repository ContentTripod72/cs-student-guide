---
class: CS 311
stage: 6
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

In a directed graph, a strongly connected component (SCC) is a largest possible group of vertices that can all reach each other.

## How it works

**Kosaraju's algorithm:**
1. Run DFS on the graph and record the order in which vertices finish.
2. Reverse every edge.
3. Run DFS on the reversed graph, starting from the vertex that finished **last** and working backward.
4. Each tree found in step 3 is one SCC.

Tarjan's algorithm does the same job with a single DFS.

## Example

Edges A->B, B->C, C->A, C->D. The components are {A, B, C} and {D}. D is alone because it cannot get back.

## Time and space cost

O(V + E).

## When to use it

Use it to find groups of pages that link to each other, or circular dependencies. Shrinking each SCC to one vertex always leaves a graph with no cycles.

## Common mistake

Using plain connectivity. In a directed graph, reaching B from A does not mean you can get back.

## Related

[Depth-First Search](Depth-First%20Search.md), [Topological Sort](Topological%20Sort.md), [Graph Representation](Graph%20Representation.md)

---
Previous: [Topological Sort](Topological%20Sort.md) · Next: [Union-Find](Union-Find.md)
