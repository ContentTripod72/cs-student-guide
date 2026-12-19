---
class: CS 311
stage: 4
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A priority queue is an ADT where the item with the highest priority leaves first, no matter when it arrived.

## How it works

The operations are insert, look at the best item, and remove the best item. It is usually built on a [heap](Heaps.md). Some algorithms also need to change an item's priority. A common shortcut is to insert a new copy and skip the outdated one when it comes out.

## Example

In an emergency room, a critical patient who arrives last is still seen first.

## Time and space cost

With a binary heap, insert and remove are O(log n), and looking at the best item is O(1).

## When to use it

Use one for shortest paths, [Prim's Algorithm](Prim%27s%20Algorithm.md), [Huffman Coding](Huffman%20Coding.md), event simulation, scheduling, and finding the top k items.

## Common mistake

Getting the direction wrong. C++ std::priority_queue returns the **largest** item by default, so a min version needs a different comparison.

## Related

[Heaps](Heaps.md), [Queues](Queues.md), [Shortest Paths](Shortest%20Paths.md), [Prim's Algorithm](Prim%27s%20Algorithm.md)

---
Previous: [Heaps](Heaps.md) · Next: [Huffman Coding](Huffman%20Coding.md)
