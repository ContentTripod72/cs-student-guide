---
class: CS 311
stage: 3
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A hash table stores items in an array and uses a **hash function** to turn each key into an index. That makes lookups take constant time on average.

## How it works

1. Compute hash(key) mod table size to get a slot.
2. Two keys can land on the same slot. This is a **collision**, and there are two main fixes:
   - **Separate chaining:** each slot holds a list of items.
   - **Open addressing:** look for another slot. Linear probing tries the next one, quadratic probing jumps farther each time, and double hashing uses a second hash for the step size.
3. Track the **load factor** (items / slots). When it gets too high, build a larger table and re-insert everything.

## Example

Table size 7, with hash(key) = key mod 7. Keys 10 and 17 both map to slot 3. With chaining, slot 3 holds both. With linear probing, 17 goes to slot 4.

## Time and space cost

| Operation | Average | Worst |
|---|---|---|
| Insert, find, remove | O(1) | O(n) |

The worst case happens when most keys collide.

## When to use it

Use it for fast lookup, counting, removing duplicates and caching, when order does not matter.

## Common mistake

With open addressing, clearing a deleted slot breaks later searches. Mark it as deleted instead. Also, never change a key while it is in the table.

## Related

[Dictionaries and Maps](Dictionaries%20and%20Maps.md), [Amortized Analysis](Amortized%20Analysis.md), [Extendible Hashing](../../Cs443%20Fundamentals%20of%20Database%20Systems/Concepts/Extendible%20Hashing.md), [String Matching](String%20Matching.md)

---
Previous: [Dictionaries and Maps](Dictionaries%20and%20Maps.md) · Next: [Trees and Tree Traversal](Trees%20and%20Tree%20Traversal.md)
