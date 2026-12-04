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

**Why Use It:**
- **Cron Parsing**: Parses five-field expressions with lists, ranges, steps, and month and weekday names
- **Macros**: Supports `@yearly`, `@monthly`, `@weekly`, `@daily`, `@hourly` and `@every`
- **Next and Previous**: Finds the next or the most recent matching instant
- **Time Zones**: Reads named zones from TZif v1/v2/v3 files, including recurring POSIX rules
- **RFC 3339**: Formats times with the correct offset at a given instant
- **Input Errors**: Signals a dedicated `invalid-cron-schedule` condition

**Best For:** Scheduling code that must handle daylight-saving transitions and missed runs correctly.

**Upstream:** [Project source](https://github.com/atgreen/cl-cronexpr)

**ocicl recipes:** [cl-cronexpr](https://github.com/ocicl/cl-cronexpr/blob/main/README.org)

**ocicl registry names:** `cl-cronexpr`

---


## rate-monotonic

**System Name:** `rate-monotonic`

**Purpose:** A periodic thread scheduling library.

**Why Use It:**
- **Periodic Scheduling**: Library for scheduling periodic threads
- **RTEMS-Inspired API**: API inspired by the RTEMS Rate Monotonic Manager
- **Period Statistics**: `period-statistics` reports count, missed periods, and min, average and max times
- **Timer Periods**: `rm:period` waits for the next period, such as every 500 milliseconds

**Best For:** Running threads at fixed periods while tracking missed deadlines.

**Note:** GPL licensed.

**Upstream:** [Project source](https://github.com/npatrick04/rate-monotonic)

**ocicl recipes:** [rate-monotonic](https://github.com/ocicl/rate-monotonic/blob/master/README.org)

**ocicl registry names:** `rate-monotonic`

---


## scheduler

**System Name:** `scheduler`

**Purpose:** Extensible Scheduler written in Common Lisp.

**Why Use It:**
- **Cron-Style Entries**: Tasks are specified in a format similar to cron tables with minute, hour, day, month and weekday fields
- **Lisp Forms**: Each entry ends with a Lisp form evaluated at the given time
- **Field Operators**: Operators such as `*` and `M-N` specify multiple values per field

**Best For:** Running regular or date-specific Lisp tasks such as report generation or cleanups.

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

**Why Use It:**
- **Task Scheduling**: Schedules functions to run after a delay with `register-timer-call`
- **Tolerance**: Default timing tolerance is +/- 10ms, set by `*ms-tolerance*`
- **Callback Info**: Callbacks receive the registration time and requested delay

**Best For:** Best for scheduling delayed function calls at millisecond granularity.

**Upstream:** [Project source](https://gitlab.com/ediethelm/trivial-timer)

**ocicl recipes:** [trivial-timer](https://github.com/ocicl/trivial-timer/blob/master/README.org)

**ocicl registry names:** `trivial-timer`

---
