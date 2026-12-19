---
class: CS 311
stage: 7
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

You have a bag with a weight limit and items with weights and values. Choose items to get the most value without going over the limit.

## How it works

In the **0/1** version, each item is taken whole or left behind. Solve it with dynamic programming:

Let best(i, w) be the most value using the first i items with limit w. For item i, take the larger of:
- skip it: best(i-1, w)
- take it, if it fits: value + best(i-1, w - weight)

In the **fractional** version you can take part of an item, and greedy by value per pound is optimal.

## Example

Limit 10. Item A weighs 6 and is worth 12. Items B and C each weigh 5 and are worth 9. Greedy by value per pound takes A first and stops at 12. The best choice is B + C, worth 18.

## Time and space cost

0/1 version: O(nW) for n items and limit W. This is **pseudo-polynomial**, since it depends on the size of the number W, not just the number of items.

## When to use it

Use it as a model for budgets, cargo loading and choosing projects.

## Common mistake

Using greedy on the 0/1 version. With a one-row table, also loop the limit from **high to low**, or an item can be used more than once.

## Related

[Dynamic Programming](Dynamic%20Programming.md), [Greedy Algorithms](Greedy%20Algorithms.md), [Branch and Bound](Branch%20and%20Bound.md), [P, NP and NP-Completeness](P%2C%20NP%20and%20NP-Completeness.md)

---
Previous: [Dynamic Programming](Dynamic%20Programming.md) · Next: [Backtracking](Backtracking.md)
