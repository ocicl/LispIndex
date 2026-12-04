# Concurrency: Futures

3 libraries

---

## cl-async-future

**System Name:** `cl-async-future`

**Purpose:** Standalone futures/promises library (originally from cl-async).

**Why Use It:**
- **Futures/Promises**: Asynchronous computation results
- **Standalone**: No dependency on full cl-async
- **Chaining**: Chain future computations
- **Error Handling**: Error propagation through futures
- **Well-Tested**: Originally part of cl-async

**Best For:** Applications needing futures/promises without full async framework.

**ocicl recipes:** [cl-async-future](https://github.com/ocicl/cl-async-future/blob/master/README.org)

**ocicl registry names:** `cl-async-future`

---


## eager-future2

**System Name:** `eager-future2`

**Purpose:** Parallel programming library providing futures/promises synchronization mechanism.

**Why Use It:**
- **Multiple Strategies**: Choose :lazy, :speculative, or :eager computation strategies
- **Transparent Errors**: Conditions and restarts proxied across thread boundaries
- **Automatic Cleanup**: Garbage-collected futures release thread resources automatically
- **Composable Primitives**: PAND, POR, PLET, and other high-level parallel constructs
- **Select Operations**: Wait for first-ready future from a set
- **Force Mechanism**: Abort ongoing computation and install specific values

**Best For:** Parallel computation, concurrent tasks, speculative execution, lazy evaluation with parallelism.

**Note:** LGPL-3.0-or-later license. By Vladimir Sedach. Unifies parallel and lazy evaluation with excellent resource management.

**ocicl recipes:** [eager-future2](https://github.com/ocicl/eager-future2/blob/master/README.org)

**ocicl registry names:** `eager-future2`

---


## trivial-wish

**System Name:** `trivial-wish`

**Purpose:** A wish is a request for a later computation.

**Upstream:** [Project source](https://github.com/stacksmith/trivial-wish)

**ocicl recipes:** [trivial-wish](https://github.com/ocicl/trivial-wish/blob/master/README.org)

**ocicl registry names:** `trivial-wish`

---
