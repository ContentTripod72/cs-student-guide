---
class: CS 311
stage: 2
scope: added
tags: [cs, concept, added]
---
Class: [Cs 311 Data Structures and Algorithms](../Cs%20311%20Data%20Structures%20and%20Algorithms.md)

## What it is

A pointer is a variable that holds the memory address of another value, instead of the value itself. Linked lists, trees and many other structures are built by having one node point to the next.

## How it works

In C++:
- `&x` gets the address of x.
- `*p` follows the pointer to the value it points to.
- `p->next` is short for `(*p).next`. You use it constantly with nodes.
- `nullptr` means the pointer points to nothing.
- `new` creates something in memory, and `delete` frees it when you are done.

## Example

`int x = 5; int* p = &x; *p = 8;` Now x is 8, because p points to x, and `*p = 8` changes what it points to.

## Time and space cost

Following a pointer is O(1). Each pointer also takes a little memory, commonly 8 bytes on a 64-bit computer.

## When to use it

Use pointers to link nodes together and to share something without copying it. In everyday C++, prefer vectors and smart pointers such as `std::unique_ptr`, which free memory for you.

## Common mistake

Following a null pointer, or one whose memory was already deleted. Check for `nullptr` first, and draw boxes and arrows on paper when you get lost.

## Related

[Linked Lists](Linked%20Lists.md), [Binary Search Trees](Binary%20Search%20Trees.md), [Recursion](Recursion.md), [Stack Frames](../../Cs351%20Programming%20Languages/Concepts/Stack%20Frames.md), [Run-Time Storage Management](../../Cs351%20Programming%20Languages/Concepts/Run-Time%20Storage%20Management.md)

---
Previous: [Proving Algorithms Correct](Proving%20Algorithms%20Correct.md) · Next: [Arrays and Vectors](Arrays%20and%20Vectors.md)
