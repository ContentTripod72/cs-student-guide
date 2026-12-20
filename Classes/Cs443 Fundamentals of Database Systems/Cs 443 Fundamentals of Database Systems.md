---
class: CS 443
title: Fundamentals of Database Systems
status: completed
tags: [class, cs]
---

# CS 443 Fundamentals of Database Systems

## My take
The hardest part is the different trees ([B-Trees](Concepts/B-Trees.md) and [B+ Trees](Concepts/B%2B%20Trees.md)). Brush up on your [data structures](../Cs311%20Data%20Structures%20and%20Algorithms/Cs%20311%20Data%20Structures%20and%20Algorithms.md) first, and start learning SQL before the class begins.

I used [Oracle Live SQL](https://freesql.com), now called FreeSQL, for all of my coding. It's free and runs in your browser, but it crashed on me a few times, so be wary of coding in a browser. Keep a copy of your work in a separate file.

I took it over the summer, which made it way easier, because my section had no tests. Instead, an assignment worth 10% of the grade was due every three days, so my life revolved around them. It felt like an easy A, but only because I worked all three days and didn't let it catch up to me. The assignments can take a while.

## Description
Covers the concepts and structures needed to design and implement database systems: ER diagrams, normalization, building databases in SQL, and using the relational model to study file organization, indexing and hashing, plus data integrity, security, reliability and query languages. It also briefly introduces NoSQL databases.

## Learning objectives
- Not found: the CSUSM catalog page and the course syllabus do not list learning objectives.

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
### 1. Database design
*Planning the tables.*

- [Relational Model](Concepts/Relational%20Model.md) (CSUSM)
- [Entity-Relationship Diagrams](Concepts/Entity-Relationship%20Diagrams.md) (Class)
- [Weak Entity Types](Concepts/Weak%20Entity%20Types.md) (Class)
- [Primary and Foreign Keys](Concepts/Primary%20and%20Foreign%20Keys.md) (Class)
- [Functional Dependencies](Concepts/Functional%20Dependencies.md) (Class)
- [Database Normalization](Concepts/Database%20Normalization.md) (Class)
- [Data Integrity](Concepts/Data%20Integrity.md) (CSUSM)

### 2. SQL
*Asking for and changing data.*

- [SQL CREATE TABLE and Constraints](Concepts/SQL%20CREATE%20TABLE%20and%20Constraints.md) (Class)
- [SQL SELECT Queries](Concepts/SQL%20SELECT%20Queries.md) (Class)
- [SQL Joins](Concepts/SQL%20Joins.md) (Class)
- [SQL Aggregate Functions](Concepts/SQL%20Aggregate%20Functions.md) (Class)
- [SQL GROUP BY and HAVING](Concepts/SQL%20GROUP%20BY%20and%20HAVING.md) (Extra)
- [SQL Subqueries](Concepts/SQL%20Subqueries.md) (Class)
- [SQL NULL Handling](Concepts/SQL%20NULL%20Handling.md) (Class)
- [SQL DELETE and UPDATE](Concepts/SQL%20DELETE%20and%20UPDATE.md) (Class)
- [SQL Window Functions](Concepts/SQL%20Window%20Functions.md) (Extra)
- [Views, Triggers and Stored Procedures](Concepts/Views%2C%20Triggers%20and%20Stored%20Procedures.md) (Extra)

### 3. Storage and indexing
*Finding data fast on disk.*

- [Disk Storage and Block Access](Concepts/Disk%20Storage%20and%20Block%20Access.md) (Class)
- [File Organization and Blocking Factor](Concepts/File%20Organization%20and%20Blocking%20Factor.md) (Class)
- [Static Hashing](Concepts/Static%20Hashing.md) (Extra)
- [Extendible Hashing](Concepts/Extendible%20Hashing.md) (Class)
- [Dynamic Hashing](Concepts/Dynamic%20Hashing.md) (Class)
- [Multi-Level Indexing](Concepts/Multi-Level%20Indexing.md) (Class)
- [B-Trees](Concepts/B-Trees.md) (Class)
- [B+ Trees](Concepts/B%2B%20Trees.md) (Class)

### 4. Queries and performance
*How the database runs your SQL.*

- [Relational Algebra](Concepts/Relational%20Algebra.md) (Class)
- [Query Trees](Concepts/Query%20Trees.md) (Class)
- [Heuristic Query Optimization](Concepts/Heuristic%20Query%20Optimization.md) (Class)
- [Query Execution Plans](Concepts/Query%20Execution%20Plans.md) (Extra)

### 5. Reliability and security
*Keeping data safe.*

- [Transactions and ACID](Concepts/Transactions%20and%20ACID.md) (CSUSM)
- [Concurrency Control](Concepts/Concurrency%20Control.md) (Extra)
- [Database Recovery](Concepts/Database%20Recovery.md) (CSUSM)
- [Database Security](Concepts/Database%20Security.md) (CSUSM)
- [SQL Injection](Concepts/SQL%20Injection.md) (Extra)
- [NoSQL Databases](Concepts/NoSQL%20Databases.md) (CSUSM)

## Key takeaways
- B-tree splits move a key up, while B+ tree leaf splits copy it up. Courses differ on which key to move, so follow your own.
- After deletes, a B+ tree can keep stale separator keys in internal nodes; that is allowed.
- In query optimization, push selects down first and run the most restrictive select earliest.
