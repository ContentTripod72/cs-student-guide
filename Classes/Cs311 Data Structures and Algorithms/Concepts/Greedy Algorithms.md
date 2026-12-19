---
class: CS 311
stage: 7
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A greedy algorithm makes the choice that looks best right now and never changes its mind.

## How it works

1. Define what "best right now" means.
2. Take that choice, shrink the problem, and repeat.
3. **Prove it works**, often with an exchange argument: show that any best solution can be changed to include the greedy choice without getting worse.

## Example

**Works:** to fit the most meetings in one room, always pick the one that **ends** earliest.

**Fails:** make 6 cents from coins of 1, 3 and 4. Greedy takes 4 + 1 + 1 (three coins), but 3 + 3 uses two.

## Time and space cost

Often O(n log n), because the choices are sorted first.

## When to use it

Use it when you can prove the choice is safe, as in [Huffman Coding](Huffman%20Coding.md), [Prim's Algorithm](Prim%27s%20Algorithm.md), [Kruskal's Algorithm](Kruskal%27s%20Algorithm.md) and Dijkstra.

## Common mistake

Trusting it because it works on a few examples. Try hard to find a counterexample first.

## Related

[Proving Algorithms Correct](Proving%20Algorithms%20Correct.md), [Dynamic Programming](Dynamic%20Programming.md), [Minimum Spanning Trees](Minimum%20Spanning%20Trees.md), [Knapsack Problem](Knapsack%20Problem.md)

---
Previous: [Divide and Conquer](Divide%20and%20Conquer.md) · Next: [Dynamic Programming](Dynamic%20Programming.md)
