# System: Shell-Integration

6 libraries

---

## clesh

**System Name:** `clesh`

**Purpose:** Run and compose Unix shell commands from Common Lisp.

**Why Use It:**
- **Shell Integration**: Execute shell commands with special syntax
- **Embedded Mode**: [] syntax for bash scripts returning Lisp strings
- **Lisp Interpolation**: ? syntax to include Lisp expressions in commands

**Best For:** System administration scripts, shell command automation, Unix tool integration.

**Note:** FreeBSD license by Christian von Essen.

**ocicl recipes:** [clesh](https://github.com/ocicl/clesh/blob/master/README.org)

**ocicl registry names:** `clesh`

---


## cl-shellwords

**System Name:** `cl-shellwords`

**Purpose:** Shell word parsing and escaping like Ruby's shellwords.rb.

**Why Use It:**
- **Shell Escaping**: Escape strings for safe shell usage
- **Command Parsing**: Split shell command lines into tokens
- **Quote Handling**: Proper single and double quote processing
- **Bourne Shell Compatible**: Follows Bourne shell escaping rules
- **Join Function**: Combine arguments into properly escaped command strings

**Best For:** Command-line generation, shell script integration, subprocess arguments.

**Note:** MIT License. Port of Ruby's shellwords library.

**ocicl recipes:** [cl-shellwords](https://github.com/ocicl/cl-shellwords/blob/master/README.org)

**ocicl registry names:** `cl-shellwords`

---


## cl-scripting

**System Name:** `cl-scripting`

**Purpose:** Cl-scripting, utilities for scripting in Common Lisp.

**Why Use It:**
- **Script Utilities**: Collection of utilities for writing Common Lisp scripts instead of shell scripts
- **Failure Tracking**: `failure.lisp` records subtask failures so a script can report what went wrong at the end
- **Shell Commands**: `commands.lisp` runs and registers functions callable from the shell command line

**Best For:** Writing command-line scripts in Common Lisp.

**Upstream:** [Project source](https://github.com/fare/cl-scripting)

**ocicl recipes:** [cl-scripting](https://github.com/ocicl/cl-scripting/blob/master/README.org)

---


## fare-scripts

**System Name:** `fare-scripts`

**Purpose:** Scripts written Common Lisp.

**Why Use It:**
- **Script Examples**: Small personal scripts published as examples of writing scripts in Common Lisp
- **Multicall Binary**: `make-multi.sh` builds one multicall binary combining the scripts for fast startup and memory savings
- **Varied Utilities**: Includes helpers for bazel, git, EDGAR from SEC.gov and Project Gutenberg

**Best For:** Learning by example how to write Common Lisp scripts.

**Note:** Personal scripts without ambition of wide use; general utilities move to cl-scripting.

**Upstream:** [Project source](https://github.com/fare/fare-scripts)

**ocicl recipes:** [fare-scripts](https://github.com/ocicl/fare-scripts/blob/master/README.org)

---


## ScriptL

**System Names:** `scriptl`, `scriptl-util`

**Purpose:** Shell scripting made Lisp-like! Or, live-coding remote function calls for the shell.

**Why Use It:**
- **Live Commands**: `make-command` exposes a Lisp function as a shell command that calls your running Lisp
- **Live Coding**: Redefine functions in the running image and the shell command picks up the change
- **Script Manager**: Loading it creates the `scriptl` command for managing scripts

**Best For:** Developers who want to write shell commands as live Lisp functions.

**Note:** The server must be started first with `(scriptl:start)`.

**Upstream:** [Project source](https://github.com/rpav/ScriptL)

**ocicl recipes:** [ScriptL](https://github.com/ocicl/ScriptL/blob/master/README.org)

**ocicl registry names:** `scriptl`, `scriptl-util`

---


## shelly

**System Name:** `shelly`

**Purpose:** A Common Lisp command-line tool superseded by Roswell.

**Why Use It:**
- **Functions As Commands**: Executes Common Lisp functions like shell commands
- **Make-Like Builds**: Can also be used as a Make-like build tool
- **Command Examples**: e.g. `shly asdf:test-system :clack` runs a system's tests from the shell
- **Shell Script**: Since v0.7.0 it is rewritten in shell script, so Perl5 is not required

**Best For:** Invoking Lisp functions directly from the command line.

**Upstream:** [Project source](https://github.com/fukamachi/shelly)

**ocicl recipes:** [shelly](https://github.com/ocicl/shelly/blob/master/README.org)

**ocicl registry names:** `shelly`

---
