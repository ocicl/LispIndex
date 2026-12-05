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

**Note:** Parallel programming library.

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


## cl-flow

**System Name:** `cl-flow`

**Purpose:** Data-flow driven concurrency model for Common Lisp.

**Upstream:** [Project source](https://github.com/borodust/cl-flow)

**ocicl recipes:** [cl-flow](https://github.com/ocicl/cl-flow/blob/master/README.org)

---


## cl-mpi

**System Name:** `cl-mpi`

**Purpose:** MPI bindings for Common Lisp with many useful extras.

**Why Use It:**
- **MPI Bindings**: Convenient CFFI bindings for the Message Passing Interface
- **No Raw Pointers**: Spares the programmer raw memory pointers and mandatory C arguments
- **Tested MPI Variants**: Tested with MPICH, MPICH2, IntelMPI and Open MPI
- **Static Binaries**: README describes deploying applications as statically linked binaries

**Best For:** Writing parallel high-performance computing programs in Lisp that communicate between MPI ranks.

**Note:** Programs must be launched with `mpirun` or `mpiexec`.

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

**Purpose:** High performance computing via JIT-compiled array definitions.

**Why Use It:**
- **JIT Compilation**: Generates code for parallel computers by JIT-compiling array definitions
- **Lazy Evaluation**: Adds parallelism and lazy evaluation to Common Lisp
- **Lazy Array Operations**: Provides `lazy-reshape`, `lazy` and `lazy-reduce` for things like matrix transposition and multiplication

**Best For:** Array and numerical programs that should run in parallel from Common Lisp.

**Note:** The README says it is still under development.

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
