# Concurrency: Atomics-STM

5 libraries

---

## atomics

**System Name:** `atomics`

**Purpose:** Atomic operations and lock-free data structures.

**Why Use It:**
- **Lock-Free**: Atomic operations for concurrent programming
- **Thread Safety**: Thread-safe operations without locks
- **Performance**: Lock-free algorithms for better concurrency performance
- **Concurrent Data Structures**: Building blocks for concurrent data structures

**Best For:** High-performance concurrent programming requiring atomic operations.

**Note:** Repository has moved to Codeberg (no longer on GitHub).

**ocicl recipes:** [atomics](https://github.com/ocicl/atomics/blob/main/README.org)

**ocicl registry names:** `atomics`

---


## luckless

**System Name:** `luckless`

**Purpose:** Lock-free data structures for concurrent programming.

**Why Use It:**
- **Lock-Free**: No mutex contention, better performance
- **Concurrent Access**: Multiple threads without blocking
- **Standard Structures**: Lists, queues, hash tables

**Best For:** High-performance concurrent code, multi-threaded applications, low-latency systems.

**Note:** By Yukari Hafner. zlib license.

**ocicl recipes:** [luckless](https://github.com/ocicl/luckless/blob/master/README.org)

**ocicl registry names:** `luckless`

---


## cl-freelock

**System Name:** `cl-freelock`

**Purpose:** Lock-free concurrency primitives, written in pure Common Lisp.

**Why Use It:**
- **Lock-Free Queues**: Provides thread-safe, lock-free queues in three types for different concurrency patterns
- **Batch Operations**: Offers batch push and pop operations for bulk throughput
- **Single-Threaded Mode**: Includes an optimization mode for single-threaded use
- **Cross-Platform**: Works on Linux, macOS and Windows
- **Benchmarks**: README includes benchmark tables and a Docker and Jenkins testing and benchmarking pipeline

**Best For:** Multi-threaded programs that need lock-free queues between producer and consumer threads.

**Note:** README says it is not yet available in Quicklisp; clone it into local-projects.

**Upstream:** [Project source](https://github.com/ItsMeForLua/cl-freelock)

**ocicl recipes:** [cl-freelock](https://github.com/ocicl/cl-freelock/blob/master/README.org)

**ocicl registry names:** `cl-freelock`

---


## dstm-collections

**System Name:** `collex`

**Purpose:** Functional Collections and Lock Free DSTM -- Dynamic Software Transactional Memory after Herlihy, et. al.

**Upstream:** [Project source](https://github.com/danlentz/dstm-collections)

**ocicl recipes:** [dstm-collections](https://github.com/ocicl/dstm-collections/blob/master/README.org)

---


## stmx

**System Name:** `stmx`

**Purpose:** Composable Transactional Memory.

**Why Use It:**
- **Transactional Memory**: Composable transactional memory for concurrency instead of lock-based programming
- **Composable Transactions**: Atomic transactions can be combined into larger atomic transactions
- **Commit And Rollback**: Commits when a transaction returns normally and rolls back if it signals an error
- **Parallel Safe**: Transactions run in parallel across threads and re-execute on conflicts
- **Deadlock Freedom**: Memory transactions give freedom from deadlocks and race conditions

**Best For:** Concurrent programs that want atomic, composable memory transactions in place of locks.

**Upstream:** [Project source](https://github.com/cosmos72/stmx)

**ocicl recipes:** [stmx](https://github.com/ocicl/stmx/blob/master/README.org)

**ocicl registry names:** `stmx`

---
