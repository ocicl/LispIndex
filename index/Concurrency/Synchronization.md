# Concurrency: Synchronization

6 libraries

---

## bt-semaphore

**System Name:** `bt-semaphore`

**Purpose:** Simple semaphore implementation for bordeaux-threads inspired by SBCL's semaphore.

**Why Use It:**
- **Cross-Implementation**: Works across different Common Lisp implementations via bordeaux-threads
- **Blocking Operations**: wait-on-semaphore with optional timeout
- **Non-Blocking**: try-semaphore for immediate attempts
- **Thread Coordination**: Signal multiple waiting threads at once
- **Introspection**: Query semaphore count and number of waiters

**Best For:** Thread synchronization, resource pools, producer-consumer patterns, or rate limiting.

**Note:** OBSOLETE! Use bordeaux-threads built-in semaphores (available since 0.8.6) instead. MIT license. Kept for historical/compatibility purposes only.

**ocicl recipes:** [bt-semaphore](https://github.com/ocicl/bt-semaphore/blob/master/README.org)

**ocicl registry names:** `bt-semaphore`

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


## metalock

**System Name:** `metalock`

**Purpose:** A metaclass that provides automatic per-slot locking for parallel systems.

**Why Use It:**
- **Thread Safety**: Automatic slot-level locking
- **Metaclass**: MOP-based metaclass for concurrent access
- **Reader/Writer Locks**: Efficient read/write lock support
- **Parallel Programming**: Simplify multithreaded code
- **Automatic Locking**: Locks acquired automatically on slot access
- **Bordeaux-Threads**: Cross-implementation threading
- **Fine-Grained**: Per-slot rather than per-object locking

**Best For:** Multithreaded applications requiring automatic synchronization, concurrent data structures, or parallel systems with shared state.

**ocicl recipes:** [metalock](https://github.com/ocicl/metalock/blob/master/README.org)

**ocicl registry names:** `metalock`

---


## cl-rwlock

**System Name:** `rwlock`

**Purpose:** Read-write lock implementation copied from Go.

**Why Use It:**
- **Reader Locking**: Lock-free when there are only readers
- **Writer Preference**: Writers are preferred
- **Go Origin**: Copied from Go's read-write lock

**Best For:** Sharing data among many reader threads with occasional writers.

**Note:** Supports Allegro, CCL, ECL, LispWorks, Mezzano and SBCL only, and is lightly tested on SBCL on Linux.

**Upstream:** [Project source](https://github.com/atgreen/cl-rwlock)

**ocicl recipes:** [cl-rwlock](https://github.com/ocicl/cl-rwlock/blob/master/README.org)

**ocicl registry names:** `rwlock`

---


## thread.comm.rendezvous

**System Name:** `thread.comm.rendezvous`

**Purpose:** Rendezvous thread synchronization.

**Why Use It:**
- **CSP Channels**: CSP style inter-thread communication channel
- **Call And Accept**: `call-rendezvous` sends a value and `accept-rendezvous` receives it, optionally with a `:reply`
- **MT-Safe**: All API functions are MT-Safe

**Best For:** Synchronous handoff of values between threads.

**Note:** Currently runs only on SBCL and Clozure CL.

**Upstream:** [Project source](https://github.com/kkazuo/thread.comm.rendezvous)

**ocicl recipes:** [thread.comm.rendezvous](https://github.com/ocicl/thread.comm.rendezvous/blob/master/README.org)

**ocicl registry names:** `thread.comm.rendezvous`

---


## trivial-object-lock

**System Name:** `trivial-object-lock`

**Purpose:** A Common Lisp library that allows locking access to any SYMBOL.

**Why Use It:**
- **Full Locks**: A full lock blocks any access to a symbol
- **Partial Locks**: A partial lock blocks one property, such as a slot of a class instance
- **Concurrent Properties**: Partial locks allow simultaneous access to different properties of the same symbol
- **Lock Macro**: `with-object-lock-held` runs code while holding a lock on an object or property

**Best For:** Best for multi-threaded code that needs per-object or per-slot locking.

**Upstream:** [Project source](https://gitlab.com/ediethelm/trivial-object-lock)

**ocicl recipes:** [trivial-object-lock](https://github.com/ocicl/trivial-object-lock/blob/master/README.org)

**ocicl registry names:** `trivial-object-lock`

---
