---
class: CS 311
stage: 1
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A recurrence writes a recursive algorithm's running time in terms of itself. The master theorem solves a common type of recurrence without a long proof.

## How it works

Write the time as T(n) = a T(n/b) + O(n^d), where
- a = number of recursive calls
- n/b = size of each subproblem (a constant b > 1)
- n^d = work done outside the calls

Then compare a with b^d:
| Case | Result |
|---|---|
| a < b^d | O(n^d) |
| a = b^d | O(n^d log n) |
| a > b^d | O(n^(log_b a)) |

## Example

Merge sort makes 2 calls on halves and does linear merging: T(n) = 2T(n/2) + O(n). Here a = 2, b = 2, d = 1, so a = b^d and the result is O(n log n).

Binary search is T(n) = T(n/2) + O(1). Here a = 1, b = 2, d = 0, so the result is O(log n).

## Time and space cost

Not applicable. This is an analysis tool.

## When to use it

Use it for divide-and-conquer algorithms with equal-sized subproblems. For other shapes, draw the recursion tree and add up the work on each level.

## Common mistake

Using it on T(n) = T(n-1) + O(n). The problem shrinks by subtraction, not division, so the theorem does not apply. Expand it instead to get O(n^2).

## Related

[Recursion](Recursion.md), [Divide and Conquer](Divide%20and%20Conquer.md), [Merge Sort](Merge%20Sort.md), [Big-O and Complexity Analysis](Big-O%20and%20Complexity%20Analysis.md)

---
Previous: [Recursion](Recursion.md) · Next: [Amortized Analysis](Amortized%20Analysis.md)
