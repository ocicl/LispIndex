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


## legion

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

**Why Use It:**
- **Keyed Lanes**: Each lane has its own concurrency limit, so a stalled lane does not block unrelated lanes
- **Job Coalescing**: A second submission for an active key joins the existing job and all waiters get the same value or condition
- **Safe Callbacks**: Completion callbacks run outside queue locks and a failing callback does not kill a worker
- **Orderly Shutdown**: Stopping refuses new work, fails unstarted jobs, and lets callers wait for running workers
- **Retry Backoff**: Per-key exponential retry backoff with configurable initial delay and maximum

**Best For:** Applications that run keyed background jobs and need per-key concurrency isolation and duplicate-work coalescing.

**Upstream:** [Project source](https://github.com/atgreen/cl-work-queue)

**ocicl recipes:** [cl-work-queue](https://github.com/ocicl/cl-work-queue/blob/main/README.org)

**ocicl registry names:** `cl-work-queue`

---


## cl-workflow

**System Name:** `cl-workflow`

**Purpose:** A Common Lisp durable workflow engine.

**Why Use It:**
- **Crash Survival**: Workflows survive process crashes and resume where they left off via deterministic replay
- **Activity Retries**: Activities declare a retry policy with max attempts, initial interval and backoff coefficient, plus timeouts
- **Declarative Definitions**: `defactivity` defines side effects and `defworkflow` defines deterministic orchestration
- **Signals**: Running workflows can be sent signals with payloads via `signal-workflow`

**Best For:** Long-running multi-step computations such as agentic AI workflows and business process orchestration.

**Upstream:** [Project source](https://github.com/atgreen/cl-workflow)

**ocicl recipes:** [cl-workflow](https://github.com/ocicl/cl-workflow/blob/main/README.org)

---


## psychiq

**System Name:** `psychiq`

**Purpose:** Background job processing for Common Lisp.

**Why Use It:**
- **Background Jobs**: Background job processing for Common Lisp applications, inspired by Ruby's Sidekiq
- **Worker Classes**: Define workers as subclasses of `psy:worker` with a `perform` method
- **Enqueueing Options**: `enqueue`, `enqueue-in-sec` for delayed jobs, and `enqueue-bulk` for many jobs at once
- **Redis Connection**: Connects to a server with `connect-toplevel`, using host and port 6379 in the example

**Best For:** Best for running asynchronous background jobs from a Common Lisp web application.

**Note:** Alpha quality; APIs are likely to change.

**Upstream:** [Project source](https://github.com/fukamachi/psychiq)

**ocicl recipes:** [psychiq](https://github.com/ocicl/psychiq/blob/master/README.org)

**ocicl registry names:** `psychiq`

---
