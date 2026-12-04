# Concurrency: Primitives

4 libraries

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


## clj-con

**System Name:** `clj-con`

**Purpose:** Clojure-style concurrency operations (future, promise, atom, etc.) for Common Lisp.

**Why Use It:**
- **Clojure Concurrency**: future, promise, deref, deliver, atom operations
- **Cross-Platform**: Works with bordeaux-threads on multiple implementations
- **Compare-and-Swap**: Uses atomics package when available
- **Well-Tested**: Comprehensive test suite across SBCL, CCL, ABCL

**Best For:** Concurrent programming, async operations, thread coordination.

**Note:** Implements Clojure concurrency model on top of bordeaux-threads.

**ocicl recipes:** [clj-con](https://github.com/ocicl/clj-con/blob/master/README.org)

**ocicl registry names:** `clj-con`

---


## cl-flow

**System Name:** `cl-flow`

**Purpose:** Data-flow driven concurrency model for Common Lisp.

**Upstream:** [Project source](https://github.com/borodust/cl-flow)

**ocicl recipes:** [cl-flow](https://github.com/ocicl/cl-flow/blob/master/README.org)

---


## stmx

**System Name:** `stmx`

**Purpose:** Composable Transactional Memory.

**Upstream:** [Project source](https://github.com/cosmos72/stmx)

**ocicl recipes:** [stmx](https://github.com/ocicl/stmx/blob/master/README.org)

**ocicl registry names:** `stmx`

---
