# Data-Structures: Binary-Decision-Diagrams

2 libraries

---

## cl-robdd

**System Name:** `cl-robdd`

**Purpose:** Implementation of ROBDD (Reduced Ordered Binary Decision Diagram).

**Why Use It:**
- **Boolean Functions**: Efficient representation of Boolean expressions
- **BDD Algebra**: and, or, not, xor, and-not operations
- **DNF Conversion**: Convert to disjunctive normal form
- **Node Traversal**: BFS and custom walk functions
- **Lazy Evaluation**: Memoized DNF generation

**Best For:** Boolean satisfiability, formal verification, logic optimization, symbolic computation.

**Note:** CLOS-based implementation with factory functions for BDD creation.

**ocicl recipes:** [cl-robdd](https://github.com/ocicl/cl-robdd/blob/master/README.org)

**ocicl registry names:** `cl-robdd`

---


## trivialib.bdd

**System Name:** `trivialib.bdd`

**Purpose:** Binary and zero-suppressed decision diagrams.

**Why Use It:**
- **Decision Diagrams**: Implements ordered binary decision diagrams (BDD) and zero-suppressed BDDs (ZDD)
- **Functional Style**: Functional implementation with pattern matching
- **GC-Aware**: Uses a weak hash table for moderate memory usage
- **Structure-Based**: Built on structures and described as moderately fast

**Best For:** Best for experimenting with BDD and ZDD manipulation of boolean functions and sets.

**Note:** The README lists extensions such as ADD and speed improvements as TODOs.

**Upstream:** [Project source](https://github.com/guicho271828/trivialib.bdd)

**ocicl recipes:** [trivialib.bdd](https://github.com/ocicl/trivialib.bdd/blob/master/README.org)

**ocicl registry names:** `trivialib.bdd`

---
