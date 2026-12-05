# Data-Structures: Heaps

6 libraries

---

## binomial-heap

**System Name:** `binomial-heap`

**Purpose:** Compact implementation of the binomial heap data structure.

**Why Use It:**
- **Logarithmic Operations**: O(log n) time for insertion, extremum access, and extraction
- **Union Support**: Efficient heap merging with O(log n) complexity
- **Flexible Ordering**: Supports custom comparison functions for min or max heaps
- **Lazy Delete**: Supports decrease/increase key operations through hash table indirection
- **Generic Elements**: Can store any comparable data type

**Best For:** Priority queues, heap-based algorithms, mergeable heaps, scheduling systems requiring efficient min/max extraction.

**Note:** BSD License. Decrease-key operations use hash table indirection to maintain O(log n) complexity.

**ocicl recipes:** [binomial-heap](https://github.com/ocicl/binomial-heap/blob/master/README.org)

**ocicl registry names:** `binomial-heap`

---


## heap

**System Name:** `heap`

**Purpose:** Binary heap implementation for priority queues and efficient min/max operations.

**Why Use It:**
- **Priority Queue**: O(log n) insertion and O(log n) extraction of min/max elements
- **Custom Comparisons**: User-defined test functions (like sort predicates) for flexible ordering
- **Key Extraction**: Optional key function to extract sortable values from complex objects
- **Any Sequence Initialization**: Create heaps from lists, vectors, or any sequence
- **Simple API**: heap-push, heap-pop, heap-peek, heap-flush operations

**Best For:** Priority queues, event scheduling, Dijkstra's algorithm, A* pathfinding, task scheduling.

**ocicl recipes:** [heap](https://github.com/ocicl/heap/blob/master/README.org)

**ocicl registry names:** `heap`

---


## minheap

**System Name:** `minheap`

**Purpose:** Various heap/priority queue data structures.

**Why Use It:**
- **Priority Queues**: Multiple priority queue implementations
- **Binary Heap**: Classic binary heap
- **Fibonacci Heap**: Fibonacci heap with better amortized complexity
- **Pairing Heap**: Multiple pairing heap variants
- **Rank-Pairing Heap**: Rank-pairing heap implementation
- **Splay Heap**: Self-adjusting heap
- **Violation Heap**: Violation heap structure
- **Performance Options**: Choose implementation by performance needs

**Best For:** Algorithms requiring priority queues, graph algorithms (Dijkstra, Prim), task scheduling, or performance-critical queue operations.

**ocicl recipes:** [minheap](https://github.com/ocicl/minheap/blob/master/README.org)

**ocicl registry names:** `minheap`

---


## pileup

**System Name:** `pileup`

**Purpose:** A portable, performant, and thread-safe binary heap / priority queue.

**Why Use It:**
- **Priority Queue**: Efficient priority queue implementation
- **Binary Heap**: Classic binary heap data structure
- **Thread-Safe**: Concurrent access support
- **Performance**: Optimized for speed
- **Portable**: Works on multiple implementations
- **Bordeaux Threads**: Thread safety via bordeaux-threads (non-SBCL)
- **MIT License**: Permissive license
- **Simple API**: Easy to use priority queue

**Best For:** Applications requiring priority queues, task scheduling, or any use case needing efficient min/max heap operations with thread safety.

**ocicl recipes:** [pileup](https://github.com/ocicl/pileup/blob/master/README.org)

**ocicl registry names:** `pileup`

---


## bodge-heap

**System Name:** `bodge-heap`

**Purpose:** Heap data structure utilities for Common Lisp.

**Upstream:** [Project source](https://github.com/borodust/bodge-heap)

**ocicl recipes:** [bodge-heap](https://github.com/ocicl/bodge-heap/blob/master/README.org)

**ocicl registry names:** `bodge-heap`

---


## yah

**System Name:** `yah`

**Purpose:** A heap data structure for Common Lisp.

**Why Use It:**
- **Heap**: `heap` class and `make-heap` constructor
- **Custom Ordering**: `make-heap` takes a predicate that decides which value pops first
- **Finger Class**: Provides a `finger` class

**Best For:** Best for priority-queue style heaps ordered by a predicate.

**Upstream:** [Project source](https://gitlab.com/Aksej/yah)

**ocicl recipes:** [yah](https://github.com/ocicl/yah/blob/master/README.org)

**ocicl registry names:** `yah`

---
