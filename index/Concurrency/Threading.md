# Concurrency: Threading

8 libraries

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


## faster

**System Name:** `faster`

**Purpose:** Pure Common Lisp library for parsing FASTQ files and multithreading their processing.

**Upstream:** [Project source](https://github.com/sjl/faster)

**ocicl recipes:** [faster](https://github.com/ocicl/faster/blob/main/README.org)

**ocicl registry names:** `faster`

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

**Upstream:** [Project source](https://github.com/kiuma/thread-pool)

**ocicl recipes:** [thread-pool](https://github.com/ocicl/thread-pool/blob/master/README.org)

**ocicl registry names:** `thread-pool`

---
