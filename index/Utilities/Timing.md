# Utilities: Timing

4 libraries

---

## trivial-timeout

**System Name:** `trivial-timeout`

**Purpose:** OS and implementation independent access to timeouts.

**Why Use It:**
- **Portable Timeouts**: Works across implementations
- **with-timeout**: Simple timeout macro
- **OS Independent**: Abstracts OS-specific timeout mechanisms

**Best For:** Portable timeout functionality.

**Note:** Unmaintained but still useful. MIT license.

**ocicl recipes:** [trivial-timeout](https://github.com/ocicl/trivial-timeout/blob/master/README.org)

**ocicl registry names:** `trivial-timeout`

---


## cl-stopwatch

**System Name:** `cl-stopwatch`

**Purpose:** Timing utilities with stopwatches and progress indicators.

**Why Use It:**
- **Timing**: with-stopwatch macro for easy timing
- **Stopwatch Functions**: Start, read, reset, stop operations
- **Progress Tasks**: Show nested progress with timing
- **TIME* Macro**: Force compilation before timing
- **Pretty Output**: Formatted progress messages with indentation

**Best For:** Benchmarking, performance analysis, long-running tasks, user feedback.

**Note:** Clean API for timing and progress indication. By Robert Smith.

**ocicl recipes:** [cl-stopwatch](https://github.com/ocicl/cl-stopwatch/blob/master/README.org)

**ocicl registry names:** `cl-stopwatch`

---


## exponential-backoff

**System Name:** `exponential-backoff`

**Purpose:** An implementation of the exponential backoff algorithm.

**Why Use It:**
- **Retry Logic**: Implement exponential backoff for retry operations
- **Network Resilience**: Handle temporary failures gracefully
- **No Dependencies**: Pure Common Lisp implementation
- **Simple Algorithm**: Classic exponential backoff implementation

**Best For:** Network applications, API clients, retry mechanisms.

**Note:** Licensed under MIT. Author: death.

**ocicl recipes:** [exponential-backoff](https://github.com/ocicl/exponential-backoff/blob/master/README.org)

**ocicl registry names:** `exponential-backoff`

---


## timer-wheel

**System Name:** `timer-wheel`

**Purpose:** A timer wheel implementation with BORDEAUX-THREADS backend.

**Why Use It:**
- **Timer Wheel**: Efficient timer scheduling
- **Timeouts**: Schedule callbacks
- **Bordeaux Threads**: Portable threading
- **Tick-Based**: Tick-based timer routines run by a background thread
- **MIT License**: Permissive license

**Best For:** Applications needing efficient management of large numbers of timers or scheduled callbacks.

**ocicl recipes:** [timer-wheel](https://github.com/ocicl/timer-wheel/blob/main/README.org)

**ocicl registry names:** `timer-wheel`

---
