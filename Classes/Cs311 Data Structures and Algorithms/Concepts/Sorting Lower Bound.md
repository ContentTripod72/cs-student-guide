---
class: CS 311
stage: 5
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Any sort that works only by comparing items needs at least on the order of n log n comparisons in the worst case. No clever comparison sort can do better.

## How it works

1. n distinct items can be in n! different orders.
2. Each comparison has two outcomes, so a sort is a binary **decision tree**.
3. The tree needs at least n! leaves, so its height is at least log2(n!).
4. log2(n!) grows like n log n.

## Example

3 items have 3! = 6 orders. Two comparisons can separate only 4 cases, so at least 3 are needed.

## Time and space cost

The bound is Omega(n log n). Merge sort and heapsort reach it, so they are optimal comparison sorts up to constant factors.

## When to use it

Use it to know when to stop looking for a faster comparison sort.

## Common mistake

Applying it to [Counting, Radix and Bucket Sort](Counting%2C%20Radix%20and%20Bucket%20Sort.md). Those do not rely only on comparisons, so the limit does not cover them.

## Related

[Big-Omega and Big-Theta](Big-Omega%20and%20Big-Theta.md), [Merge Sort](Merge%20Sort.md), [Counting, Radix and Bucket Sort](Counting%2C%20Radix%20and%20Bucket%20Sort.md)

---
Previous: [Counting, Radix and Bucket Sort](Counting%2C%20Radix%20and%20Bucket%20Sort.md) · Next: [Median and Selection](Median%20and%20Selection.md)
