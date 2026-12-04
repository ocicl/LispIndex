# Concurrency: Lock-Free

3 libraries

---

## luckless

**System Name:** `luckless`

**Purpose:** Lock-free data structures for concurrent programming.

**Why Use It:**
- **Lock-Free**: No mutex contention, better performance
- **Concurrent Access**: Multiple threads without blocking
- **Standard Structures**: Lists, queues, hash tables

**Best For:** High-performance concurrent code, multi-threaded applications, low-latency systems.

**Note:** By Yukari Hafner. zlib license.

**ocicl recipes:** [luckless](https://github.com/ocicl/luckless/blob/master/README.org)

**ocicl registry names:** `luckless`

---


## cl-freelock

**System Name:** `cl-freelock`

**Purpose:** Lock-free concurrency primitives, written in pure Common Lisp.

**Upstream:** [Project source](https://github.com/ItsMeForLua/cl-freelock)

**ocicl recipes:** [cl-freelock](https://github.com/ocicl/cl-freelock/blob/master/README.org)

**ocicl registry names:** `cl-freelock`

---


## dstm-collections

**System Name:** `collex`

**Purpose:** Functional Collections and Lock Free DSTM -- Dynamic Software Transactional Memory after Herlihy, et. al.

**Upstream:** [Project source](https://github.com/danlentz/dstm-collections)

**ocicl recipes:** [dstm-collections](https://github.com/ocicl/dstm-collections/blob/master/README.org)

---
