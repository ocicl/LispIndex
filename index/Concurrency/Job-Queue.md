# Concurrency: Job-Queue

5 libraries

---

## cl-simple-concurrent-jobs

**System Name:** `cl-simple-concurrent-jobs`

**Purpose:** Simple API for running concurrent jobs.

**Why Use It:**
- **Job Executor**: Thread pool for concurrent task execution
- **Result Collection**: Gather all job results with join-results
- **Error Handling**: Errors don't crash executor, return nil results
- **Configurable Threads**: Set number of worker threads
- **Dynamic Jobs**: Add jobs to running executor
- **Simple API**: Minimal interface for common concurrency patterns

**Best For:** Parallel processing, batch jobs, concurrent task execution.

**Note:** MIT License. Focus on simplicity over advanced features.

**ocicl recipes:** [cl-simple-concurrent-jobs](https://github.com/ocicl/cl-simple-concurrent-jobs/blob/master/README.org)

**ocicl registry names:** `cl-simple-concurrent-jobs`

---


## legion-20240503-281dba5

**System Name:** `legion`

**Purpose:** Simple worker threads with a queue.

**Why Use It:**
- **Worker Threads**: Thread pool management
- **Task Queue**: Queue-based task distribution
- **Simple API**: Easy to use interface
- **Logging**: Vom integration for logging

**Best For:** Concurrent task processing, thread pools, background jobs.

**Note:** Licensed under BSD 3-Clause. Author: Eitaro Fukamachi. Version 0.1.1.

**ocicl recipes:** [legion](https://github.com/ocicl/legion/blob/master/README.org)

**ocicl registry names:** `legion`

---


## cl-work-queue

**System Name:** `cl-work-queue`

**Purpose:** Keyed, lane-limited background work queues for Common Lisp.

**Upstream:** [Project source](https://github.com/atgreen/cl-work-queue)

**ocicl recipes:** [cl-work-queue](https://github.com/ocicl/cl-work-queue/blob/main/README.org)

**ocicl registry names:** `cl-work-queue`

---


## cl-workflow

**System Name:** `cl-workflow`

**Purpose:** A Common Lisp durable workflow engine.

**Upstream:** [Project source](https://github.com/atgreen/cl-workflow)

**ocicl recipes:** [cl-workflow](https://github.com/ocicl/cl-workflow/blob/main/README.org)

---


## psychiq

**System Name:** `psychiq`

**Purpose:** Background job processing for Common Lisp.

**Upstream:** [Project source](https://github.com/fukamachi/psychiq)

**ocicl recipes:** [psychiq](https://github.com/ocicl/psychiq/blob/master/README.org)

**ocicl registry names:** `psychiq`

---
