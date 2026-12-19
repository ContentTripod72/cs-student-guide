---
class: CS 311
stage: 7
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A heuristic is a practical rule that usually gives a good answer quickly, without a general guarantee that it is the best.

## How it works

Common types:
- **Greedy rules:** take the nearest or cheapest next option.
- **Local search:** start with any solution and keep making small improvements.
- **Guided search:** use an estimate of the remaining cost to decide what to explore first.

**A\*** is guided search for shortest paths. It explores by (cost so far) + (estimated cost left).

## Example

On a map, straight-line distance works as an A* estimate because no road can be shorter. When the estimate never overshoots the true cost, A* (tree search) still finds the best route.

## Time and space cost

It varies. Heuristics trade certainty for speed.

## When to use it

Use one when the exact method is too slow, as with large routing or scheduling problems.

## Common mistake

Presenting the result as optimal. Local search can also get stuck at a **local** best that is not the overall best.

## Related

[Local Search](../../Cs471%20Intro%20to%20AI/Concepts/Local%20Search.md), [Shortest Paths](Shortest%20Paths.md), [Approximation Algorithms](Approximation%20Algorithms.md), [P, NP and NP-Completeness](P%2C%20NP%20and%20NP-Completeness.md)

---
Previous: [String Matching](String%20Matching.md) · Next: [Approximation Algorithms](Approximation%20Algorithms.md)
