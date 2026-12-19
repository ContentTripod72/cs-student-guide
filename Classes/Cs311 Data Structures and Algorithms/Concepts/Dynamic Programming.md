---
class: CS 311
stage: 7
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Dynamic programming (DP) solves each subproblem once, stores the answer, and reuses it.

## How it works

It needs two things:
- **Overlapping subproblems:** the same smaller questions come up repeatedly.
- **Optimal substructure:** a best answer is built from best answers to smaller questions.

Steps:
1. Say in one sentence what each table entry means.
2. Write the rule that builds it from smaller entries.
3. Set the base cases.
4. Choose the order: **top-down** (recursion plus a saved table, called memoization) or **bottom-up** (fill the table with loops).

## Example

Plain recursive Fibonacci recomputes the same values and takes exponential time. Storing each value makes fib(n) take O(n) additions.

A classic case is longest common subsequence. For ABCD and ACBD, the length is 3, such as ABD.

## Time and space cost

Usually (number of table entries) x (work per entry).

## When to use it

Use it for counting ways, best cost or value, sequence comparison, and the [Knapsack Problem](Knapsack%20Problem.md).

## Common mistake

Starting to code before you can state exactly what a table entry means. Most DP bugs begin there.

## Related

[Recursion](Recursion.md), [Knapsack Problem](Knapsack%20Problem.md), [Greedy Algorithms](Greedy%20Algorithms.md), [Floyd-Warshall](Floyd-Warshall.md), [Bellman-Ford](Bellman-Ford.md)

---
Previous: [Greedy Algorithms](Greedy%20Algorithms.md) · Next: [Knapsack Problem](Knapsack%20Problem.md)
