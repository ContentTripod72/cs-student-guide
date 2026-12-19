---
class: CS 311
stage: 6
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

The shortest path problem asks for the lowest-cost route between vertices. The right algorithm depends on the edge weights.

| Situation | Use | Time |
|---|---|---|
| All edges cost the same | [Breadth-First Search](Breadth-First%20Search.md) | O(V + E) |
| No negative weights | Dijkstra | O((V + E) log V) with a binary heap |
| Some negative weights | [Bellman-Ford](Bellman-Ford.md) | O(VE) |
| Every pair of vertices | [Floyd-Warshall](Floyd-Warshall.md) | O(V^3) |

## How it works

All of the weighted methods use **relaxation**: if going through u gives a cheaper route to v, update v's distance.

**Dijkstra's algorithm:**
1. Set the start's distance to 0 and all others to infinity.
2. Take the unfinished vertex with the smallest distance. Its distance is now final.
3. Relax each of its edges.
4. Repeat until every reachable vertex is finished.

To recover the route, store the previous vertex whenever you update a distance.

## Example

Edges A->B 4, A->C 1, C->B 2, B->D 5. From A, finish C (1). This improves B from 4 to 3. Finish B (3), then D (8).

## Time and space cost

See the table above.

## When to use it

Use it for maps, network routing and game movement. The networking use is in [Dijkstra Least-Cost Path](../../Cs436%20Intro%20to%20Networking/Concepts/Dijkstra%20Least-Cost%20Path.md).

## Common mistake

Running Dijkstra with negative edges. It finalizes a vertex too early and can give a wrong answer without any error.

## Related

[Dijkstra Least-Cost Path](../../Cs436%20Intro%20to%20Networking/Concepts/Dijkstra%20Least-Cost%20Path.md), [Bellman-Ford](Bellman-Ford.md), [Floyd-Warshall](Floyd-Warshall.md), [Priority Queues](Priority%20Queues.md), [Heuristic Approaches](Heuristic%20Approaches.md)

---
Previous: [Kruskal's Algorithm](Kruskal%27s%20Algorithm.md) · Next: [Bellman-Ford](Bellman-Ford.md)
