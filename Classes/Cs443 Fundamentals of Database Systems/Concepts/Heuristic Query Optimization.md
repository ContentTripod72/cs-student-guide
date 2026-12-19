---
class: CS 443
unit: 4
scope: class
tags: [cs, concept]
---
Class: [Cs 443 Fundamentals of Database Systems](../Cs%20443%20Fundamentals%20of%20Database%20Systems.md)

Rewriting a query tree so it runs cheaper: push selects down, combine a Cartesian product and its select into a join, push projections down, and apply the most restrictive select first.

## Search for
- query optimization heuristics
- cost-based optimizer
- join order

## Easy to mix up
Heuristics use general rules. Cost-based optimizers estimate using statistics about the data.

## Related
[Query Trees](Query%20Trees.md), [Relational Algebra](Relational%20Algebra.md), [Query Execution Plans](Query%20Execution%20Plans.md)
