# Development: Debugging

15 libraries

---

## dissect

**System Name:** `dissect`

**Purpose:** Stack trace capture and pretty-printing library.

**Why Use It:**
- **Stack Traces**: Capture and manipulate stack traces
- **Pretty Printing**: Format stack traces nicely
- **Portable**: Works across implementations
- **Debugging**: Essential debugging tool

**Best For:** Error handling and debugging.

**Note:** Repository moved to Codeberg.

**ocicl recipes:** [dissect](https://github.com/ocicl/dissect/blob/master/README.org)

**ocicl registry names:** `dissect`

---


## trivial-backtrace

**System Name:** `trivial-backtrace`

**Purpose:** Portable simple API for backtraces.

**Why Use It:**
- **Portable Backtraces**: Unified API across implementations
- **Simple**: Easy-to-use interface
- **Debugging**: Essential for error reporting

**Best For:** Portable backtrace capture and printing.

**Note:** Unmaintained but still useful.

**ocicl recipes:** [trivial-backtrace](https://github.com/ocicl/trivial-backtrace/blob/master/README.org)

**ocicl registry names:** `trivial-backtrace`

---


## firephp

**System Name:** `firephp`

**Purpose:** FirePHP protocol implementation for debugging from Common Lisp.

**Why Use It:**
- **Browser Debugging**: Send debug messages to browser console
- **Dump & Log**: Support for dump and log message types
- **Hunchentoot Support**: Works with Hunchentoot (extensible to others)
- **Chrome Extension**: Works with FirePHP4Chrome extension
- **Simple API**: `send-message`, `fb`, `descr` functions
- **Type Support**: Log, info, warn message types

**Best For:** Web application debugging, remote debugging, development.

**Note:** Works with Chrome (FirePHP4Chrome). Does not work with Firefox FirePHP plugin.

**ocicl recipes:** [firephp](https://github.com/ocicl/firephp/blob/master/README.org)

**ocicl registry names:** `firephp`

---


## trivial-custom-debugger

**System Name:** `trivial-custom-debugger`

**Purpose:** Portability library for fully overriding the system debugger (including #'break).

**Why Use It:**
- **Full Override**: Works where *debugger-hook* binding insufficient (e.g., break)
- **with-debugger Macro**: Lexically scoped debugger replacement
- **Functional Interface**: call-with-debugger for programmatic control
- **Global Install**: install-debugger for system-wide replacement (not advisable)
- **Portable**: Tested on SBCL, CCL, ECL, Clasp, ABCL, CLISP, ACL, LispWorks, Mezzano

**Best For:** Custom debugger implementations, IDE integration, specialized error handling.

**Note:** *debugger-hook* value undefined inside with-debugger. Consequences undefined if *debugger-hook* rebound.

**ocicl recipes:** [trivial-custom-debugger](https://github.com/ocicl/trivial-custom-debugger/blob/master/README.org)

**ocicl registry names:** `trivial-custom-debugger`

---


## brake

**System Name:** `brake`

**Purpose:** Extended BREAK facility with tagged, sequenced breakpoints and conditional execution for complex debugging scenarios.

**Why Use It:**
- **Flexible Breakpoints**: Wrap s-expressions or use as traditional break
- **Sequenced Debugging**: Tag and step through related breakpoints in order
- **Conditional Break**: BRAKE-WHEN for conditional interruption
- **Non-Breaking Marks**: MARK for tracing without interrupting execution
- **Multi-threading**: Debug race conditions and complex threading issues
- **Trace Support**: Enable tracing for tagged brake points

**Best For:** Debugging complex iterations, recursive functions, multi-threaded code, or scenarios requiring selective breakpoint activation based on execution flow.

**Note:** Experimental project subject to changes. Not thread-safe per se (uses shared state). Use REPORT-BRAKES to view all tagged brake states.

**ocicl recipes:** [brake](https://github.com/ocicl/brake/blob/master/README.org)

**ocicl registry names:** `brake`

---


## cl-debug-print

**System Name:** `cl-debug-print`

**Purpose:** Reader macro for convenient debug printing.

**Why Use It:**
- **Quick debugging**: Print expressions and their values inline
- **Reader macro**: #> syntax for minimal code changes
- **Development aid**: Easy to add and remove debug statements

**Best For:** Development debugging, troubleshooting, and temporary logging during code exploration.

**Note:** MIT license. Version 0.2.0. By Satoshi Imai. Requires cl-syntax.

**ocicl recipes:** [cl-debug-print](https://github.com/ocicl/cl-debug-print/blob/master/README.org)

**ocicl registry names:** `cl-debug-print`

---


## cl-info

**System Name:** `cl-info`

**Purpose:** Common Lisp environment reporter for debugging and CI.

**Why Use It:**
- **Environment Info**: OS, Lisp, ASDF, distribution details
- **System Reports**: Detailed system information
- **CLI Tool**: Roswell script for command-line use
- **CI Integration**: Perfect for CI/CD pipelines

**Best For:** Debugging, CI/CD, environment reporting, crash reports.

**Note:** Unlicense. Works as library or command-line tool.

**ocicl recipes:** [cl-info](https://github.com/ocicl/cl-info/blob/master/README.org)

**ocicl registry names:** `cl-info`

---


## cl-tasukete

**System Name:** `cl-tasukete`

**Purpose:** Error reporting helper that posts backtraces to GitHub Gist.

**Why Use It:**
- **Automatic Gists**: Posts error backtraces to GitHub Gist
- **Error Reporting**: Simplifies bug reporting from users
- **Dissect Integration**: Uses dissect for backtraces
- **JSON Output**: Formats errors as JSON
- **Timestamping**: Includes local-time for error timestamps

**Best For:** User bug reporting, production error tracking, support tools, debugging aids.

**Note:** MIT License. Makes it easy for users to share error reports via Gist links.

**ocicl recipes:** [cl-tasukete](https://github.com/ocicl/cl-tasukete/blob/master/README.org)

**ocicl registry names:** `cl-tasukete`

---


## delta-debug

**System Name:** `delta-debug`

**Purpose:** Implementation of delta debugging algorithm.

**Why Use It:**
- **Automatic Minimization**: Minimize failing test cases automatically
- **Delta Debugging**: Classic algorithm for test case reduction
- **Command-Line Tool**: Includes executable delta utility
- **Shell Integration**: Works with external test scripts

**Best For:** Bug minimization, test case reduction, debugging, automated testing.

**Note:** Public domain. By Eric Schulte. Implements Zeller's delta debugging.

**ocicl recipes:** [delta-debug](https://github.com/ocicl/delta-debug/blob/master/README.org)

**ocicl registry names:** `delta-debug`

---


## html-inspector-views

**System Name:** `html-inspector-views`

**Purpose:** HTML-based views for inspecting Common Lisp objects in REPL or web interfaces.

**Why Use It:**
- **Visual Inspection**: Render Lisp objects as formatted HTML for easier reading
- **Array Views**: Specialized views showing array properties (dimensions, element-type, fill-pointer, displacement)
- **Enumerated Lists**: Display vector contents as indexed lists
- **Customizable Views**: Generic function-based extension system
- **Web-Based Debugging**: Use in web REPL or debugging interfaces

**Best For:** Web-based REPLs, remote debugging, HTML inspection interfaces, object visualization.

**ocicl recipes:** [html-inspector-views](https://github.com/ocicl/html-inspector-views/blob/master/README.org)

**ocicl registry names:** `html-inspector-views`

---


## ndebug

**System Name:** `ndebug`

**Purpose:** A toolkit to construct interface-aware yet standard-compliant debugger hooks.

**Why Use It:**
- **Custom Debuggers**: Build custom debugger interfaces
- **Stack Analysis**: Uses dissect for stack inspection
- **Custom Debugger Integration**: Uses trivial-custom-debugger
- **Thread Support**: Uses bordeaux-threads
- **Stream Abstraction**: Custom Gray streams for debugger I/O
- **Interface Aware**: Adapt debugger to different UIs

**Best For:** Applications needing custom debugger interfaces while maintaining standard Common Lisp debugger protocol.

**ocicl recipes:** [ndebug](https://github.com/ocicl/ndebug/blob/master/README.org)

**ocicl registry names:** `ndebug`

---


## printv

**System Name:** `printv`

**Purpose:** A batteries-included tracing and debug-logging macro.

**Why Use It:**
- **Debug Tracing**: Print variable values with their names
- **Thread-Safe**: Locking support for concurrent debugging
- **Timestamping**: Automatic timestamps on debug output
- **Expression Evaluation**: Shows both the expression and its value
- **Minimal Overhead**: Lightweight debugging tool
- **Easy Toggle**: Simple to enable/disable debug output
- **Apache 2.0 License**: Permissive open source license

**Best For:** Debugging complex applications, tracing program execution, or development workflows requiring quick insight into variable values.

**ocicl recipes:** [printv](https://github.com/ocicl/printv/blob/master/README.org)

**ocicl registry names:** `printv`

---


## cl-renderdoc

**System Name:** `cl-renderdoc`

**Purpose:** Wrappers for the renderdoc in application api.

**Why Use It:**
- **In-App API**: Wraps the RenderDoc in-application API
- **Programmatic Control**: Control RenderDoc from inside Lisp code
- **Setup Guidance**: README gives high-level steps, such as launching with `renderdoccmd capture -w sbcl`

**Best For:** Controlling RenderDoc captures from Lisp graphics programs.

**Note:** README says it is neither necessary nor sufficient for getting started with RenderDoc.

**Upstream:** [Project source](https://github.com/djeis97/cl-renderdoc)

**ocicl recipes:** [cl-renderdoc](https://github.com/ocicl/cl-renderdoc/blob/master/README.org)

---


## frame-chronicle

**System Name:** `frame-chronicle`

**Purpose:** A small library to help debug game code by recording data on specific frame numbers for later querying.

**Why Use It:**
- **Frame Recording**: `record` calls inserted in game code store values per frame under a key
- **Selective Sampling**: Choose frames by list, `:sample-always`, `:sample-every-nth-frame` or a custom function
- **Later Querying**: `query` retrieves the recorded values later, typically from the REPL
- **Thread Safe**: Locks are used to make operations thread-safe

**Best For:** Recording and inspecting per-frame values when debugging game loops.

**Upstream:** [Project source](https://github.com/Jach/frame-chronicle)

**ocicl recipes:** [frame-chronicle](https://github.com/ocicl/frame-chronicle/blob/main/README.org)

**ocicl registry names:** `frame-chronicle`

---


## trace-db

**System Name:** `trace-db`

**Purpose:** Writing, reading, storing, and searching of program traces (source and binary).

**Upstream:** [Project source](https://github.com/GrammaTech/trace-db)

**ocicl recipes:** [trace-db](https://github.com/ocicl/trace-db/blob/master/README.org)

**ocicl registry names:** `trace-db`

---
