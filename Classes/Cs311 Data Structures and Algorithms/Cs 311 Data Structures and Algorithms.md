---
class: CS 311
title: Data Structures and Algorithms
status: completed
tags: [class, cs]
---

# CS 311 Data Structures and Algorithms

## My take
This is a notoriously hard class.

It's a lot to learn, so get a head start, however much you can. Start by making sure you're good with [recursion](Concepts/Recursion.md) and [pointers](Concepts/Pointers.md), because those are fundamental ideas. I'd take it with [CS 310](../Cs310%20Social%20Issues%20in%20Computing/Cs%20310%20Social%20Issues%20in%20Computing.md), since the ethics class is light.

## Description
Covers the main ways to implement abstract data types and how long each one takes. It includes dictionaries, priority queues, matrices, balanced trees, graphs and relations, along with recursion, complexity, sorting and searching, undecidability, problem-solving strategies and heuristics.

**Before you start:** CS 211. The catalog also lists discrete math (MATH 270 or 350) as a prerequisite or corequisite. Check the current catalog, since requirements change.

## Learning objectives
- Not found: the CSUSM catalog page does not list learning objectives.

## How to use this guide
1. Follow the roadmap in order. Each stage builds on the ones before it.
2. For each note, read **How it works**, then redo the **Example** on paper without looking.
3. Code the structure yourself. Reading about a linked list is not the same as debugging one.
4. Move on when you can do the stage's **Ready when** check.

Every topic is marked:
- **Core:** named in the CSUSM course description or in public repositories by past CSUSM students.
- **Extra:** added from the ACM curriculum, UCSD, Georgia Tech or Stanford. Your section may not cover it.

**Short on time?** Do the Core topics first. The sorting, BFS/DFS and dynamic programming notes are also worth doing even where they are marked Extra.

> [!NOTE]
> **This is a study guide, not official course material**
>
> It was rebuilt without the original class notes. Your professor's syllabus decides what is on the exam, and their version of an algorithm may differ in small ways.

## Topics: the roadmap

### Stage 1: Foundations
How to describe and measure an algorithm.

- [Abstract Data Types](Concepts/Abstract%20Data%20Types.md) (Core)
- [Big-O and Complexity Analysis](Concepts/Big-O%20and%20Complexity%20Analysis.md) (Core)
- [Big-Omega and Big-Theta](Concepts/Big-Omega%20and%20Big-Theta.md) (Extra)
- [Recursion](Concepts/Recursion.md) (Core)
- [Recurrences and the Master Theorem](Concepts/Recurrences%20and%20the%20Master%20Theorem.md) (Extra)
- [Amortized Analysis](Concepts/Amortized%20Analysis.md) (Extra)
- [Proving Algorithms Correct](Concepts/Proving%20Algorithms%20Correct.md) (Extra)

**Ready when:** you can look at a nested loop or a simple recursion and state its Big-O with a reason.

### Stage 2: Linear structures
Data arranged in a line.

- [Pointers](Concepts/Pointers.md) (Extra)
- [Arrays and Vectors](Concepts/Arrays%20and%20Vectors.md) (Core)
- [Matrices](Concepts/Matrices.md) (Core)
- [Linked Lists](Concepts/Linked%20Lists.md) (Core)
- [Doubly and Circular Linked Lists](Concepts/Doubly%20and%20Circular%20Linked%20Lists.md) (Extra)
- [Stacks](Concepts/Stacks.md) (Core)
- [Queues](Concepts/Queues.md) (Core)
- [Deques](Concepts/Deques.md) (Extra)

**Ready when:** you can write a linked list with insert and remove, and explain when a vector is the better choice.

### Stage 3: Searching and hashing
Finding things quickly.

- [Linear and Binary Search](Concepts/Linear%20and%20Binary%20Search.md) (Core)
- [Dictionaries and Maps](Concepts/Dictionaries%20and%20Maps.md) (Core)
- [Hash Tables](Concepts/Hash%20Tables.md) (Core)

**Ready when:** you can write binary search without off-by-one errors and insert colliding keys into a hash table by hand.

### Stage 4: Trees
Data arranged in levels.

- [Trees and Tree Traversal](Concepts/Trees%20and%20Tree%20Traversal.md) (Core)
- [Binary Search Trees](Concepts/Binary%20Search%20Trees.md) (Core)
- [AVL Trees](Concepts/AVL%20Trees.md) (Core)
- [Red-Black Trees](Concepts/Red-Black%20Trees.md) (Extra)
- [2-3 and 2-4 Trees](Concepts/2-3%20and%202-4%20Trees.md) (Extra)
- [Heaps](Concepts/Heaps.md) (Core)
- [Priority Queues](Concepts/Priority%20Queues.md) (Core)
- [Huffman Coding](Concepts/Huffman%20Coding.md) (Extra)
- [Tries](Concepts/Tries.md) (Extra)
- [Skip Lists](Concepts/Skip%20Lists.md) (Extra)

**Ready when:** you can insert keys into a BST, an AVL tree and a heap on paper, including rotations.

### Stage 5: Sorting
Putting data in order.

- [Selection, Insertion and Bubble Sort](Concepts/Selection%2C%20Insertion%20and%20Bubble%20Sort.md) (Extra)
- [Merge Sort](Concepts/Merge%20Sort.md) (Core)
- [Quicksort](Concepts/Quicksort.md) (Extra)
- [Heapsort](Concepts/Heapsort.md) (Extra)
- [Counting, Radix and Bucket Sort](Concepts/Counting%2C%20Radix%20and%20Bucket%20Sort.md) (Extra)
- [Sorting Lower Bound](Concepts/Sorting%20Lower%20Bound.md) (Extra)
- [Median and Selection](Concepts/Median%20and%20Selection.md) (Extra)

**Ready when:** you can trace merge sort and quicksort by hand and explain why quicksort can be slow.

### Stage 6: Graphs
Things and their connections.

- [Relations](Concepts/Relations.md) (Core)
- [Graph Representation](Concepts/Graph%20Representation.md) (Core)
- [Breadth-First Search](Concepts/Breadth-First%20Search.md) (Core)
- [Depth-First Search](Concepts/Depth-First%20Search.md) (Core)
- [Topological Sort](Concepts/Topological%20Sort.md) (Extra)
- [Strongly Connected Components](Concepts/Strongly%20Connected%20Components.md) (Extra)
- [Union-Find](Concepts/Union-Find.md) (Extra)
- [Minimum Spanning Trees](Concepts/Minimum%20Spanning%20Trees.md) (Core)
- [Prim's Algorithm](Concepts/Prim%27s%20Algorithm.md) (Extra)
- [Kruskal's Algorithm](Concepts/Kruskal%27s%20Algorithm.md) (Extra)
- [Shortest Paths](Concepts/Shortest%20Paths.md) (Core)
- [Bellman-Ford](Concepts/Bellman-Ford.md) (Extra)
- [Floyd-Warshall](Concepts/Floyd-Warshall.md) (Extra)
- [Max Flow and Min Cut](Concepts/Max%20Flow%20and%20Min%20Cut.md) (Extra)

**Ready when:** you can trace BFS, DFS, Dijkstra and one spanning tree algorithm on a small graph.

### Stage 7: Problem-solving strategies
How to design your own algorithm.

- [Problem-Solving Strategies](Concepts/Problem-Solving%20Strategies.md) (Core)
- [Divide and Conquer](Concepts/Divide%20and%20Conquer.md) (Extra)
- [Greedy Algorithms](Concepts/Greedy%20Algorithms.md) (Extra)
- [Dynamic Programming](Concepts/Dynamic%20Programming.md) (Extra)
- [Knapsack Problem](Concepts/Knapsack%20Problem.md) (Core)
- [Backtracking](Concepts/Backtracking.md) (Extra)
- [Branch and Bound](Concepts/Branch%20and%20Bound.md) (Extra)
- [Randomized Algorithms](Concepts/Randomized%20Algorithms.md) (Extra)
- [String Matching](Concepts/String%20Matching.md) (Extra)
- [Heuristic Approaches](Concepts/Heuristic%20Approaches.md) (Core)
- [Approximation Algorithms](Concepts/Approximation%20Algorithms.md) (Extra)

**Ready when:** you can look at a new problem, name a strategy to try, and explain why.

### Stage 8: Limits
What computers cannot do quickly, or at all.

- [P, NP and NP-Completeness](Concepts/P%2C%20NP%20and%20NP-Completeness.md) (Core)
- [Computability and Undecidability](Concepts/Computability%20and%20Undecidability.md) (Core)

**Ready when:** you can explain the difference between NP-complete and undecidable.

## Which data structure should I use?
| You need | Use |
|---|---|
| Access by position | [Arrays and Vectors](Concepts/Arrays%20and%20Vectors.md) |
| Last in, first out | [Stacks](Concepts/Stacks.md) |
| First in, first out | [Queues](Concepts/Queues.md) |
| Fast lookup by key, any order | [Hash Tables](Concepts/Hash%20Tables.md) |
| Lookup by key, in sorted order | [AVL Trees](Concepts/AVL%20Trees.md) or [Red-Black Trees](Concepts/Red-Black%20Trees.md) |
| Always the smallest or largest | [Heaps](Concepts/Heaps.md) |
| Lookup by prefix | [Tries](Concepts/Tries.md) |
| Connections between things | [Graph Representation](Concepts/Graph%20Representation.md) |
| Which group something is in | [Union-Find](Concepts/Union-Find.md) |

## Data structure costs
| Structure | Find | Insert | Delete |
|---|---|---|---|
| Unsorted vector | O(n) | O(1) amortized at the end | O(n) |
| Sorted vector | O(log n) | O(n) | O(n) |
| Linked list | O(n) | O(1) at the head | O(1) at the head |
| Hash table | O(1) average, O(n) worst | same | same |
| BST, unbalanced | O(n) worst | O(n) worst | O(n) worst |
| AVL or red-black tree | O(log n) | O(log n) | O(log n) |
| Binary heap | O(n), or O(1) for the min | O(log n) | O(log n) for the min |

## Sorting costs
| Sort | Average | Worst | Extra space | Stable |
|---|---|---|---|---|
| Selection | O(n^2) | O(n^2) | O(1) | no |
| Insertion | O(n^2) | O(n^2) | O(1) | yes |
| Bubble | O(n^2) | O(n^2) | O(1) | yes |
| Merge | O(n log n) | O(n log n) | O(n) | yes |
| Quick | O(n log n) | O(n^2) | O(log n) average | no |
| Heap | O(n log n) | O(n log n) | O(1) | no |
| Counting | O(n + k) | O(n + k) | O(n + k) | yes |

## C++ versions
| Concept | Standard library |
|---|---|
| Vector | `std::vector` |
| Doubly linked list | `std::list` |
| Stack, queue, deque | `std::stack`, `std::queue`, `std::deque` |
| Hash table | `std::unordered_map`, `std::unordered_set` |
| Ordered map | `std::map`, `std::set` |
| Priority queue (largest first) | `std::priority_queue` |

## Key takeaways
- Pick the structure by the operation you do most often.
- Simple and correct comes first. Then find the repeated work and remove it.
- Test empty, one item, duplicates and the largest size every time.
- Dijkstra needs non-negative weights, and binary search needs sorted data. Check an algorithm's requirements before using it.

## Not sure about
- Garbage collection, encryption, database modeling and intelligent systems: named in one past student's repository, not covered here
- The exact topics, order and assignments in this student's section: no syllabus was found

## Where this goes next
- [Cs 443 Fundamentals of Database Systems](../Cs443%20Fundamentals%20of%20Database%20Systems/Cs%20443%20Fundamentals%20of%20Database%20Systems.md): hashing and B-trees on disk
- [Cs 436 Intro to Networking](../Cs436%20Intro%20to%20Networking/Cs%20436%20Intro%20to%20Networking.md): shortest paths for routing
- [Cs 471 Intro to AI](../Cs471%20Intro%20to%20AI/Cs%20471%20Intro%20to%20AI.md): heuristics and search

## Sources used for the topic list
- [CSUSM catalog: CS 311](https://catalog.csusm.edu/preview_course_nopop.php?catoid=10&coid=36483)
- Past CSUSM students' repositories: [one](https://github.com/charmas3r/cs311-data_structures), [two](https://github.com/isaychris/CS311)
- [ACM CS2023 core algorithm topics](https://csed.acm.org/?p=1364)
- [Georgia Tech CS 1332](https://fa26.cs1332.cc/)
- [Stanford CS 161](https://stanford-cs161.github.io/winter2026/lectures/)
- [UCSD CSE 100](https://cseweb.ucsd.edu/classes/fa15/cse100-a/) and [UCSD CSE 101](https://cseweb.ucsd.edu/~dakane/CSE101/)
