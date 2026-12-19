---
class: CS 311
stage: 4
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A trie (prefix tree) stores strings by sharing their beginnings. Each edge is a character, so a path from the root spells a prefix.

## How it works

- **Insert:** follow the characters, create missing nodes, and mark the last node as the end of a word.
- **Find:** follow the characters. The word exists only if you finish on a marked node.
- **Prefix search:** follow the prefix, then collect everything below it.

## Example

"car", "cat" and "cart" share the path c-a. Both r and t branch off it, and "cart" continues below r.

## Time and space cost

Insert and find are O(L), where L is the word's length, no matter how many words are stored (assuming each step to a child is O(1)). Memory use can be high.

## When to use it

Use one for autocomplete, spell checking and prefix matching.

## Common mistake

Forgetting the end-of-word mark. Without it, "ca" would look like a stored word.

## Related

[Hash Tables](Hash%20Tables.md), [String Matching](String%20Matching.md), [Huffman Coding](Huffman%20Coding.md), [Forwarding Tables and Longest Prefix Match](../../Cs436%20Intro%20to%20Networking/Concepts/Forwarding%20Tables%20and%20Longest%20Prefix%20Match.md)

---
Previous: [Huffman Coding](Huffman%20Coding.md) · Next: [Skip Lists](Skip%20Lists.md)
