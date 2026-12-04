# Concurrency: Futures-Promises

6 libraries

---

## blackbird

**System Name:** `blackbird`

**Purpose:** Standalone promise/future implementation for Common Lisp.

**Why Use It:**
- **Promises**: Abstraction for sync and async code
- **Blocking and Non-Blocking**: Handle both synchronously and asynchronously
- **Natural Lisp Style**: Designed to feel natural to Lisp programming
- **Threading Support**: Good for threading operations with delayed results
- **Driver Development**: Ideal for drivers handling both blocking and non-blocking sockets
- **Successor to cl-async-future**: More modern promise implementation

**Best For:** Async programming, driver development, and code requiring promise-based concurrency patterns.

**ocicl recipes:** [blackbird](https://github.com/ocicl/blackbird/blob/main/README.org)

**ocicl registry names:** `blackbird`

---


## cl-async-await

**System Name:** `cl-async-await`

**Purpose:** JavaScript-style async/await for Common Lisp using threads.

**Why Use It:**
- **Async/Await**: Similar to JavaScript async/await but with threads
- **Promise-Based**: Uses promises for async results
- **Error Propagation**: Cross-thread error handling
- **Restart Support**: Propagate restarts back to promises
- **Simple API**: `defun-async`, `lambda-async`, `await` operators

**Best For:** Threaded applications wanting async/await style programming.

**ocicl recipes:** [cl-async-await](https://github.com/ocicl/cl-async-await/blob/master/README.org)

**ocicl registry names:** `cl-async-await`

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


## promise

**System Name:** `promise`

**Purpose:** A simple, independent library implementing a promise mechanism for asynchronous operations.

**Upstream:** [Project source](https://codeberg.org/shinmera/promise)

**ocicl recipes:** [promise](https://github.com/ocicl/promise/blob/master/README.org)

**ocicl registry names:** `promise`

---


## trivial-wish

**System Name:** `trivial-wish`

**Purpose:** A wish is a request for a later computation.

**Why Use It:**
- **Deferred Computation**: Creates wishes as requests for later computation and fulfils them afterwards
- **Batching**: Lets you gather data and run a batch of computations together later
- **Custom Fulfil Methods**: Specialize `wish:fulfil` per wish class; different kinds of wishes can be mixed
- **Quick Definition**: `wish:define` creates a wish class with data slots

**Best For:** Best for delaying or batching computations without keeping track of the data yourself.

**Note:** Not threaded and unrelated to promises.

**Upstream:** [Project source](https://github.com/stacksmith/trivial-wish)

**ocicl recipes:** [trivial-wish](https://github.com/ocicl/trivial-wish/blob/master/README.org)

**ocicl registry names:** `trivial-wish`

---
