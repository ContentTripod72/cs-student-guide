---
class: CS 311
stage: 6
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Union-find (also called disjoint sets) keeps track of which items are in the same group as groups are merged.

## How it works

Each group is a tree, and its root is the group's name.
- **find(x):** follow parents up to the root.
- **union(x, y):** find both roots and attach one to the other.

Two improvements make it fast:
- **Union by size or rank:** attach the smaller tree under the larger one.
- **Path compression:** during find, point every visited node straight at the root.

## Example

Start with {1}, {2}, {3}. After union(1, 2), find(1) and find(2) give the same root, while find(3) does not.

## Time and space cost

With both improvements, operations are nearly O(1) amortized. The exact bound is the inverse Ackermann function, which is below 5 for any realistic input.

## When to use it

Use it in [Kruskal's Algorithm](Kruskal%27s%20Algorithm.md), for detecting cycles in undirected graphs, and for grouping connected items.

## Common mistake

Joining x and y directly instead of their **roots**. Also, it cannot undo a merge.

## Related

[Kruskal's Algorithm](Kruskal%27s%20Algorithm.md), [Amortized Analysis](Amortized%20Analysis.md), [Relations](Relations.md)

---
Previous: [Strongly Connected Components](Strongly%20Connected%20Components.md) · Next: [Minimum Spanning Trees](Minimum%20Spanning%20Trees.md)
