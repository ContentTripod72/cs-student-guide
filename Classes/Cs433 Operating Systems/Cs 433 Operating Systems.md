---
class: CS 433
title: Operating Systems
term: Spring 2027 (planned)
status: planned
tags: [class, cs]
---

# Cs 433 Operating Systems

## Description
Covers how operating systems are designed and built: processes and scheduling, deadlocks, memory and device management, networks and security, and distributed and real-time systems.

**Take first:** CS 231 and [CS 311](../Cs311%20Data%20Structures%20and%20Algorithms/Cs%20311%20Data%20Structures%20and%20Algorithms.md). Check the current catalog, since requirements change.

> [!WARNING]
> **Written before taking the class**
>
> These topics come from the course description and common courses elsewhere. Update them once the real syllabus is out.

## How to use this guide
This is a map, not a textbook. Each note says what a topic is, **what to search for**, and what people often mix up.

1. Work through the units in order.
2. Read the short note, then search the listed terms.
3. Move on when you can explain the topic in your own words.

Each topic is marked:
- **CSUSM:** named in the CSUSM course description or syllabus, or closely tied to it or to public material from past CSUSM classes
- **Extra:** commonly taught in this subject, but your class may skip it

> [!NOTE]
> **Not official course material**
>
> Professors cover different things, so follow your own syllabus.

## Topics
### 1. Foundations
*What an operating system does.*

- [Operating System Structure](Concepts/Operating%20System%20Structure.md) (CSUSM)
- [System Calls](Concepts/System%20Calls.md) (CSUSM)
- [Unix Shell](Concepts/Unix%20Shell.md) (CSUSM)

### 2. Processes and threads
*Running many things at once.*

- [Processes](Concepts/Processes.md) (CSUSM)
- [Threads](Concepts/Threads.md) (CSUSM)
- [Interprocess Communication](Concepts/Interprocess%20Communication.md) (CSUSM)
- [CPU Scheduling](Concepts/CPU%20Scheduling.md) (CSUSM)

### 3. Coordination
*Sharing without breaking things.*

- [Race Conditions and Critical Sections](Concepts/Race%20Conditions%20and%20Critical%20Sections.md) (CSUSM)
- [Locks, Semaphores and Monitors](Concepts/Locks%2C%20Semaphores%20and%20Monitors.md) (CSUSM)
- [Producer-Consumer Problem](Concepts/Producer-Consumer%20Problem.md) (CSUSM)
- [Classic Synchronization Problems](Concepts/Classic%20Synchronization%20Problems.md) (Extra)
- [Deadlock](Concepts/Deadlock.md) (CSUSM)
- [Banker's Algorithm](Concepts/Banker%27s%20Algorithm.md) (Extra)

### 4. Memory
*Giving each program its space.*

- [Main Memory Management](Concepts/Main%20Memory%20Management.md) (CSUSM)
- [Paging](Concepts/Paging.md) (CSUSM)
- [Virtual Memory](Concepts/Virtual%20Memory.md) (CSUSM)
- [Page Replacement](Concepts/Page%20Replacement.md) (CSUSM)
- [Thrashing](Concepts/Thrashing.md) (Extra)

### 5. Devices and files
*Storing and connecting.*

- [Device Management](Concepts/Device%20Management.md) (CSUSM)
- [Disk Scheduling](Concepts/Disk%20Scheduling.md) (Extra)
- [File Systems](Concepts/File%20Systems.md) (Extra)

### 6. Security and special systems
*Protection, many machines, strict timing.*

- [Operating System Security](Concepts/Operating%20System%20Security.md) (CSUSM)
- [Distributed Systems](Concepts/Distributed%20Systems.md) (CSUSM)
- [Real-Time Systems](Concepts/Real-Time%20Systems.md) (CSUSM)
- [Virtualization](../Cs446%20Cloud%20Computing/Concepts/Virtualization.md) (in CS 446)

## Not sure about
- The real topics and order, until the class starts

## Sources for the topic list
- [CSUSM catalog: CS 433](https://catalog.csusm.edu/preview_course_nopop.php?catoid=9&coid=28230&print=)
- [Past CSUSM student's repository](https://github.com/jasonsneddon/CS433)
