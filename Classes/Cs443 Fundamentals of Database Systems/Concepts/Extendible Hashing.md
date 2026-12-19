---
class: CS 443
unit: 3
scope: class
tags: [cs, concept]
---
Class: [Cs 443 Fundamentals of Database Systems](../Cs%20443%20Fundamentals%20of%20Database%20Systems.md)

A hashing scheme that finds buckets through a directory indexed by the leading bits of the hash value, with a global depth for the directory and a local depth for each bucket. A full bucket splits, and the directory doubles when its local depth would exceed the global depth.

## Search for
- extendible hashing example
- global depth vs local depth
- directory doubling

## Easy to mix up
The directory doubles only when the full bucket's local depth equals the global depth.

## Related
[Dynamic Hashing](Dynamic%20Hashing.md), [File Organization and Blocking Factor](File%20Organization%20and%20Blocking%20Factor.md), [Static Hashing](Static%20Hashing.md), [Hash Tables](../../Cs311%20Data%20Structures%20and%20Algorithms/Concepts/Hash%20Tables.md)
