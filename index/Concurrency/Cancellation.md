# Concurrency: Cancellation

2 libraries

---

## cl-cancel

**System Name:** `cl-cancel`

**Purpose:** Hierarchical cancellation propagation with deadlines, timeouts, and stream integration.

**Why Use It:**
- **Hierarchical Cancellation**: Parent cancellation propagates to all children automatically
- **Deadlines & Timeouts**: Scheduled automatic cancellation with nanosecond precision via min-heap
- **Stream Integration**: Automatic stream closure on cancellation for immediate I/O abort
- **Efficient Waiting**: Semaphore-based blocking (no polling)
- **Thread-Safe**: Lock-free operations where possible, careful lock ordering elsewhere
- **Scalable**: Single timer thread manages thousands of concurrent deadlines

**Best For:** Request-scoped timeouts, hierarchical task cancellation, aborting blocked I/O, any concurrent system needing cooperative cancellation.

**Note:** Inspired by Go's context package. MIT license. Dependencies: bordeaux-threads, atomics, precise-time.

**ocicl recipes:** [cl-cancel](https://github.com/ocicl/cl-cancel/blob/master/README.org)

**ocicl registry names:** `cl-cancel`

---


## cl-context

**System Name:** `cl-context`

**Purpose:** Propagates cancellation, deadlines, and request-scoped values across call chains and threads.

**ocicl registry names:** [`cl-context`](https://github.com/orgs/ocicl/packages/container/package/cl-context)

---
