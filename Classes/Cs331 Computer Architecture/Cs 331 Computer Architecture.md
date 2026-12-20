---
class: CS 331
title: Computer Architecture
status: completed
tags: [class, cs]
---

# Cs 331 Computer Architecture

## My take
This was a really hard step up from the prerequisite, CS 231. It felt like going from 0 to 1000 with how much they expected us to know about hardware.

Brush up on your [assembly](Concepts/MIPS%20Assembly.md) beforehand. Make sure you know all the hardware pieces in a desktop too, and that will be a good start.

The hardest part for me was [pipelining](Concepts/Pipelining.md). Learn the concept early and be prepared to spend a lot of time on it. [Pipeline Hazards](Concepts/Pipeline%20Hazards.md) and [Branch Prediction](Concepts/Branch%20Prediction.md) go with it.

## Description
Covers how a computer is organized and how it runs instructions: its main components, machine instruction design, what happens inside during execution, and how different architectures compare.

**Take first:** CS 231. Check the current catalog, since requirements change.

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
### 1. Basics and performance
*What a computer is and how to measure it.*

- [Major Components of a Computer](Concepts/Major%20Components%20of%20a%20Computer.md) (CSUSM)
- [Computer Performance](Concepts/Computer%20Performance.md) (CSUSM)
- [Amdahl's Law](Concepts/Amdahl%27s%20Law.md) (Extra)

### 2. Instructions
*What the hardware understands.*

- [Instruction Set Architecture](Concepts/Instruction%20Set%20Architecture.md) (CSUSM)
- [MIPS Assembly](Concepts/MIPS%20Assembly.md) (CSUSM)
- [Instruction Formats](Concepts/Instruction%20Formats.md) (CSUSM)
- [Addressing Modes](Concepts/Addressing%20Modes.md) (Extra)
- [Comparing Computer Architectures](Concepts/Comparing%20Computer%20Architectures.md) (CSUSM)

### 3. Arithmetic
*How numbers work in hardware.*

- [Two's Complement](Concepts/Two%27s%20Complement.md) (CSUSM)
- [Computer Arithmetic](Concepts/Computer%20Arithmetic.md) (CSUSM)
- [Floating Point](Concepts/Floating%20Point.md) (CSUSM)

### 4. The processor
*Running one instruction.*

- [Fetch-Decode-Execute Cycle](Concepts/Fetch-Decode-Execute%20Cycle.md) (CSUSM)
- [Single-Cycle Datapath](Concepts/Single-Cycle%20Datapath.md) (CSUSM)
- [Control Unit](Concepts/Control%20Unit.md) (CSUSM)
- [Multi-Cycle Processor](Concepts/Multi-Cycle%20Processor.md) (CSUSM)

### 5. Pipelining
*Overlapping instructions.*

- [Pipelining](Concepts/Pipelining.md) (CSUSM)
- [Pipeline Hazards](Concepts/Pipeline%20Hazards.md) (CSUSM)
- [Forwarding and Stalling](Concepts/Forwarding%20and%20Stalling.md) (Extra)
- [Branch Prediction](Concepts/Branch%20Prediction.md) (CSUSM)

### 6. Memory
*Making slow memory feel fast.*

- [Memory Hierarchy](Concepts/Memory%20Hierarchy.md) (CSUSM)
- [Cache Memory](Concepts/Cache%20Memory.md) (CSUSM)
- [Cache Mapping](Concepts/Cache%20Mapping.md) (CSUSM)
- [Cache Misses](Concepts/Cache%20Misses.md) (CSUSM)
- [Virtual Memory](../Cs433%20Operating%20Systems/Concepts/Virtual%20Memory.md) (in CS 433)

### 7. Beyond one core
*Connecting and scaling.*

- [Input and Output Hardware](Concepts/Input%20and%20Output%20Hardware.md) (Extra)
- [Multicore and Parallel Architectures](Concepts/Multicore%20and%20Parallel%20Architectures.md) (Extra)

## Not sure about
- What this student's section covered: no class notes or syllabus were available

## Sources for the topic list
- [CSUSM catalog: CS 331](https://catalog.csusm.edu/preview_course_nopop.php?catoid=11&coid=40634)
- [Open textbook by Justin Morris, CSUSM](https://www.merlot.org/merlot/viewMaterial.htm?id=773419217)
