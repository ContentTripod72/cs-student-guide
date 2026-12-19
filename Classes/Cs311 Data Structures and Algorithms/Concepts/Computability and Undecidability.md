---
class: CS 311
stage: 8
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Computability asks what can be solved by **any** algorithm, with unlimited time and memory. A yes/no problem is **undecidable** if no algorithm always stops with the right answer.

## How it works

The best-known example is the **halting problem**: given a program and an input, will it ever stop? The proof is by contradiction:
1. Suppose H(program, input) always answers correctly.
2. Build D(P): ask H whether P halts when given itself. If H says yes, loop forever. If no, stop.
3. Run D on itself. If H says D halts, it loops. If H says it loops, it halts.
4. Either way H is wrong, so H cannot exist.

## Example

No tool can decide, for every program, whether it contains an infinite loop. Tools can still answer correctly for **many** programs.

## Time and space cost

Not applicable. No amount of time is enough.

## When to use it

Use it to recognize impossible requests, such as a perfect checker for every possible bug.

## Common mistake

Mixing up undecidable and NP-complete. NP-complete problems **can** be solved, just slowly as far as we know. Undecidable ones cannot be solved in general at all.

## Related

[P, NP and NP-Completeness](P%2C%20NP%20and%20NP-Completeness.md), [Proving Algorithms Correct](Proving%20Algorithms%20Correct.md)

---
Previous: [P, NP and NP-Completeness](P%2C%20NP%20and%20NP-Completeness.md)
