---
class: CS 311
stage: 1
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

These complete the picture that Big-O starts.
- **Big-O:** grows no faster than this (upper bound).
- **Big-Omega:** grows at least this fast (lower bound).
- **Big-Theta:** both at once, so the bound is tight.

## How it works

1. Find an upper bound (O).
2. Find a lower bound (Omega).
3. If they match, state the result as Theta.

## Example

Take 3n^2 + 5n. It is O(n^2) and Omega(n^2), so it is Theta(n^2). It is also O(n^3), which is true but not tight.

## Time and space cost

Not applicable. These are notations for describing cost.

## When to use it

Use Theta when you know the exact growth rate. Use Omega to say no method can beat a limit, as in the [Sorting Lower Bound](Sorting%20Lower%20Bound.md).

## Common mistake

Reading "O(n^2)" as "exactly n^2". Strictly, it only says "at most".

## Related

[Big-O and Complexity Analysis](Big-O%20and%20Complexity%20Analysis.md), [Sorting Lower Bound](Sorting%20Lower%20Bound.md)

---
Previous: [Big-O and Complexity Analysis](Big-O%20and%20Complexity%20Analysis.md) · Next: [Recursion](Recursion.md)
