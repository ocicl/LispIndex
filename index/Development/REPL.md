# Development: REPL

18 libraries

---

## linedit

**System Name:** `linedit`

**Purpose:** Readline-style line-editing library for Common Lisp programs.

**Why Use It:**
- **Line Editing**: Customizable readline-style editing
- **REPL Integration**: Works with SBCL and CCL REPLs
- **Completions**: Package, symbol, directory, filename completion
- **Features**: Unlimited undo, kill-ring, history, paren matching
- **Multi-line**: Form reader with multiple lines
- **Portable**: Linux, FreeBSD, macOS support
- **Customizable**: Fully customizable in CL

**Best For:** Interactive CLI programs, custom REPLs, shell-like interfaces.

**Note:** Meta-H displays help. Alternative to rlwrap for Lisp programs.

**ocicl recipes:** [linedit](https://github.com/ocicl/linedit/blob/master/README.org)

**ocicl registry names:** `linedit`

---


## livesupport

**System Name:** `livesupport`

**Purpose:** Livecoding helpers for Slime/Swank and SLY/Slynk.

**Why Use It:**
- **Live REPL**: update-repl-link keeps REPL live during loops
- **Inspector**: peek function for quick inspection
- **Continuable**: Macro for continue restart on errors
- **Livecoding**: Designed for interactive development/demos

**Best For:** Livecoding, game development, interactive demos, creative coding.

**Note:** Call update-repl-link in main loop to handle REPL requests while code runs.

**ocicl recipes:** [livesupport](https://github.com/ocicl/livesupport/blob/master/README.org)

**ocicl registry names:** `livesupport`

---


## sly

**System Name:** `sly`

**Purpose:** Sylvester the Cat's Common Lisp IDE for Emacs - modern fork of SLIME with enhanced features.

**Why Use It:**
- **Stickers**: Live code annotations that record values as code traverses them
- **Full-Featured REPL**: Based on comint.el with interactive backreferences
- **Flex Completion**: Out-of-the-box with Emacs completion API (Company, Helm supported)
- **Trace Dialog**: Interactive trace debugging
- **Multiple REPLs/Inspectors**: Support for multiple simultaneous sessions
- **Modern UX**: Improved overall user experience over SLIME
- **Named-Readtables**: Support for macrostep.el integration
- **Annotation-Based Stepper**: Portable stepper in functional prototype stage

**Best For:** Emacs-based Lisp development, interactive debugging, modern IDE experience.

**Note:** Fork of SLIME tracking its bugfixes. Temporarily disables SLIME when activated.

**ocicl recipes:** [sly](https://github.com/ocicl/sly/blob/main/README.org)

**Additional ASDF systems:** `slynk`

**ocicl registry names:** `slynk`

---


## swank-client

**System Name:** `swank-client`

**Purpose:** Client-side implementation of Swank debugging protocol for remote Lisp evaluation.

**Why Use It:**
- **Remote Evaluation**: Evaluate expressions on remote Lisp running Swank server
- **Emacs Independent**: Use Swank protocol without Emacs
- **Synchronous/Async**: slime-eval (blocking) and slime-eval-async (non-blocking)
- **Connection Migration**: slime-migrate-evals for failover to new connection
- **Simple API**: slime-connect, slime-close, with-slime-connection macro
- **Distributed Development**: Used by Swank Crew for distributed algorithm development

**Best For:** Distributed Lisp systems, remote REPL access, cluster computing, multi-node debugging.

**Note:** Signals SLIME-NETWORK-ERROR on network problems.

**ocicl recipes:** [swank-client](https://github.com/ocicl/swank-client/blob/master/README.org)

**ocicl registry names:** `swank-client`

---


## conium

**System Name:** `conium`

**Purpose:** Swank server components for IDE integration.

**Why Use It:**
- **IDE Integration**: Core functionality for connecting Common Lisp to IDEs
- **Source Path Parsing**: Parse and track source code locations
- **Source File Caching**: Cache source files for efficient access
- **Multi-Implementation**: Support for CMUCL, SCL, SBCL, CCL, CLISP

**Best For:** IDE tool development, SLIME/Swank integration, development environment customization.

**Note:** Low-level library for IDE integration. Implementation-specific features.

**ocicl recipes:** [conium](https://github.com/ocicl/conium/blob/master/README.org)

**ocicl registry names:** `conium`

---


## graven-image

**System Name:** `graven-image`

**Purpose:** Portability library for enhanced REPL interaction and debugging of running Lisp images.

**Why Use It:**
- **Improved Standard Functions**: Enhanced versions of CL debugging utilities (apropos*, describe*, inspect*, time*)
- **Better Inspection**: Portable inspector with pagination, field editing, and consistent formatting across implementations
- **Enhanced Timing**: time* macro accepts multiple forms, benchmark* for statistical profiling with min/avg/max stats
- **Lambda Expression Recovery**: function-lambda-expression* reconstructs source from compiled functions when possible
- **Customizable via Generics**: All functions are generic methods allowing :around/:before/:after customization
- **Unified Output**: Consistent behavior across SBCL, CCL, ECL, and other implementations

**Best For:** Interactive development, REPL enhancement, debugging, profiling, cross-implementation portability.

**Note:** Being refactored into focused libraries (trivial-time, trivial-inspect). MIT license.

**ocicl recipes:** [graven-image](https://github.com/ocicl/graven-image/blob/master/README.org)

**ocicl registry names:** `graven-image`

---


## lime

**System Name:** `lime`

**Purpose:** A high-level Swank client, like Slime, but for Common Lisp applications.

**Why Use It:**
- **Swank Client**: Programmatic Swank interaction
- **REPL Integration**: Connect to Swank servers
- **Application Embedding**: Embed REPL in applications
- **High-Level API**: Simplified Swank protocol

**Best For:** IDE development, REPL integration, application debugging.

**Note:** Licensed under MIT. Author: Fernando Borretti. Version 0.1.

**ocicl recipes:** [lime](https://github.com/ocicl/lime/blob/master/README.org)

**ocicl registry names:** `lime`

---


## repl-utilities

**System Name:** `repl-utilities`

**Purpose:** Ease common tasks at the REPL.

**Why Use It:**
- **REPL Helpers**: Utilities for interactive development
- **Common Tasks**: Shortcuts for frequent REPL operations
- **Productivity**: Speed up interactive development workflow
- **Simple API**: Easy to use utility functions
- **BSD License**: 2-clause BSD license

**Best For:** Interactive development, REPL-driven workflows, or developers wanting to enhance their REPL experience.

**ocicl recipes:** [repl-utilities](https://github.com/ocicl/repl-utilities/blob/master/README.org)

**ocicl registry names:** `repl-utilities`

---


## slime

**System Name:** `swank`

**Purpose:** Swank server - the Common Lisp backend for SLIME (Superior Lisp Interaction Mode for Emacs).

**Why Use It:**
- **SLIME Backend**: Server component for SLIME Emacs integration
- **Remote REPL**: Connect Emacs to running Lisp processes
- **Debugging**: Full debugging support with SLIME
- **Inspector**: Object inspection from Emacs
- **Cross-Platform**: Support for many Lisp implementations
- **Extensible**: Contrib system for additional features
- **Public Domain**: Maximum freedom

**Best For:** Essential for any Common Lisp developer using Emacs with SLIME for interactive development.

**ocicl recipes:** [slime](https://github.com/ocicl/slime/blob/master/README.org)

**ocicl registry names:** `swank`

---


## swank-protocol

**System Name:** `swank-protocol`

**Purpose:** A low-level Swank client for programmatic interaction with Swank servers.

**Why Use It:**
- **Swank Client**: Connect to Swank servers programmatically
- **Protocol Access**: Low-level protocol implementation
- **Tool Building**: Build tools that interact with Lisp processes
- **Remote Control**: Control Lisp processes remotely
- **USOCKET**: Socket communication
- **MIT License**: Permissive licensing

**Best For:** Building development tools, IDEs, or automation that needs to interact with running Common Lisp processes via Swank.

**ocicl recipes:** [swank-protocol](https://github.com/ocicl/swank-protocol/blob/master/README.org)

**ocicl registry names:** `swank-protocol`

---


## 40ants-slynk

**System Name:** `40ants-slynk`

**Purpose:** A Slynk server for 40ants projects.

**Why Use It:**
- **Conditional Slynk**: Starts a Slynk server only if the `SLYNK_PORT` environment variable is set
- **Connection Tracking**: Stores all Slynk connections in `*connections*`
- **Connection Logging**: Sets up logging for connected Slynk sessions via 40ants-logging
- **FASL Redirect**: Writes fasl files to the directory in `FASL_DIR` instead of next to the sources

**Best For:** Web services that need an optional, environment-controlled Slynk server for remote debugging.

**Upstream:** [Project source](https://github.com/40ants/slynk)

**ocicl recipes:** [40ants-slynk](https://github.com/ocicl/40ants-slynk/blob/master/README.org)

---


## native-repl

**System Name:** `native-repl`

**Purpose:** A portable, native, drop-in REPL system for interactive command lines.

**Upstream:** [Project source](https://codeberg.org/shinmera/native-repl)

**ocicl recipes:** [native-repl](https://github.com/ocicl/native-repl/blob/main/README.org)

---


## prepl

**System Name:** `prepl`

**Purpose:** Prepl is a REPL implementation, also known as a Lisp listener.

**Why Use It:**
- **Lisp Listener**: REPL implementation written in portable Common Lisp, with portability libraries handling unportable parts
- **Debugging Added**: Debugging capabilities have been added
- **Easy Startup**: Load the system and run `(prepl:repl)`

**Best For:** Best for use as an alternative REPL on implementations other than SBCL.

**Note:** Forked from SBCL's `sb-aclrepl`; Allegro compatibility is not a goal.

**Upstream:** [Project source](https://github.com/sharplispers/prepl)

**ocicl recipes:** [prepl](https://github.com/ocicl/prepl/blob/master/README.org)

**ocicl registry names:** `prepl`

---


## query-repl

**System Name:** `query-repl`

**Purpose:** REPL for user query.

**Why Use It:**
- **User Query REPL**: Provides a REPL for querying the user for input
- **Restart-Case Syntax**: `query-case` has syntax almost the same as `cl:restart-case`
- **Pagination**: Supports pagination of choices

**Best For:** Command-line programs that need to prompt users to choose among options.

**Upstream:** [Project source](https://github.com/hyotang666/query-repl)

**ocicl recipes:** [query-repl](https://github.com/ocicl/query-repl/blob/master/README.org)

**ocicl registry names:** `query-repl`

---


## quicklisp-slime-helper

**System Name:** `quicklisp-slime-helper`

**Purpose:** Helper library for easy Quicklisp SLIME setup.

**Why Use It:**
- **SLIME Setup**: Makes it easy to use SLIME from Quicklisp
- **Generated Elisp**: Creates `slime-helper.el` in the Quicklisp base directory
- **Load-Path Setup**: Loading that file adds the Quicklisp slime path to your Emacs load-path

**Best For:** Emacs users who want to get SLIME through Quicklisp.

**Upstream:** [Project source](https://github.com/quicklisp/quicklisp-slime-helper)

**ocicl recipes:** [quicklisp-slime-helper](https://github.com/ocicl/quicklisp-slime-helper/blob/master/README.org)

---


## slynk-client

**System Name:** `slynk-client`

**Purpose:** Common Lisp client to interact with the Slynk server.

**Why Use It:**
- **Slynk Client**: Common Lisp implementation of the client side of the Slynk debugging protocol
- **Remote Evaluation**: Evaluate expressions on a remote Lisp running a Slynk server
- **Independent of Emacs**: The protocol is useful without Emacs
- **Simple API**: Provides `slime-connect`, `slime-close`, `slime-eval` and `slime-eval-async`

**Best For:** Programs that need to send expressions to a remote Lisp running a Slynk server.

**Upstream:** [Project source](https://github.com/Shookakko/slynk-client)

**ocicl recipes:** [slynk-client](https://github.com/ocicl/slynk-client/blob/master/README.org)

---


## swank.live

**System Name:** `swank.live`

**Purpose:** Some helpers for swank in the area of live coding.

**Why Use It:**
- **Keep REPL Live**: `update-swank` makes swank handle requests from inside your main loop
- **Quick Inspect**: `peek` is a shortcut for `swank:inspect-in-emacs`

**Best For:** Livecoding games or demos with Slime while a main loop runs.

**Upstream:** [Project source](https://github.com/cbaggers/swank.live)

**ocicl recipes:** [swank.live](https://github.com/ocicl/swank.live/blob/master/README.org)

**ocicl registry names:** `swank.live`

---


## trivial-toplevel-commands

**System Name:** `trivial-toplevel-commands`

**Purpose:** Common Lisp library to portably (un)define REPL toplevel commands.

**Why Use It:**
- **Portable Commands**: Defines and removes colon-style toplevel commands across implementations
- **Supported Lisps**: Works on SBCL, CCL, ECL, ABCL, CLISP and Allegro CL
- **Eval Variant**: `define-toplevel-command/eval` suits CCL, which only accepts evaluated arguments

**Best For:** Best for adding custom REPL commands that work on several Lisp implementations.

**Note:** On SBCL only debugger commands are defined, not REPL commands.

**Upstream:** [Project source](https://github.com/aartaka/trivial-toplevel-commands)

**ocicl recipes:** [trivial-toplevel-commands](https://github.com/ocicl/trivial-toplevel-commands/blob/master/README.org)

**ocicl registry names:** `trivial-toplevel-commands`

---
