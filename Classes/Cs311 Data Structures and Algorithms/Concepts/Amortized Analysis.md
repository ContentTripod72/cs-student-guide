---
class: CS 311
stage: 1
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Amortized analysis finds the average cost per operation over a whole sequence, when an occasional operation is expensive but most are cheap.

## How it works

1. Take any sequence of n operations.
2. Bound the **total** cost of the sequence.
3. Divide by n.

## Example

A dynamic array doubles its capacity when full. Appending n items causes copies of sizes 1, 2, 4, and so on, which total less than 2n. Total work is O(n), so each append costs O(1) amortized, even though one append can cost O(n).

## Time and space cost

It describes cost over a sequence. It does not promise that every single operation is fast.

## When to use it

Use it for dynamic arrays, hash table resizing, and [Union-Find](Union-Find.md).

## Common mistake

Confusing it with average case. Average case assumes something about random input. Amortized cost is guaranteed for any sequence of operations.

## Related

[Arrays and Vectors](Arrays%20and%20Vectors.md), [Hash Tables](Hash%20Tables.md), [Union-Find](Union-Find.md)

---
Previous: [Recurrences and the Master Theorem](Recurrences%20and%20the%20Master%20Theorem.md) · Next: [Proving Algorithms Correct](Proving%20Algorithms%20Correct.md)
