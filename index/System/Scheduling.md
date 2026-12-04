# System: Scheduling

8 libraries

---

## cl-cron

**System Name:** `cl-cron`

**Purpose:** Cron-like scheduled job execution directly in Common Lisp.

**Why Use It:**
- **In-Process Scheduling**: No external cron daemon needed
- **Cron Syntax**: Familiar minute/hour/day scheduling
- **Simple API**: `make-cron-job`, `start-cron`, `stop-cron`
- **Flexible**: Every N minutes/hours, specific times
- **Pure Lisp**: No external dependencies
- **Easy Integration**: Schedule Lisp functions directly

**Best For:** Scheduled tasks within Lisp applications.

**Note:** Useful for background jobs, periodic tasks, maintenance.

**ocicl recipes:** [cl-cron](https://github.com/ocicl/cl-cron/blob/master/README.org)

**ocicl registry names:** `cl-cron`

---


## clerk

**System Name:** `clerk`

**Purpose:** A cron-like scheduler with sane DSL for Common Lisp.

**Why Use It:**
- **Job Scheduling**: Schedule recurring tasks like Unix cron
- **Clean Syntax**: DSL for expressing time-based schedules
- **Thread Support**: Built on bordeaux-threads for concurrency

**Best For:** Background job scheduling, periodic task execution, automation workflows.

**Note:** MIT License by Petko Tsikov.

**ocicl recipes:** [clerk](https://github.com/ocicl/clerk/blob/master/README.org)

**ocicl registry names:** `clerk`

---


## cl-schedule

**System Name:** `cl-schedule`

**Purpose:** Cron-like scheduling library for Common Lisp.

**Why Use It:**
- **Cron Replacement**: More expressive than traditional cron managers
- **Lisp Expressiveness**: Leverage full Lisp capabilities for scheduling
- **Time Specifications**: Rich time-spec DSL for complex scheduling patterns
- **Threaded Execution**: Built-in dispatcher and scheduler components
- **Local Time Support**: Integration with local-time for time handling

**Best For:** Task scheduling, periodic job execution, automated workflows.

**Note:** MIT License. Subsumes traditional cron with Lisp's expressiveness.

**ocicl recipes:** [cl-schedule](https://github.com/ocicl/cl-schedule/blob/main/README.org)

**ocicl registry names:** `cl-schedule`

---


## cl-cronexpr

**System Name:** `cl-cronexpr`

**Purpose:** Timezone-correct cron expression parsing and scheduling (next/most-recent) for Common Lisp.

**Upstream:** [Project source](https://github.com/atgreen/cl-cronexpr)

**ocicl recipes:** [cl-cronexpr](https://github.com/ocicl/cl-cronexpr/blob/main/README.org)

**ocicl registry names:** `cl-cronexpr`

---


## rate-monotonic

**System Name:** `rate-monotonic`

**Purpose:** A periodic thread scheduling library.

**Upstream:** [Project source](https://github.com/npatrick04/rate-monotonic)

**ocicl recipes:** [rate-monotonic](https://github.com/ocicl/rate-monotonic/blob/master/README.org)

**ocicl registry names:** `rate-monotonic`

---


## scheduler

**System Name:** `scheduler`

**Purpose:** Extensible Scheduler written in Common Lisp.

**Upstream:** [Project source](https://github.com/endsec/scheduler)

**ocicl recipes:** [scheduler](https://github.com/ocicl/scheduler/blob/master/README.org)

**ocicl registry names:** `scheduler`

---


## simple-tasks

**System Name:** `simple-tasks`

**Purpose:** A very simple task scheduling framework.

**Upstream:** [Project source](https://codeberg.org/shinmera/simple-tasks)

**ocicl recipes:** [simple-tasks](https://github.com/ocicl/simple-tasks/blob/master/README.org)

**ocicl registry names:** `simple-tasks`

---


## trivial-timer

**System Name:** `trivial-timer`

**Purpose:** A Common Lisp library that allows for easy scheduling of tasks (functions).

**Upstream:** [Project source](https://gitlab.com/ediethelm/trivial-timer)

**ocicl recipes:** [trivial-timer](https://github.com/ocicl/trivial-timer/blob/master/README.org)

**ocicl registry names:** `trivial-timer`

---
