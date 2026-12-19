---
class: CS 311
stage: 7
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A randomized algorithm uses random choices as part of its logic, often to avoid consistently bad inputs.

## How it works

There are two kinds:
- **Las Vegas:** always correct, but the time varies.
- **Monte Carlo:** the time is bounded, but there is a small chance of a wrong answer. Repeating it can make that chance very small.

## Example

Quicksort with a random pivot is Las Vegas. It always sorts correctly, and no particular input is always slow.

## Time and space cost

Stated as **expected** time, averaged over the random choices. Randomized quicksort is O(n log n) expected for every input.

## When to use it

Use it for pivots, [Skip Lists](Skip%20Lists.md), hashing and fast probabilistic checks.

## Common mistake

Confusing expected time with average case. Expected time averages over the algorithm's own coin flips, so it does not assume the **input** is random.

## Related

[Quicksort](Quicksort.md), [Median and Selection](Median%20and%20Selection.md), [Skip Lists](Skip%20Lists.md), [Hash Tables](Hash%20Tables.md)

---
Previous: [Branch and Bound](Branch%20and%20Bound.md) · Next: [String Matching](String%20Matching.md)
