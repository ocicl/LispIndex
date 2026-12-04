# File-System: Locking

2 libraries

---

## file-lock

**System Name:** `file-lock`

**Purpose:** Simple flock-based file locking for Common Lisp.

**Why Use It:**
- **File Locking**: POSIX flock-based locking
- **Simple API**: `with-file-lock` macro
- **Non-blocking**: Uses polling instead of blocking
- **Thread Safe**: CL thread interruptable implementation
- **SBCL & Lispworks**: Supported implementations
- **CI/CD**: CircleCI integration

**Best For:** File synchronization, exclusive file access, multi-process coordination.

**Note:** POSIX only (no Windows). Gracefully degrades to noop on unsupported platforms.

**ocicl recipes:** [file-lock](https://github.com/ocicl/file-lock/blob/master/README.org)

**ocicl registry names:** `file-lock`

---


## winlock

**System Name:** `winlock`

**Purpose:** File locking on Windows for Common Lisp.

**Upstream:** [Project source](https://github.com/ruricolist/winlock)

**ocicl recipes:** [winlock](https://github.com/ocicl/winlock/blob/master/README.org)

**ocicl registry names:** `winlock`

---
