---
class: CS 311
stage: 7
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

An approximation algorithm runs quickly and comes with a **proof** of how far its answer can be from the best one.

## How it works

The **approximation ratio** measures this. A 2-approximation for a minimization problem never costs more than twice the best possible.

## Example

Vertex cover: choose as few vertices as possible so that every edge touches one.
1. Pick any uncovered edge.
2. Add **both** of its ends.
3. Repeat until every edge is covered.

Any solution must contain at least one end of each picked edge, so this uses at most twice the minimum.

## Time and space cost

Polynomial time. The example above is O(V + E).

## When to use it

Use one for NP-hard optimization problems when you need speed and a guarantee.

## Common mistake

Calling any fast method an approximation algorithm. Without a proven ratio, it is a [heuristic](Heuristic%20Approaches.md).

## Related

[P, NP and NP-Completeness](P%2C%20NP%20and%20NP-Completeness.md), [Heuristic Approaches](Heuristic%20Approaches.md), [Greedy Algorithms](Greedy%20Algorithms.md)

---
Previous: [Heuristic Approaches](Heuristic%20Approaches.md) · Next: [P, NP and NP-Completeness](P%2C%20NP%20and%20NP-Completeness.md)
