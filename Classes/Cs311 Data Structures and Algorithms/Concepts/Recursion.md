---
class: CS 311
stage: 1
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A recursive function solves a problem by calling itself on a smaller version of the same problem.

## How it works

Every correct recursion has two parts:
1. **Base case:** an input small enough to answer directly.
2. **Recursive case:** make the problem smaller, call yourself, and combine the result.

Each call waits on the call stack until the calls it made return.

## Example

factorial(4) = 4 x factorial(3) = 4 x 3 x factorial(2) = 4 x 3 x 2 x factorial(1). The base case returns 1, and the stack unwinds to give 24.

## Time and space cost

Time is usually the number of calls times the work per call. Space includes the deepest chain of waiting calls: O(n) for factorial.

## When to use it

Use it when the data or problem is naturally self-similar: trees, graphs, divide and conquer, backtracking. Use a loop when the recursion is only a simple countdown.

## Common mistake

A missing base case, or a recursive call that does not get closer to it. Either one overflows the stack.

## Related

[Recurrences and the Master Theorem](Recurrences%20and%20the%20Master%20Theorem.md), [Divide and Conquer](Divide%20and%20Conquer.md), [Trees and Tree Traversal](Trees%20and%20Tree%20Traversal.md), [Backtracking](Backtracking.md)

---
Previous: [Big-Omega and Big-Theta](Big-Omega%20and%20Big-Theta.md) · Next: [Recurrences and the Master Theorem](Recurrences%20and%20the%20Master%20Theorem.md)
