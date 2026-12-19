---
class: CS 311
stage: 7
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Branch and bound searches for the **best** solution, and skips any branch that cannot beat the best one found so far.

## How it works

1. **Branch:** split the choices into smaller cases.
2. **Bound:** compute an optimistic estimate of the best result in that case.
3. **Prune:** if even the optimistic estimate is no better than the current best, drop the case.
4. Continue until no cases are left.

## Example

In the 0/1 [Knapsack Problem](Knapsack%20Problem.md), the fractional version gives an optimistic bound. If the best total so far is 18 and a branch's bound is 16, skip that branch.

## Time and space cost

Exponential in the worst case. A tight bound can make it practical.

## When to use it

Use it when you need the exact best answer to a hard optimization problem of moderate size.

## Common mistake

Using a bound that is not truly optimistic. It can throw away the best answer.

## Related

[Backtracking](Backtracking.md), [Knapsack Problem](Knapsack%20Problem.md), [Heuristic Approaches](Heuristic%20Approaches.md)

---
Previous: [Backtracking](Backtracking.md) · Next: [Randomized Algorithms](Randomized%20Algorithms.md)
