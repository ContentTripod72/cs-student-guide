---
class: CS 311
stage: 7
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

String matching finds where a pattern of length m appears in a text of length n.

## How it works

- **Brute force:** try every starting position.
- **KMP:** builds a table from the pattern that says how far to fall back after a mismatch, so it never re-reads the text.
- **Boyer-Moore:** compares from the pattern's right end and can skip ahead several characters at a time.
- **Rabin-Karp:** compares a rolling hash of each window, and checks the characters only when the hashes match.

## Example

The KMP table for ABABC is 0, 0, 1, 2, 0. Each number is the length of the longest proper prefix that is also a suffix at that point. After matching ABAB and then failing, KMP keeps the last AB and continues.

## Time and space cost

| Method | Preprocessing | Search, worst case |
|---|---|---|
| Brute force | none | O(nm) |
| KMP | O(m) | O(n) |
| Rabin-Karp | O(m) | O(nm), but O(n + m) expected |
| Boyer-Moore (basic) | O(m + alphabet size) | O(nm), but often faster than O(n) |

## When to use it

Use KMP for a guaranteed time, Boyer-Moore for long patterns in normal text, and Rabin-Karp to search for many patterns of the same length.

## Common mistake

Skipping the character check after a Rabin-Karp hash match. Different strings can have the same hash.

## Related

[Hash Tables](Hash%20Tables.md), [Tries](Tries.md), [Big-O and Complexity Analysis](Big-O%20and%20Complexity%20Analysis.md)

---
Previous: [Randomized Algorithms](Randomized%20Algorithms.md) · Next: [Heuristic Approaches](Heuristic%20Approaches.md)
