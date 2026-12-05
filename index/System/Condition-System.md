# System: Condition-System

9 libraries

---

## auto-restart

**System Name:** `auto-restart`

**Purpose:** Automatic restart creation for functions with retry capability.

**Why Use It:**
- **Easy Restarts**: Automatically create restarts for retrying functions
- **Retry Logic**: Built-in retry with configurable retry count and sleep
- **Flaky Operations**: Handle unreliable operations (network, external services)
- **Declarative**: Wrap function definitions with restart behavior
- **Debugger Integration**: Restarts appear in the debugger automatically

**Best For:** Functions that interact with unreliable resources and need automatic retry logic.

**ocicl recipes:** [auto-restart](https://github.com/ocicl/auto-restart/blob/master/README.org)

**ocicl registry names:** `auto-restart`

---


## more-conditions

**System Name:** `more-conditions`

**Purpose:** Generic condition classes with support functions and macros for error handling.

**Why Use It:**
- **Generic Conditions**: Reusable condition classes for common error patterns
- **Fine-grained Control**: More specific than alexandria:required-argument
- **Condition Translation**: Support for translating conditions at system boundaries
- **Type Support**: Enhanced type-related conditions
- **Protocol Integration**: Protocol for condition handling

**Best For:** Error handling, library development, layered systems, condition hierarchies.

**Note:** LLGPLv3 by Jan Moringen. Similar philosophy to alexandria:required-argument but more comprehensive.

**ocicl recipes:** [more-conditions](https://github.com/ocicl/more-conditions/blob/master/README.org)

**ocicl registry names:** `more-conditions`

---


## with-user-abort

**System Name:** `with-user-abort`

**Purpose:** Provides an easy way to catch Ctrl+C. Useful for making binaries.

**Why Use It:**
- **Ctrl+C Handling**: Catch interrupt signals
- **Graceful Shutdown**: Clean application termination
- **Binary Creation**: Essential for standalone applications
- **Signal Handling**: User interrupt control
- **Simple API**: Easy to use macro
- **BSD 3-Clause License**: Permissive licensing

**Best For:** Standalone binaries, command-line tools, or long-running processes needing graceful Ctrl+C handling.

**ocicl recipes:** [with-user-abort](https://github.com/ocicl/with-user-abort/blob/master/README.org)

**ocicl registry names:** `with-user-abort`

---


## portable-condition-system

**System Name:** `portable-condition-system`

**Purpose:** A portable Common Lisp condition system.

**Why Use It:**
- **Condition System Implementation**: Example implementation of the Common Lisp condition system, based on Kent Pitman's original
- **Modernized**: Cleaned to compile without warnings, follows the ANSI CL symbol list, and has docstrings
- **Installable**: Can be installed as a system-wide condition system integrating with the host condition system
- **Tested**: Tested with the ANSI-TEST suites related to the condition system

**Best For:** Best for studying or experimenting with a portable implementation of the Common Lisp condition system.

**Note:** Defines a `common-lisp+portable-condition-system` package equivalent to `common-lisp` except for condition-related symbols.

**Upstream:** [Project source](https://github.com/phoe/portable-condition-system)

**ocicl recipes:** [portable-condition-system](https://github.com/ocicl/portable-condition-system/blob/master/README.org)

**ocicl registry names:** `portable-condition-system`

---


## recursive-restart

**System Name:** `recursive-restart`

**Purpose:** Utilities for recursive use of Common Lisp restarts.

**Why Use It:**
- **Recursive Restarts**: `recursive-restart-case` works like `restart-case` but handlers can invoke restarts mutually recursively
- **Labels-Style Syntax**: `restart-labels` specifies handlers before the body, mirroring `labels`, with an implicit PROGN

**Best For:** Code with restarts that need to invoke one another.

**Upstream:** [Project source](https://github.com/heegaiximephoomeeghahyaiseekh/recursive-restart)

**ocicl recipes:** [recursive-restart](https://github.com/ocicl/recursive-restart/blob/master/README.org)

**ocicl registry names:** `recursive-restart`

---


## resignal-bind

**System Name:** `resignal-bind`

**Purpose:** Tiny signal capturing facility for common lisp.

**Why Use It:**
- **Condition Resignaling**: Provides a single exported symbol for resignaling conditions
- **Small API**: README contrasts its 1 symbol with 38 symbols in more-conditions

**Best For:** Adding context to errors raised from deeper calls by resignaling them.

**Upstream:** [Project source](https://github.com/hyotang666/resignal-bind)

**ocicl recipes:** [resignal-bind](https://github.com/ocicl/resignal-bind/blob/master/README.org)

**ocicl registry names:** `resignal-bind`

---


## srfi-23

**System Name:** `srfi-23`

**Purpose:** SRFI 23: Error reporting mechanism.

**Upstream:** [Project source](https://github.com/g000001/srfi-23)

**ocicl recipes:** [srfi-23](https://github.com/ocicl/srfi-23/blob/master/README.org)

**ocicl registry names:** `srfi-23`

---


## statusor

**System Name:** `statusor`

**Purpose:** A library for graceful handling of errors in common lisp inspired by absl::StatusOr<T>.

**Upstream:** [Project source](https://github.com/erjoalgo/statusor)

**ocicl recipes:** [statusor](https://github.com/ocicl/statusor/blob/master/README.org)

**ocicl registry names:** `statusor`

---


## tclcs-code

**System Name:** `tclcs-code`

**Purpose:** Companion code for the book "The Common Lisp Condition System".

**Why Use It:**
- **Book Companion**: Companion code for the book The Common Lisp Condition System
- **Per-Topic Folders**: One folder per topic, each file a self-contained single-package snapshot
- **Quicklisp Loadable**: Load with `(ql:quickload :tclcs-code)`

**Best For:** Readers following along with the book on the Common Lisp condition system.

**Note:** Depends on trivial-custom-debugger.

**Upstream:** [Project source](https://github.com/phoe/tclcs-code)

**ocicl recipes:** [tclcs-code](https://github.com/ocicl/tclcs-code/blob/master/README.org)

**ocicl registry names:** `tclcs-code`

---
