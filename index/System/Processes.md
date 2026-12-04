# System: Processes

11 libraries

---

## async-process

**System Name:** `async-process`

**Purpose:** Asynchronous external process interaction library.

**Why Use It:**
- **Async I/O**: Non-blocking input/output with external processes
- **Process Control**: Create and interact with external processes
- **REPL Integration**: Suitable for interactive process control
- **Bidirectional Communication**: Send input and receive output asynchronously

**Best For:** Applications needing to interact with external processes (shells, interpreters) asynchronously.

**ocicl recipes:** [async-process](https://github.com/ocicl/async-process/blob/main/README.org)

**ocicl registry names:** `async-process`

---


## cmd

**System Name:** `cmd`

**Purpose:** Utility for running external programs, built on uiop:launch-program.

**Why Use It:**
- **Natural API**: Easy-to-use interface
- **Shell Protection**: Never passes args through shell (safe from injection)
- **Multi-threaded**: Works safely from threaded programs
- **Windows Support**: Cross-platform including Windows
- **Argument Handling**: Smart handling of strings, keywords, lists
- **Redirection**: Handles I/O redirection operators

**Best For:** Running external programs safely and portably.

**ocicl recipes:** [cmd](https://github.com/ocicl/cmd/blob/master/README.org)

**ocicl registry names:** `cmd`

---


## eazy-process

**System Name:** `eazy-process`

**Purpose:** Simplified subprocess management using POSIX fork & exec.

**Why Use It:**
- **Declarative**: Declarative process handling
- **POSIX-Based**: Uses fork & exec, not implementation-specific interfaces
- **Resource Management**: Memory/CPU-time management of child processes
- **Automatic Cleanup**: GC-based subprocess cleanup (no zombies)
- **Piping**: Simple pipe creation and management
- **Async by Default**: Non-blocking subprocess execution
- **with-process**: Ensures subprocess termination

**Best For:** Managing Unix subprocesses with automatic resource cleanup.

**Note:** Simpler API than run-program, removes some features for clarity.

**ocicl recipes:** [eazy-process](https://github.com/ocicl/eazy-process/blob/master/README.org)

**ocicl registry names:** `eazy-process`

---


## external-program

**System Name:** `external-program`

**Purpose:** Portable interface to run programs outside Lisp process.

**Why Use It:**
- **Portable**: Works across SBCL, CCL, ABCL, Allegro, CLISP, CMUCL, ECL, LispWorks
- **Split START/RUN**: Separate async (`start`) and sync (`run`) functions
- **Environment Control**: `replace-environment-p` parameter
- **Widely Used**: Standard library for running external programs
- **Simple API**: Cleaner than implementation-specific `run-program`

**Best For:** Running external programs portably across CL implementations.

**Note:** Some implementations only support blocking calls.

**ocicl recipes:** [external-program](https://github.com/ocicl/external-program/blob/master/README.org)

**ocicl registry names:** `external-program`

---


## inferior-shell

**System Name:** `inferior-shell`

**Purpose:** Spawn local or remote processes and shell pipes from Common Lisp.

**Why Use It:**
- **Shell Pipes**: Pipeline DSL for shell commands
- **Remote Execution**: SSH integration for remote hosts
- **Process Spec**: Mini-language for command specification
- **Redirection**: File descriptor redirection support
- **run/lines**: Capture output as list of lines
- **Portable**: ABCL, Allegro, CLISP, CCL, CMUCL, ECL, LispWorks, SBCL, etc.
- **Unix & Windows**: Cross-platform support

**Best For:** Shell scripting in Lisp, process management, SSH automation.

**Note:** Synchronous only. Uses uiop:run-program. Better than shell scripts in many cases.

**ocicl recipes:** [inferior-shell](https://github.com/ocicl/inferior-shell/blob/main/README.org)

**ocicl registry names:** `inferior-shell`

---


## cl-rashell

**System Name:** `rashell`

**Purpose:** Resilient shell programming library for Common Lisp with UNIX subprocess interaction.

**Why Use It:**
- **UNIX Integration**: Common patterns for UNIX utility interaction
- **Error Handling**: Proper subprocess error reporting
- **String/Line Results**: Flexible output handling
- **Maintainable**: Designed for production-quality shell scripting
- **Beta Quality**: Active development with documentation

**Best For:** System administration, build scripts, UNIX tool integration, subprocess management.

**Note:** MIT License. Currently SBCL-only. Documentation available in PDF, HTML, and INFO formats.

**ocicl recipes:** [cl-rashell](https://github.com/ocicl/cl-rashell/blob/master/README.org)

**Additional ASDF systems:** `org.melusina.rashell`

**ocicl registry names:** `org.melusina.rashell`

---


## lisp-invocation

**System Name:** `lisp-invocation`

**Purpose:** Invoking Lisp subprocesses from Lisp.

**Why Use It:**
- **Subprocess Control**: Portably execute Lisp code in subprocesses
- **Multi-implementation**: Supports all major Common Lisp implementations
- **Build Tool**: Useful for build systems and scripting
- **Portable**: Works across different Lisp implementations

**Best For:** Build systems, testing frameworks, Lisp scripting, process management.

**Note:** MIT license.

**ocicl recipes:** [lisp-invocation](https://github.com/ocicl/lisp-invocation/blob/master/README.org)

**ocicl registry names:** `lisp-invocation`

---


## trivial-shell

**System Name:** `trivial-shell`

**Purpose:** OS and Implementation independent access to the shell.

**Why Use It:**
- **Shell Access**: Execute shell commands
- **Cross-Platform**: Multi-OS support
- **Cross-Implementation**: Works everywhere
- **Timeout Support**: Command timeouts
- **Output Capture**: Capture command output
- **MIT License**: Permissive license

**Best For:** Applications needing to execute external shell commands portably across operating systems and implementations.

**ocicl recipes:** [trivial-shell](https://github.com/ocicl/trivial-shell/blob/master/README.org)

**ocicl registry names:** `trivial-shell`

---


## simple-inferiors

**System Name:** `simple-inferiors`

**Purpose:** A very simple library to use inferior processes.

**Why Use It:**
- **Process Management**: Spawn and manage external processes
- **Simple API**: Straightforward process control
- **Stream Handling**: Manage process input/output
- **Threading**: Bordeaux-threads for asynchronous operations
- **UIOP Integration**: Works with UIOP's process facilities
- **Documentation**: Comprehensive documentation included
- **zlib License**: Permissive licensing

**Best For:** Applications that need to spawn and communicate with external processes with a simpler API than raw UIOP.

**ocicl recipes:** [simple-inferiors](https://github.com/ocicl/simple-inferiors/blob/master/README.org)

**ocicl registry names:** `simple-inferiors`

---


## shellpool

**System Name:** `shellpool`

**Purpose:** Running external programs from Common Lisp.

**Why Use It:**
- **Forking Control**: Sub-programs launch in a separate shell, avoiding forking the Lisp image
- **Output Handling**: Stream, filter or collect output, with stdout and stderr distinguishable
- **Exit Codes**: Returns the exit code of the program
- **Graceful Interruption**: After an interrupt you can `:continue` the program or `:q` to terminate it
- **Multithreading**: Can safely launch multiple programs from multiple threads

**Best For:** Running external programs from Lisp, especially in large-memory or multithreaded images.

**Upstream:** [Project source](https://github.com/jaredcdavis/shellpool)

**ocicl recipes:** [shellpool](https://github.com/ocicl/shellpool/blob/master/README.org)

**ocicl registry names:** `shellpool`

---


## trivial-dump-core

**System Name:** `trivial-dump-core`

**Purpose:** Trivial-dump-core is a small wrapper that provides a common interface between Lisp implementations for the creation of Lisp cores and executables.

**Why Use It:**
- **Image Dumping**: Common interface for creating Lisp image files across implementations
- **Three Functions**: `dump-image`, `dump-image-init` and `save-executable`
- **Implementations**: Supports SBCL, Clozure CL and CLISP

**Best For:** Saving images and executables portably across SBCL, Clozure CL and CLISP.

**Upstream:** [Project source](https://github.com/rolpereira/trivial-dump-core)

**ocicl recipes:** [trivial-dump-core](https://github.com/ocicl/trivial-dump-core/blob/master/README.org)

**ocicl registry names:** `trivial-dump-core`

---
