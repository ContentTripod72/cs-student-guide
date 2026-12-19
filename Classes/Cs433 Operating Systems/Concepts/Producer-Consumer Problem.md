---
class: CS 433
unit: 3
scope: csusm
tags: [cs, concept]
---
Class: [Cs 433 Operating Systems](../Cs%20433%20Operating%20Systems.md)

Producers add to a limited buffer while consumers remove from it, without overfilling it or reading when it is empty.

## Search for
- bounded buffer semaphore solution
- producer consumer pthreads

## Easy to mix up
Wait on the counting semaphore **before** taking the mutex, or everything can deadlock.

## Related
[Locks, Semaphores and Monitors](Locks%2C%20Semaphores%20and%20Monitors.md), [Queues](../../Cs311%20Data%20Structures%20and%20Algorithms/Concepts/Queues.md)
