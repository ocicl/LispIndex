# Concurrency: Coroutines

2 libraries

---

## green-threads

**System Name:** `green-threads`

**Purpose:** Lightweight cooperative multitasking for Common Lisp.

**Why Use It:**
- **Cooperative Multitasking**: User-space threads without OS threads
- **CL-CONT Based**: Uses continuations for yielding
- **Bordeaux-Threads API**: Similar API to Bordeaux-Threads
- **make-thread**: Create lightweight threads
- **thread-yield**: Explicit yielding
- **Simple**: Easy to understand and use
- **No Preemption**: Explicit control over scheduling

**Best For:** Applications needing many lightweight concurrent tasks.

**Note:** Great for coroutine-style programming.

**ocicl recipes:** [green-threads](https://github.com/ocicl/green-threads/blob/master/README.org)

**ocicl registry names:** `green-threads`

---


## cl-coroutine

**System Name:** `cl-coroutine`

**Purpose:** Coroutine implementation built on cl-cont continuations.

**Why Use It:**
- **Cooperative multitasking**: Yield control between coroutines
- **Simple API**: Easy-to-use coroutine primitives
- **Continuation-based**: Built on solid cl-cont foundation

**Best For:** Asynchronous programming, generators, cooperative task scheduling, and state machines.

**Note:** LLGPL license. Version 0.1. By Masayuki Takagi. Requires cl-cont and alexandria.

**ocicl recipes:** [cl-coroutine](https://github.com/ocicl/cl-coroutine/blob/master/README.org)

**ocicl registry names:** `cl-coroutine`

---
