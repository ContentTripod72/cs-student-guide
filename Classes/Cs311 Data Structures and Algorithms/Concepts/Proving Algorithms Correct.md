---
class: CS 311
stage: 1
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A correctness proof shows an algorithm gives the right answer on every valid input, not just the ones you tested.

## How it works

For loops, use a **loop invariant**, a statement that stays true on every pass:
1. **Start:** it is true before the first pass.
2. **Maintain:** if true before a pass, it is true after it.
3. **End:** when the loop stops, it gives you the answer.

For recursion, use induction: prove the base case, then assume smaller inputs work and show the current one does.

## Example

Insertion sort invariant: before pass i, the first i items are in sorted order. Each pass inserts the next item in its place. When the loop ends, all n items are sorted.

## Time and space cost

Not applicable. This is a reasoning tool.

## When to use it

Use it most with greedy algorithms, where a convincing idea is often wrong.

## Common mistake

Treating passing tests as a proof. Tests can show a bug exists, but not that none do.

## Related

[Recursion](Recursion.md), [Greedy Algorithms](Greedy%20Algorithms.md), [Selection, Insertion and Bubble Sort](Selection%2C%20Insertion%20and%20Bubble%20Sort.md)

---
Previous: [Amortized Analysis](Amortized%20Analysis.md) · Next: [Arrays and Vectors](Arrays%20and%20Vectors.md)
