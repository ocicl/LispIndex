# Concurrency: Threading

10 libraries

---

## bordeaux-threads

**System Name:** `bordeaux-threads`

**Purpose:** Portable Common Lisp threading library.

**Why Use It:**
- **Portable Threading**: Works across all major CL implementations
- **Essential Primitives**: Threads, mutexes, semaphores, condition variables
- **Atomic Operations**: Some atomic operation support
- **Standard Library**: De facto standard for threading in CL
- **Well-Documented**: Comprehensive manual and documentation

**Best For:** Every project requiring threading - this is the standard threading library for Common Lisp.

**Note:** One of the most fundamental portable libraries in the CL ecosystem.

**ocicl recipes:** [bordeaux-threads](https://github.com/ocicl/bordeaux-threads/blob/main/README.org)

**ocicl registry names:** `bordeaux-threads`

---


## affinity

**System Name:** `affinity`

**Purpose:** Library for controlling CPU affinity of threads and processes.

**Why Use It:**
- **Performance Tuning**: Pin threads to specific CPU cores for better cache locality
- **NUMA Optimization**: Control thread placement on NUMA systems
- **Real-Time Systems**: Ensure critical threads run on dedicated cores
- **Benchmarking**: Isolate workloads to specific CPUs for consistent measurements

**Best For:** High-performance computing, real-time systems, performance optimization, parallel processing.

**Note:** Platform-specific. Part of more-cffi utilities. Unix/Linux focused.

---


## moira

**System Name:** `moira`

**Purpose:** Monitor and restart background threads.

**Why Use It:**
- **Thread Monitoring**: Monitor background thread health
- **Auto-Restart**: Automatically restart crashed threads
- **Thread IDs**: Support for thread identification
- **Linux Support**: Enhanced Linux thread ID support with Osicat
- **Lightweight Option**: Light version without Osicat dependency
- **Error Handling**: Graceful thread failure handling
- **Garbage Collection**: Uses trivial-garbage for cleanup

**Best For:** Long-running applications needing robust background thread management with automatic recovery from failures.

**ocicl recipes:** [moira](https://github.com/ocicl/moira/blob/master/README.org)

**ocicl registry names:** `moira`

---


## patron

**System Name:** `patron`

**Purpose:** A compact thread pool implementation.

**Why Use It:**
- **Thread Pooling**: Efficient thread pool management
- **Job Queue**: Queue-based job distribution
- **Worker Threads**: Configurable worker pool
- **Timeouts**: Job timeout support
- **Semaphores**: Synchronization primitives
- **Bordeaux Threads**: Portable threading
- **Resource Management**: Efficient thread reuse
- **Simple API**: Easy thread pool creation and use

**Best For:** Applications requiring concurrent task processing with controlled thread usage and resource management.

**ocicl recipes:** [patron](https://github.com/ocicl/patron/blob/master/README.org)

**ocicl registry names:** `patron`

---


## trivial-main-thread

**System Name:** `trivial-main-thread`

**Purpose:** Compatibility library to run things in the main thread.

**Why Use It:**
- **Main Thread**: Execute on main thread
- **GUI Support**: Required for some GUI libraries
- **Bordeaux Threads**: Portable threading
- **Call on Main**: Callback execution
- **Documentation Utils**: Well documented
- **Zlib License**: Very permissive

**Best For:** GUI applications or libraries requiring specific operations to run on the main thread.

**ocicl recipes:** [trivial-main-thread](https://github.com/ocicl/trivial-main-thread/blob/master/README.org)

**ocicl registry names:** `trivial-main-thread`

---


## trivial-monitored-thread

**System Name:** `trivial-monitored-thread`

**Purpose:** Trivial Monitored Thread offers a very simple (aka trivial) way of spawning threads and being informed when one any of them crash and die.

**Why Use It:**
- **Thread Monitoring**: Monitor thread crashes
- **Crash Detection**: Notification on thread death
- **Log4CL**: Logging integration
- **Iterate**: Iteration support
- **Trivial Utilities**: Utility support
- **MIT License**: Permissive license

**Best For:** Multi-threaded applications needing to detect and handle thread crashes for reliability.

**ocicl recipes:** [trivial-monitored-thread](https://github.com/ocicl/trivial-monitored-thread/blob/master/README.org)

**ocicl registry names:** `trivial-monitored-thread`

---


## cl-muth

**System Name:** `cl-muth`

**Purpose:** Multithreading utilities for Common Lisp.

**Why Use It:**
- **Thread Pool**: Simple conventional thread pool
- **Blocking Queue**: Queue with thread-blocking reads and writes
- **Scheduler**: Schedules tasks at a given time or at intervals
- **Sync Primitives**: Includes `latch`, `guarded-reference` and `spin-lock`
- **Atomic Counter**: Thread-safe counter with atomic increment and decrement

**Best For:** Multithreaded programs that need small concurrency building blocks in one library.

**Note:** `atomic-counter` and `spin-lock` are efficient only on SBCL and CCL and fall back to blocking operations elsewhere.

**Upstream:** [Project source](https://github.com/borodust/cl-muth)

**ocicl recipes:** [cl-muth](https://github.com/ocicl/cl-muth/blob/master/README.org)

**ocicl registry names:** `cl-muth`

---


## cl-threadpool

**System Name:** `cl-threadpool`

**Purpose:** Thread pool implementation for Common Lisp.

**Upstream:** [Project source](https://github.com/Frechmatz/cl-threadpool)

**ocicl recipes:** [cl-threadpool](https://github.com/ocicl/cl-threadpool/blob/master/README.org)

**ocicl registry names:** `cl-threadpool`

---


## portable-threads

**System Name:** `portable-threads`

**Purpose:** Portable threads API for Common Lisp (from GBBopen project).

**Upstream:** [Project source](https://github.com/binghe/portable-threads)

**ocicl recipes:** [portable-threads](https://github.com/ocicl/portable-threads/blob/master/README.org)

**ocicl registry names:** `portable-threads`

---


## thread-pool

**System Name:** `thread-pool`

**Purpose:** A simple Common Lisp thread pool.

**Why Use It:**
- **Fixed Thread Count**: Asynchronous computation using only a fixed number of threads
- **Avoids Thread Churn**: Motivated by thread creation being heavy and too many threads hurting performance
- **Pool API**: Create with `make-thread-pool` and run with `start-pool`

**Best For:** Running many small asynchronous tasks on a bounded number of threads.

**Upstream:** [Project source](https://github.com/kiuma/thread-pool)

**ocicl recipes:** [thread-pool](https://github.com/ocicl/thread-pool/blob/master/README.org)

**ocicl registry names:** `thread-pool`

---
