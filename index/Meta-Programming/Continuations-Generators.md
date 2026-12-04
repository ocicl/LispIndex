# Meta-Programming: Continuations-Generators

6 libraries

---

## generators

**System Name:** `generators`

**Purpose:** Python-style generators in Common Lisp using delimited continuations.

**Why Use It:**
- **Generators**: Python-style yield mechanism
- **CL-CONT**: Uses continuations for implementation
- **yield**: Return values lazily
- **Iterate Support**: for v in-generator gen
- **Tree Traversal**: Built-in tree iteration
- **Lazy Evaluation**: Generate values on demand

**Best For:** Lazy sequences, tree traversal, custom iteration patterns.

**Note:** Interesting toy project. Continuations have limitations with signals/dynamic vars.

**ocicl recipes:** [generators](https://github.com/ocicl/generators/blob/master/README.org)

**ocicl registry names:** `generators`

---


## cl-cont

**System Name:** `cl-cont`

**Purpose:** Continuations library implementing continuation-passing style transformation.

**Why Use It:**
- **CPS transformation**: Automatic code transformation to continuation-passing style
- **Control flow**: Implement complex control flow patterns
- **Delimited continuations**: Capture and resume execution contexts

**Best For:** Web frameworks, coroutines, backtracking algorithms, and non-local control flow.

**Note:** LLGPL license. Version 0.3.8. By Slava Akhmechet, Stephen Compall, John Fremlin, Leslie P. Polzer.

**ocicl recipes:** [cl-cont](https://github.com/ocicl/cl-cont/blob/master/README.org)

**ocicl registry names:** `cl-cont`

---


## cl-generator

**System Name:** `cl-generator`

**Purpose:** Generator implementation for Common Lisp using continuations.

**Why Use It:**
- **Lazy Evaluation**: Generate values on demand
- **Continuations**: Built on cl-cont for control flow
- **Iterator Pattern**: Python-like generators for Lisp

**Best For:** Lazy sequences, infinite streams, iterator protocols.

**Note:** MIT License by Muromi Ukari.

**ocicl recipes:** [cl-generator](https://github.com/ocicl/cl-generator/blob/master/README.org)

**ocicl registry names:** `cl-generator`

---


## hu.dwim.delico

**System Name:** `hu.dwim.delico`

**Purpose:** Delimited, interpreted shift-reset continuation.

**Why Use It:**
- **Continuations**: Delimited continuation support for Common Lisp
- **Shift/Reset**: Implements shift-reset continuation operators
- **Interpreter-Based**: Uses code walking and interpretation
- **Walker Integration**: Uses hu.dwim.walker for code analysis
- **ContextL**: Context-oriented programming support
- **Control Flow**: Advanced control flow manipulation
- **Coroutines**: Build coroutines and generators

**Best For:** Advanced control flow programming, implementing coroutines, generators, or backtracking algorithms.

**ocicl recipes:** [hu.dwim.delico](https://github.com/ocicl/hu.dwim.delico/blob/master/README.org)

**ocicl registry names:** `hu.dwim.delico`

---


## snakes

**System Name:** `snakes`

**Purpose:** Python-style generators for Common Lisp.

**Why Use It:**
- **Generators**: Python-like generator functions
- **Continuations**: CL-CONT for continuation support
- **Lazy Evaluation**: Generate values on demand
- **Itertools**: Python itertools-like utilities
- **Iterate Integration**: Works with the Iterate macro
- **Apache 2.0 License**: Permissive licensing

**Best For:** Projects that benefit from Python-style generators for lazy evaluation and iteration patterns.

**ocicl recipes:** [snakes](https://github.com/ocicl/snakes/blob/master/README.org)

**ocicl registry names:** `snakes`

---


## trivial-continuation

**System Name:** `trivial-continuation`

**Purpose:** Common Lisp continuation utilities.

**Upstream:** [Project source](https://gitlab.com/ediethelm/trivial-continuation)

**ocicl recipes:** [trivial-continuation](https://github.com/ocicl/trivial-continuation/blob/master/README.org)

**ocicl registry names:** `trivial-continuation`

---
