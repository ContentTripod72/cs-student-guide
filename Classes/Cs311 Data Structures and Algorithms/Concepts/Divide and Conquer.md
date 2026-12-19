---
class: CS 311
stage: 7
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Divide and conquer breaks a problem into smaller **independent** copies of itself, solves each one, and combines the answers.

## How it works

1. **Divide** the input into parts.
2. **Conquer** each part recursively.
3. **Combine** the results.

## Example

To find the maximum of a list, find the maximum of each half and take the larger. It works, but is still O(n), so dividing does not always save time.

## Time and space cost

Write the recurrence and use the [master theorem](Recurrences%20and%20the%20Master%20Theorem.md).

## When to use it

Use it when parts are independent and combining is cheap. [Merge Sort](Merge%20Sort.md), [Quicksort](Quicksort.md) and binary search all follow this pattern.

## Common mistake

Using it when subproblems overlap. The same work is then repeated many times, and [Dynamic Programming](Dynamic%20Programming.md) is the better fit.

## Related

[Recursion](Recursion.md), [Recurrences and the Master Theorem](Recurrences%20and%20the%20Master%20Theorem.md), [Merge Sort](Merge%20Sort.md), [Linear and Binary Search](Linear%20and%20Binary%20Search.md), [Dynamic Programming](Dynamic%20Programming.md)

---
Previous: [Problem-Solving Strategies](Problem-Solving%20Strategies.md) · Next: [Greedy Algorithms](Greedy%20Algorithms.md)
