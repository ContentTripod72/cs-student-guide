---
class: CS 311
stage: 6
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A relation is a set of ordered pairs that says which items are related to which. "Is a prerequisite of" is a relation on courses.

## How it works

Key properties:
- **Reflexive:** everything is related to itself.
- **Symmetric:** if a relates to b, then b relates to a.
- **Transitive:** if a relates to b and b relates to c, then a relates to c.

A relation with all three is an **equivalence relation**, and it splits the items into separate groups. Any relation on one set can be drawn as a directed graph, with one edge per pair.

## Example

"Was born in the same month as" is reflexive, symmetric and transitive, so it splits people into at most 12 groups.

## Time and space cost

A relation on n items stored as an n x n true/false matrix uses O(n^2) space and checks a pair in O(1).

## When to use it

Use relations to model connections before choosing a graph or a [Union-Find](Union-Find.md) structure.

## Common mistake

Assuming symmetric and transitive together give reflexive. They do not if some item is related to nothing.

## Related

[Graph Representation](Graph%20Representation.md), [Union-Find](Union-Find.md), [Matrices](Matrices.md)

---
Previous: [Median and Selection](Median%20and%20Selection.md) · Next: [Graph Representation](Graph%20Representation.md)
