---
class: CS 311
stage: 2
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A matrix is a two-dimensional grid addressed by row and column.

## How it works

Memory is one-dimensional, so the grid is flattened. In row-major order (used by C++), item (r, c) is at position r x columns + c.

A **sparse** matrix is mostly zeros. Store only the nonzero entries as (row, column, value) to save space.

## Example

In a grid with 4 columns, item (2, 1) is at position 2 x 4 + 1 = 9.

## Time and space cost

| Operation | Time |
|---|---|
| Access one entry | O(1) |
| Visit every entry | O(rows x columns) |
| Multiply two n x n matrices (standard method) | O(n^3) |

## When to use it

Use one for grids, images, dynamic programming tables, and the adjacency matrix of a dense graph.

## Common mistake

Looping column by column over a row-major matrix. The Big-O is the same, but it is often much slower in practice because it uses the cache poorly.

## Related

[Arrays and Vectors](Arrays%20and%20Vectors.md), [Graph Representation](Graph%20Representation.md), [Dynamic Programming](Dynamic%20Programming.md)

---
Previous: [Arrays and Vectors](Arrays%20and%20Vectors.md) · Next: [Linked Lists](Linked%20Lists.md)
