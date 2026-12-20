---
class: CS 370
title: Introduction to Software Engineering
status: completed
tags: [class, cs]
---

# CS 370 Introduction to Software Engineering

## My take
The whole point of this class is to work on a project as a team. Be prepared to work with random people and follow a real software development process. We used [Scrum](Concepts/Scrum%20Process.md) with one-week sprints and tracked our tickets in [Trello](Concepts/Trello%20Kanban%20Workflow.md), so get comfortable with both.

I took it over the summer, so we only had 5 weeks. A lot of projects ended up being built around Gemini. My group wrote ours in C++ with Qt and only used AI to debug, so it looked the most barebones, but I liked that it wasn't just a Gemini plugin.

## Description
Introduces software engineering fundamentals: development lifecycle, process models, object-oriented methods and ethics. Students practice project management and development activities (proposal, planning, requirements, design, implementation, testing) in a semester-long team, producing an SRS, an SDS and a working executable.

## Learning objectives
- Formulate domain problems into appropriate object-oriented design models
- Communicate effectively as part of a software team
- Apply software engineering principles in eliciting and refining requirements
- Collaborate on a team-based project to meet project milestones
- Apply a software process model to develop a mid-sized software product of good quality
- Recognize ethical and professional responsibilities as a software engineer
- Use appropriate CASE tools to support software development activities
- Learn an object-oriented programming language different from those in prerequisite courses

## How to use this guide
This is a map, not a textbook. Each note says what a topic is, **what to search for**, and what people often mix up.

1. Work through the units in order.
2. Read the short note, then search the listed terms.
3. Move on when you can explain the topic in your own words.

Each topic is marked:
- **Class:** from one student's own class notes
- **CSUSM:** named in the CSUSM course description or syllabus, or closely tied to it or to public material from past CSUSM classes
- **Extra:** commonly taught in this subject, but your class may skip it

> [!NOTE]
> **Not official course material**
>
> Professors cover different things, so follow your own syllabus.

## Topics
### 1. Process
*How teams plan and organize work.*

- [Software Development Life Cycle](Concepts/Software%20Development%20Life%20Cycle.md) (CSUSM)
- [Process Models](Concepts/Process%20Models.md) (CSUSM)
- [Scrum Process](Concepts/Scrum%20Process.md) (Class)
- [Backlog Refinement](Concepts/Backlog%20Refinement.md) (Class)
- [Trello Kanban Workflow](Concepts/Trello%20Kanban%20Workflow.md) (Class)
- [Pair Programming](Concepts/Pair%20Programming.md) (CSUSM)

### 2. Requirements
*Deciding what to build.*

- [Requirements Elicitation](Concepts/Requirements%20Elicitation.md) (Class)
- [Project Proposal Writing](Concepts/Project%20Proposal%20Writing.md) (Class)
- [User Stories](Concepts/User%20Stories.md) (Class)
- [Software Requirements Specification](Concepts/Software%20Requirements%20Specification.md) (Class)
- [Use Case Diagrams](Concepts/Use%20Case%20Diagrams.md) (Extra)

### 3. Design
*Deciding how to build it.*

- [Software Design Specification](Concepts/Software%20Design%20Specification.md) (Class)
- [UML Class Diagrams](Concepts/UML%20Class%20Diagrams.md) (Class)
- [UML Association Diagrams and Multiplicity](Concepts/UML%20Association%20Diagrams%20and%20Multiplicity.md) (Class)
- [Sequence Diagrams](Concepts/Sequence%20Diagrams.md) (Extra)
- [Object-Oriented Programming](../Cs351%20Programming%20Languages/Concepts/Object-Oriented%20Programming.md) (in CS 351)
- [Coupling and Cohesion](Concepts/Coupling%20and%20Cohesion.md) (Extra)
- [SOLID Principles](Concepts/SOLID%20Principles.md) (Extra)
- [Design Patterns](Concepts/Design%20Patterns.md) (Extra)
- [Software Architecture Styles](Concepts/Software%20Architecture%20Styles.md) (CSUSM)
- [Design by Contract](Concepts/Design%20by%20Contract.md) (CSUSM)

### 4. Building and testing
*Writing code that works and stays working.*

- [Git Branch and Pull Request Workflow](Concepts/Git%20Branch%20and%20Pull%20Request%20Workflow.md) (Class)
- [Unit Testing with QTest](Concepts/Unit%20Testing%20with%20QTest.md) (Class)
- [Test-Driven Development](Concepts/Test-Driven%20Development.md) (Extra)
- [Integration and System Testing](Concepts/Integration%20and%20System%20Testing.md) (Extra)
- [Acceptance Testing](Concepts/Acceptance%20Testing.md) (Class)
- [Refactoring](Concepts/Refactoring.md) (CSUSM)
- [Continuous Integration and Delivery](Concepts/Continuous%20Integration%20and%20Delivery.md) (Extra)
- [CASE Tools](Concepts/CASE%20Tools.md) (Class)

### 5. Quality and responsibility
*What good software means.*

- [Software Quality Attributes](Concepts/Software%20Quality%20Attributes.md) (CSUSM)
- [Software Maintenance](Concepts/Software%20Maintenance.md) (Extra)
- [Professional Codes of Ethics](../Cs310%20Social%20Issues%20in%20Computing/Concepts/Professional%20Codes%20of%20Ethics.md) (in CS 310)

## Key takeaways
- Pasting a git clone command into Git Bash added a stray "[200~" to the URL and failed; retyping the command fixed it.
- Run git commands from inside the cloned repo folder, otherwise git reports "not a git repository".
- A validation check of grade weight <= 0 blocked saving tasks with no grade weight; changing it to < 0 fixed it.
- The project's unit tests run against the real local SQLite database.
