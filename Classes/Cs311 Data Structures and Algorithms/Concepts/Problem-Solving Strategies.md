---
class: CS 311
stage: 7
scope: csusm
tags: [cs, concept, csusm]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

Most algorithms come from a small set of design strategies. Recognizing the type of problem tells you which to try.

| Strategy | Try it when |
|---|---|
| Brute force | the input is small, or you need a correct baseline |
| [Divide and Conquer](Divide%20and%20Conquer.md) | the problem splits into independent parts |
| [Greedy Algorithms](Greedy%20Algorithms.md) | a best local choice is provably safe |
| [Dynamic Programming](Dynamic%20Programming.md) | the same subproblems keep coming back |
| [Backtracking](Backtracking.md) | you must search combinations under rules |
| [Branch and Bound](Branch%20and%20Bound.md) | you want the best combination and can rule out bad ones |
| [Randomized Algorithms](Randomized%20Algorithms.md) | random choices avoid bad cases |
| [Heuristic Approaches](Heuristic%20Approaches.md) | an exact answer takes too long |

## How it works

1. Restate the input, the output and the limits.
2. Solve a small case by hand.
3. Write the brute-force version and its cost.
4. Find the wasted or repeated work.
5. Pick the strategy that removes it.
6. Test edge cases: empty, one item, duplicates, largest size.

## Example

Find two numbers that add up to a target. Brute force checks every pair, O(n^2). The repeated work is searching for the partner, so store seen values in a [hash table](Hash%20Tables.md) and it becomes O(n) on average.

## Time and space cost

It depends on the strategy.

## When to use it

Use this as a starting point for any new problem.

## Common mistake

Jumping to a clever method before having a correct simple one to compare it with.

## Related

[Big-O and Complexity Analysis](Big-O%20and%20Complexity%20Analysis.md), [Proving Algorithms Correct](Proving%20Algorithms%20Correct.md)

---
Previous: [Max Flow and Min Cut](Max%20Flow%20and%20Min%20Cut.md) · Next: [Divide and Conquer](Divide%20and%20Conquer.md)
