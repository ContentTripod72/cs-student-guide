---
class: CS 443
unit: 3
scope: class
tags: [cs, concept]
---
Class: [Cs 443 Fundamentals of Database Systems](../Cs%20443%20Fundamentals%20of%20Database%20Systems.md)

How records are packed into disk blocks (the blocking factor is how many records fit in one block, and unspanned records never cross a block boundary), which determines how many block accesses a linear or binary search needs.

## Search for
- blocking factor calculation
- heap file vs sorted file
- spanned vs unspanned records

## Easy to mix up
Round the blocking factor down and the number of blocks up.

## Related
[Disk Storage and Block Access](Disk%20Storage%20and%20Block%20Access.md), [Multi-Level Indexing](Multi-Level%20Indexing.md), [Extendible Hashing](Extendible%20Hashing.md)
