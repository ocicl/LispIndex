# Data-Structures: Queues

11 libraries

---

## cl-speedy-queue

**System Name:** `cl-speedy-queue`

**Purpose:** Portable, non-consing, optimized queue implementation.

**Why Use It:**
- **Fast**: Optimized for performance
- **Non-Consing**: Doesn't allocate during normal operations
- **Portable**: Works across CL implementations
- **Simple API**: Standard queue operations (enqueue, dequeue, peek)
- **Fixed Size**: Pre-allocated queues
- **ChanL Origin**: Originally from the ChanL library

**Best For:** High-performance applications requiring fast, allocation-free queues.

**ocicl recipes:** [cl-speedy-queue](https://github.com/ocicl/cl-speedy-queue/blob/master/README.org)

**ocicl registry names:** `cl-speedy-queue`

---


## damn-fast-priority-queue

**System Name:** `damn-fast-priority-queue` or `damn-fast-stable-priority-queue`

**Purpose:** Heap-based priority queue optimized for speed.

**Why Use It:**
- **Extremely Fast**: Optimized for hot loops and game engines
- **Two Variants**: Unstable (faster) or stable (FIFO for equal priorities)
- **Unbounded**: Auto-expanding storage (or bounded with error on full)
- **Simple Vectors**: Uses specialized simple vectors for performance
- **Not Thread-Safe**: Single-threaded use
- **32-bit Priorities**: `(unsigned-byte 32)` priorities

**Best For:** Performance-critical code requiring priority queues (game engines, simulations).

**Note:** Created for game engine hot loops.

**ocicl recipes:** [damn-fast-priority-queue](https://github.com/ocicl/damn-fast-priority-queue/blob/master/README.org)

**ocicl registry names:** `damn-fast-priority-queue`

---


## fast-mpsc-queue

**System Name:** `fast-mpsc-queue`

**Purpose:** Multi-Producer Single-Consumer queue implementation.

**Why Use It:**
- **Lock-Free**: High-performance concurrent queue
- **MPSC Pattern**: Multiple producers, single consumer
- **Beautiful Algorithm**: Based on "Non-intrusive MPSC node-based queue"
- **Actor Systems**: Designed for high-performance Actor implementations
- **SBCL x86-64**: Optimized for specific platform

**Best For:** Actor systems, concurrent programming, message passing.

**Note:** SBCL x86-64 only. Ideal for building actor frameworks.

**ocicl recipes:** [fast-mpsc-queue](https://github.com/ocicl/fast-mpsc-queue/blob/master/README.org)

**ocicl registry names:** `fast-mpsc-queue`

---


## safe-queue

**System Name:** `safe-queue`

**Purpose:** Thread-safe queues and mailboxes with uniform interface.

**Why Use It:**
- **Thread-Safe**: Concurrent queue/mailbox operations
- **Uniform Interface**: Same API across implementations
- **Implementation Aware**: Uses sb-concurrency on SBCL, lparallel on others
- **Timeouts**: mailbox-receive-message with :timeout support
- **Non-Blocking**: mailbox-receive-message-no-hang for polling
- **Simple API**: make-mailbox, send-message, receive-message

**Best For:** Multi-threaded applications, concurrent message passing, work queues.

**Note:** Automatically selects best implementation for your Common Lisp.

**ocicl recipes:** [safe-queue](https://github.com/ocicl/safe-queue/blob/master/README.org)

**ocicl registry names:** `safe-queue`

---


## jpl-queues-0.1

**System Name:** `jpl-queues`

**Purpose:** A few different kinds of queues, with optional multithreading synchronization.

**Why Use It:**
- **Queue Varieties**: Bounded FIFO, unbounded FIFO, lossy bounded, random queues
- **Thread-Safe**: Optional synchronization support
- **Flexible**: Multiple queue implementation strategies
- **Utility Library**: Depends on jpl-util

**Best For:** Concurrent programming, producer-consumer patterns, task queues, thread coordination.

**Note:** Licensed under ISC-style permissive. Author: J.P. Larocque. Version 0.1.

**ocicl recipes:** [jpl-queues](https://github.com/ocicl/jpl-queues/blob/main/README.org)

**ocicl registry names:** `jpl-queues`

---


## queues

**System Name:** `queues`

**Purpose:** A package of queue data structures.

**Why Use It:**
- **Queue Interface**: Unified API for different queue types
- **Simple Queue**: Basic FIFO queue implementation
- **Priority Queue**: Priority-based queue operations
- **Concurrent Queues**: Thread-safe queue variants (cqueue)
- **Flexible**: Choose implementation based on needs
- **Clean API**: Simple interface for queue operations

**Best For:** Task scheduling, message passing, breadth-first algorithms, or any application requiring queue data structures.

**ocicl recipes:** [queues](https://github.com/ocicl/queues/blob/master/README.org)

**Additional ASDF systems:** `queues.simple-queue`, `queues.simple-cqueue`, `queues.priority-queue`, `queues.priority-cqueue`

**ocicl registry names:** `queues`, `queues.priority-cqueue`, `queues.priority-queue`, `queues.simple-cqueue`, `queues.simple-queue`

---


## bodge-queue

**System Name:** `bodge-queue`

**Purpose:** Queue data structure utilities for Common Lisp.

**Upstream:** [Project source](https://github.com/borodust/bodge-queue)

**ocicl recipes:** [bodge-queue](https://github.com/ocicl/bodge-queue/blob/master/README.org)

**ocicl registry names:** `bodge-queue`

---


## pettomato-deque

**System Name:** `pettomato-deque`

**Purpose:** Double-ended queue implementations.

**Upstream:** [Project source](https://github.com/austinhaas/pettomato-deque)

**ocicl recipes:** [pettomato-deque](https://github.com/ocicl/pettomato-deque/blob/master/README.org)

**ocicl registry names:** `pettomato-deque`

---


## pettomato-indexed-priority-queue

**System Name:** `pettomato-indexed-priority-queue`

**Purpose:** A binary heap based priority queue implementation with efficient support for find, update, replace, and delete operations.

**Upstream:** [Project source](https://github.com/austinhaas/pettomato-indexed-priority-queue)

**ocicl recipes:** [pettomato-indexed-priority-queue](https://github.com/ocicl/pettomato-indexed-priority-queue/blob/master/README.org)

**ocicl registry names:** `pettomato-indexed-priority-queue`

---


## priority-queue

**System Name:** `priority-queue`

**Purpose:** A priority queue for Common Lisp.

**Upstream:** [Project source](https://github.com/dsorokin/priority-queue)

**ocicl recipes:** [priority-queue](https://github.com/ocicl/priority-queue/blob/master/README.org)

**ocicl registry names:** `priority-queue`

---


## tsqueue

**System Name:** `tsqueue`

**Purpose:** Thread-safe queue for Common Lisp.

**Why Use It:**
- **Thread-Safe FIFO**: Multiple readers and writers can use one queue at once from any number of threads
- **Non-Blocking Sides**: Readers never block writers and writers never block readers
- **Timeouts**: Timeouts limit how long a read blocks
- **Completion Waiting**: Initiator can wait until processing finishes if readers and writers signal when done

**Best For:** Best for passing work between threads through a shared FIFO queue.

**Upstream:** [Project source](https://github.com/plkrueger/tsqueue)

**ocicl recipes:** [tsqueue](https://github.com/ocicl/tsqueue/blob/master/README.org)

**ocicl registry names:** `tsqueue`

---
