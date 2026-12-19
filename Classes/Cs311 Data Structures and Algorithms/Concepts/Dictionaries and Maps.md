---
class: CS 311
stage: 3
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A dictionary (also called a map) is an ADT that stores key-value pairs with unique keys. You look up a value by its key.

## How it works

The core operations are insert, find and remove by key. The main implementations are:
| Implementation | Find | Keeps keys in order |
|---|---|---|
| Unsorted array or list | O(n) | no |
| Sorted array | O(log n) | yes, but insert is O(n) |
| Hash table | O(1) average | no |
| Balanced search tree | O(log n) | yes |

## Example

A phone book maps a name (key) to a number (value). Inserting an existing name normally updates its number.

## Time and space cost

It depends on the implementation, as shown above.

## When to use it

Use a hash table by default. Use a balanced tree when you need sorted order, ranges, or the next larger key.

## Common mistake

Choosing a hash table and then needing the keys in order.

## Related

[Hash Tables](Hash%20Tables.md), [Binary Search Trees](Binary%20Search%20Trees.md), [AVL Trees](AVL%20Trees.md), [Skip Lists](Skip%20Lists.md), [Abstract Data Types](Abstract%20Data%20Types.md)

---
Previous: [Linear and Binary Search](Linear%20and%20Binary%20Search.md) · Next: [Hash Tables](Hash%20Tables.md)
