# Concurrency: Parallelism

7 libraries

---

## lparallel

**System Name:** `lparallel`

**Purpose:** Library for parallel programming in Common Lisp.

**Why Use It:**
- **Task Submission**: Simple task queue model
- **Fine-Grained Parallelism**: Constructs for detailed parallelization
- **Parallel Operations**: parallel map, reduce, sort, remove, etc.
- **Promises/Futures**: Async evaluation constructs
- **Computation Trees**: Parallelize interconnected tasks
- **FIFO Queues**: Bounded and unbounded queues
- **Priority Tasks**: High and low priority
- **Timeouts**: Integrated timeout support
- **Task Killing**: Kill tasks by category
- **Widely Compatible**: Works on ABCL, Allegro, CCL, LispWorks, SBCL

**Best For:** Parallel programming and concurrent task execution.

**Note:** Very comprehensive parallel programming library.

**ocicl recipes:** [lparallel](https://github.com/ocicl/lparallel/blob/master/README.org)

**ocicl registry names:** `lparallel`

---


## cl-parallel

**System Name:** `cl-parallel`

**Purpose:** API for easy parallelism based on bordeaux-threads.

**Why Use It:**
- **Futures**: Lazy evaluation with thread spawning
- **Parallel Map**: par-map, par-map-chunked for list processing
- **Parallel Predicates**: par-some, par-every, par-find-if
- **Map-Reduce**: par-map-reduce for parallel reduction
- **Read Macro**: #! for realizing futures
- **Configurable**: Control max threads and sleep time

**Best For:** CPU-bound computations, data processing, concurrent operations.

**Note:** Standard license. Based on bordeaux-threads, tested on SBCL.

**ocicl recipes:** [cl-parallel](https://github.com/ocicl/cl-parallel/blob/master/README.org)

**ocicl registry names:** `cl-parallel`

---


## parallel

**System Name:** (Not found in ocicl)

**Purpose:** Library not found in ocicl distribution (see cl-parallel, lparallel).

**Why Use It:**
- **Not Available**: This library was not found in the ocicl directory
- **Alternatives Available**: Use lparallel or cl-parallel instead
- **Verification Needed**: May be aliased to another library

**Best For:** Unknown - library not documented. Consider lparallel for parallel processing.

**Note:** Not found in ocicl distribution. See lparallel or cl-parallel.

---


## cl-mpi

**System Name:** `cl-mpi`

**Purpose:** MPI bindings for Common Lisp with many useful extras.

**Upstream:** [Project source](https://github.com/marcoheisig/cl-mpi)

**ocicl recipes:** [cl-mpi](https://github.com/ocicl/cl-mpi/blob/master/README.org)

---


## pcall

**System Names:** `pcall`, `pcall-queue`

**Purpose:** A Common Lisp parallelization library.

**Upstream:** [Project source](https://github.com/marijnh/pcall)

**ocicl recipes:** [pcall](https://github.com/ocicl/pcall/blob/master/README.org)

**ocicl registry names:** `pcall`, `pcall-queue`

---


## Petalisp

**System Names:** `petalisp`, `petalisp.utilities`

**Purpose:** Elegant High Performance Computing.

**Upstream:** [Project source](https://github.com/marcoheisig/Petalisp)

**ocicl recipes:** [Petalisp](https://github.com/ocicl/Petalisp/blob/master/README.org)

**ocicl registry names:** `petalisp`, `petalisp.utilities`

---


## simple-parallel-tasks

**System Name:** `simple-parallel-tasks`

**Purpose:** Simple parallel task execution library.

**Upstream:** [Project source](https://codeberg.org/glv/simple-parallel-tasks)

**ocicl recipes:** [simple-parallel-tasks](https://github.com/ocicl/simple-parallel-tasks/blob/master/README.org)

**ocicl registry names:** `simple-parallel-tasks`

---
