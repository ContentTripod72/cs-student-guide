---
class: CS 311
stage: 6
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Depth-first search (DFS) follows one path as far as it can, then backs up and tries the next branch.

## How it works

1. Mark the current vertex visited.
2. For each unvisited neighbor, run DFS on it.
3. When no neighbors are left, return to the previous vertex.

Recursion uses the call stack. You can use your own stack instead. If the graph has separate parts, start a new DFS from each unvisited vertex.

## Example

Edges A-B, A-C, B-D, C-D. DFS from A, taking neighbors alphabetically, visits A, B, D, C.

## Time and space cost

O(V + E) time with adjacency lists, and O(V) space.

## When to use it

Use it for finding cycles, [Topological Sort](Topological%20Sort.md), [Strongly Connected Components](Strongly%20Connected%20Components.md), and exploring every option in [Backtracking](Backtracking.md).

## Common mistake

Expecting DFS to find the shortest path. It finds **a** path, not the shortest one. On very deep graphs, the recursive version can also overflow the stack.

## Related

[Stacks](Stacks.md), [Recursion](Recursion.md), [Breadth-First Search](Breadth-First%20Search.md), [Topological Sort](Topological%20Sort.md)

---
Previous: [Breadth-First Search](Breadth-First%20Search.md) · Next: [Topological Sort](Topological%20Sort.md)
