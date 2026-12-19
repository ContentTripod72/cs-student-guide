---
class: CS 311
stage: 4
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Huffman coding compresses data by giving frequent symbols short codes and rare symbols long ones. It gives the shortest total length of any code that assigns one prefix-free bit string to each symbol.

## How it works

1. Make a leaf for each symbol, with its count.
2. Put the leaves in a min priority queue.
3. Remove the two smallest, join them under a new node with their combined count, and put it back.
4. Repeat until one tree is left.
5. Read each code from the root: left is 0, right is 1.

## Example

Counts: a = 5, b = 2, c = 1, d = 1. Join c and d (2), join that with b (4), then join with a (9). Code lengths are a = 1, b = 2, c = 3, d = 3. Total: 5 + 4 + 3 + 3 = 15 bits, against 18 with fixed 2-bit codes.

## Time and space cost

O(k log k) to build the tree for k different symbols.

## When to use it

Use it for lossless compression when symbol frequencies are uneven.

## Common mistake

Forgetting that the decoder needs the tree or the code table too. No code may be the start of another, which happens automatically because symbols are only at leaves.

## Related

[Priority Queues](Priority%20Queues.md), [Greedy Algorithms](Greedy%20Algorithms.md), [Tries](Tries.md)

---
Previous: [Priority Queues](Priority%20Queues.md) · Next: [Tries](Tries.md)
