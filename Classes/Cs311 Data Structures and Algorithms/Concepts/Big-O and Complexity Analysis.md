---
class: CS 311
stage: 1
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Complexity analysis measures how the work an algorithm does grows as the input size n grows. Big-O gives an **upper bound** on that growth, ignoring constant factors and smaller terms.

## How it works

1. Decide what n means (number of items, vertices, digits).
2. Count the basic steps as a function of n.
3. Keep only the fastest-growing term and drop its constant.

Quick rules:
- Steps one after another: add them, then keep the larger.
- A loop inside a loop: multiply them.
- Halving the problem each step: O(log n).

Growth from slowest to fastest: O(1), O(log n), O(n), O(n log n), O(n^2), O(n^3), O(2^n), O(n!).

## Example

A double loop where the inner loop runs 1, 2, ..., n times does n(n+1)/2 steps. That is n^2/2 + n/2, so it is O(n^2).

## Time and space cost

Analyze space the same way: count the extra memory used, including the recursion stack.

## When to use it

Use it to compare algorithms before writing code, and to predict whether a solution will survive large inputs.

## Common mistake

Treating Big-O as the same thing as worst case. Best, average and worst case describe **which input** you analyze. Big-O describes **how you bound** the growth for that input.

## Related

[Big-Omega and Big-Theta](Big-Omega%20and%20Big-Theta.md), [Recurrences and the Master Theorem](Recurrences%20and%20the%20Master%20Theorem.md), [Amortized Analysis](Amortized%20Analysis.md), [P, NP and NP-Completeness](P%2C%20NP%20and%20NP-Completeness.md)

---
Previous: [Abstract Data Types](Abstract%20Data%20Types.md) · Next: [Big-Omega and Big-Theta](Big-Omega%20and%20Big-Theta.md)
