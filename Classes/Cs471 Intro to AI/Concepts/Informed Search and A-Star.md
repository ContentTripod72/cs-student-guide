---
class: CS 471
unit: 2
scope: catalog
tags: [cs, concept]
---
Class: [Cs 471 Intro to AI](../Cs%20471%20Intro%20to%20AI.md)

Search guided by a heuristic, an estimate of the remaining cost to the goal. Greedy best-first search uses only the estimate. A* adds the cost so far to the estimate.

## Search for
- A* search algorithm
- admissible heuristic
- consistent heuristic
- greedy best-first search
- Manhattan distance heuristic

## Easy to mix up
Admissible means the estimate never goes above the true cost. Consistent is a stronger condition, needed for A* to be optimal in graph search without reopening states.

## Related
[Uninformed Search](Uninformed%20Search.md), [Heuristic Approaches](../../Cs311%20Data%20Structures%20and%20Algorithms/Concepts/Heuristic%20Approaches.md), [Dijkstra Least-Cost Path](../../Cs436%20Intro%20to%20Networking/Concepts/Dijkstra%20Least-Cost%20Path.md)
