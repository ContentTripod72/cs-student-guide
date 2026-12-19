---
class: CS 311
stage: 7
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Backtracking builds a solution one choice at a time and undoes a choice as soon as it cannot lead to a valid answer.

## How it works

1. If the solution is complete, record it.
2. For each possible next choice:
   - skip it if it breaks a rule (this is **pruning**)
   - make the choice
   - continue recursively
   - **undo** the choice

## Example

4-Queens: place 4 queens on a 4 x 4 board so that none attack each other. Go row by row, and back up when a row has no safe square. There are 2 solutions.

Generating every string from a set of characters uses the same pattern.

## Time and space cost

Usually exponential or factorial in the worst case. Good pruning helps a lot in practice but does not normally change the worst case.

## When to use it

Use it for Sudoku, puzzles, permutations, subsets and scheduling with strict rules.

## Common mistake

Forgetting to undo a choice before trying the next one.

## Related

[Recursion](Recursion.md), [Depth-First Search](Depth-First%20Search.md), [Branch and Bound](Branch%20and%20Bound.md)

---
Previous: [Knapsack Problem](Knapsack%20Problem.md) · Next: [Branch and Bound](Branch%20and%20Bound.md)
