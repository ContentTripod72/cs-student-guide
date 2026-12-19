---
class: CS 311
stage: 8
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Complexity classes group yes/no problems by how hard they are.
- **P:** can be **solved** in polynomial time.
- **NP:** a yes answer can be **checked** in polynomial time, given a proof.
- **NP-hard:** at least as hard as everything in NP.
- **NP-complete:** in NP and also NP-hard.

## How it works

To show a problem X is NP-complete:
1. Show X is in NP: a proposed solution can be checked quickly.
2. Take a problem already known to be NP-complete and convert it to X in polynomial time. This is a **reduction**.

Every problem in P is also in NP. Whether P = NP is one of the biggest open questions in computer science.

## Example

A filled-in Sudoku is easy to check, but no polynomial-time method is known for solving the general n x n version. SAT, the Hamiltonian cycle problem and the yes/no version of knapsack are all NP-complete.

## Time and space cost

No polynomial-time algorithm is known for any NP-complete problem. Finding one would solve all of them.

## When to use it

Recognizing an NP-hard problem tells you to stop looking for a fast exact method and consider [Approximation Algorithms](Approximation%20Algorithms.md), [Heuristic Approaches](Heuristic%20Approaches.md), [Branch and Bound](Branch%20and%20Bound.md) or small inputs.

## Common mistake

Reading NP as "not polynomial". It stands for **nondeterministic polynomial**. Another mistake is reducing in the wrong direction: convert the **known hard** problem into yours.

## Related

[Big-O and Complexity Analysis](Big-O%20and%20Complexity%20Analysis.md), [Computability and Undecidability](Computability%20and%20Undecidability.md), [Knapsack Problem](Knapsack%20Problem.md), [Approximation Algorithms](Approximation%20Algorithms.md)

---
Previous: [Approximation Algorithms](Approximation%20Algorithms.md) · Next: [Computability and Undecidability](Computability%20and%20Undecidability.md)
