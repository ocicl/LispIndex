# Concurrency: Syntax

1 libraries

---

## cl-async-await

**System Name:** `cl-async-await`

**Purpose:** JavaScript-style async/await for Common Lisp using threads.

**Why Use It:**
- **Async/Await**: Similar to JavaScript async/await but with threads
- **Promise-Based**: Uses promises for async results
- **Error Propagation**: Cross-thread error handling
- **Restart Support**: Propagate restarts back to promises
- **Simple API**: `defun-async`, `lambda-async`, `await` operators

**Best For:** Threaded applications wanting async/await style programming.

**ocicl recipes:** [cl-async-await](https://github.com/ocicl/cl-async-await/blob/master/README.org)

**ocicl registry names:** `cl-async-await`

---
