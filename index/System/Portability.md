# System: Portability

15 libraries

---

## trivial-features

**System Name:** `trivial-features`

**Purpose:** Ensures consistent `*FEATURES*` across CL implementations.

**Why Use It:**
- **Consistent Features**: Standardizes feature names
- **Platform Detection**: Reliable OS/architecture detection
- **Write Once**: `#+darwin` instead of `#+(or darwin macos macosx)`
- **Specification**: Well-documented feature spec
- **Consistent Features**: Consistent *FEATURES* across implementations
- **MIT License**: Permissive licensing

**Best For:** Writing portable code that depends on platform features.

**Note:** Standard library for feature detection.

**ocicl recipes:** [trivial-features](https://github.com/ocicl/trivial-features/blob/main/README.org)

**ocicl registry names:** `trivial-features`

---


## cl-all

**System Name:** `cl-all`

**Purpose:** Run Lisp snippets across multiple locally installed Lisp implementations.

**Why Use It:**
- **Multi-Implementation**: Test code on SBCL, ECL, CCL, CLisp, etc.
- **Simple CLI**: Easy command-line interface
- **REPL Integration**: Use from SBCL REPL
- **Portability Testing**: Verify code works across implementations
- **Implementation Comparison**: Run code across multiple implementations
- **SBCL Dependency**: Requires SBCL to run

**Best For:** Testing portability, comparing Lisp implementations.

**Note:** Repository moved to Codeberg (Shinmera migration).

**ocicl recipes:** [cl-all](https://github.com/ocicl/cl-all/blob/master/README.org)

**ocicl registry names:** `cl-all`

---


## float-features

**System Name:** `float-features`

**Purpose:** Floating-point feature detection and portability.

**Why Use It:**
- **Feature Detection**: Query float capabilities
- **Repository Moved**: Now on Codeberg (shinmera.com/projects/float-features)
- **Shinmera Project**: Part of Shinmera's ecosystem
- **Portability**: Abstract float differences

**Best For:** Portable numeric code, float introspection.

**Note:** Repository moved from GitHub to Codeberg in August 2025.

**ocicl recipes:** [float-features](https://github.com/ocicl/float-features/blob/master/README.org)

**ocicl registry names:** `float-features`

---


## ccl-compat

**System Name:** `ccl-compat`

**Purpose:** Clozure CL compatibility module for cross-implementation support.

**Why Use It:**
- **CCL Features**: Provides CCL-specific functionality on other implementations
- **CCLDOC Support**: Enables CCLDOC documentation system cross-implementation
- **Portability Layer**: Abstracts implementation differences

**Best For:** Projects targeting multiple Common Lisp implementations that need CCL-specific features or when porting CCL-dependent code.

**Note:** Minimal library primarily for CCLDOC compatibility. Very specific use case - most projects won't need this directly.

**ocicl recipes:** [ccl-compat](https://github.com/ocicl/ccl-compat/blob/master/README.org)

**ocicl registry names:** `ccl-compat`

---


## cl-case-control

**System Name:** `cl-case-control`

**Purpose:** Helper library for handling case sensitivity differences between standard and extended Common Lisp implementations.

**Why Use It:**
- **Cross-Implementation Compatibility**: Unify code behavior across case-insensitive (standard) and case-sensitive (CLISP) modes
- **System Detection**: Predicates to detect case-sensitive packages and system capabilities
- **Case Adjustment**: adj-case function automatically adjusts strings for current package's case mode
- **Safe Interning**: case-selective-intern wrapper prevents case-related symbol errors
- **Package Management**: case-selective-defpackage macro for defining packages with appropriate case handling
- **String Operations**: Case manipulation functions (invertcase, upper/lower case predicates)

**Best For:** Libraries targeting multiple Common Lisp implementations, porting code between CLISP and other implementations, projects requiring consistent behavior across case-sensitive and case-insensitive environments.

**Note:** MIT licensed. Particularly useful for GNU CLISP which supports case-sensitive packages. Uses trivial-types package. Functions work with string designators but symbol usage deprecated.

**ocicl recipes:** [cl-case-control](https://github.com/ocicl/cl-case-control/blob/master/README.org)

**ocicl registry names:** `cl-case-control`

---


## iolib.common-lisp

**System Name:** `iolib.common-lisp`

**Purpose:** Slightly modified Common Lisp.

**Why Use It:**
- **Gray Streams**: Gray streams support and extensions
- **Modified CL**: Enhanced Common Lisp package
- **Stream Conduits**: Stream connection infrastructure
- **Type Definitions**: Extended type system

**Best For:** Stream-based I/O, IOLib development, gray streams applications.

**Note:** Licensed under MIT. Author: Stelian Ionescu. Part of IOLib.

---


## lw-compat

**System Name:** `lw-compat`

**Purpose:** A few utility functions from the LispWorks library used in Closer to MOP.

**Why Use It:**
- **Portability**: LispWorks compatibility layer
- **MOP Support**: Utilities for Closer-MOP
- **Cross-Implementation**: Use LispWorks idioms on other implementations
- **Minimal**: Small, focused set of utilities
- **MOP Foundation**: Support for metaobject protocol libraries

**Best For:** Porting LispWorks code to other implementations, or using Closer-MOP-based libraries that depend on LispWorks utilities.

**ocicl recipes:** [lw-compat](https://github.com/ocicl/lw-compat/blob/master/README.org)

**ocicl registry names:** `lw-compat`

---


## madeira-port

**System Name:** `madeira-port`

**Purpose:** Provides :MADEIRA-PORT file class for ASDF, and an extended #+ and #- syntax.

**Why Use It:**
- **ASDF Extension**: Custom file class for ASDF
- **Feature Conditionals**: Extended #+ and #- reader syntax
- **Portability**: Enhanced feature-based conditional compilation
- **Platform Detection**: Advanced platform feature detection
- **Build System**: Integration with ASDF build system

**Best For:** Projects requiring enhanced feature-conditional compilation, complex platform-specific code, or custom ASDF file types.

**ocicl recipes:** [madeira-port](https://github.com/ocicl/madeira-port/blob/master/README.org)

**ocicl registry names:** `madeira-port`

---


## s-sysdeps

**System Name:** `s-sysdeps`

**Purpose:** An abstraction layer over platform-dependent functionality.

**Why Use It:**
- **Platform Abstraction**: Unified interface for platform-specific operations
- **Socket Support**: Uses usocket and usocket-server for networking
- **Threading**: Bordeaux-threads integration for portable threading
- **Cross-Platform**: Works across different Common Lisp implementations
- **LLGPL License**: Permissive licensing

**Best For:** Cross-platform applications that need a unified interface for system-dependent operations.

**ocicl recipes:** [s-sysdeps](https://github.com/ocicl/s-sysdeps/blob/master/README.org)

**ocicl registry names:** `s-sysdeps`

---


## single-threaded-ccl

**System Name:** `single-threaded-ccl`

**Purpose:** A simple patch to allow Clozure CL (CCL) to run in single-threaded mode.

**Upstream:** [Project source](https://gitlab.common-lisp.net/qitab/single-threaded-ccl)

**ocicl recipes:** [single-threaded-ccl](https://github.com/ocicl/single-threaded-ccl/blob/master/README.org)

**ocicl registry names:** `single-threaded-ccl`

---


## trivial-compile-file

**System Name:** `trivial-compile-file`

**Purpose:** Standardises the behaviour of compile-file around source locations and compiler messages.

**Upstream:** [Project source](https://shinmera.com/projects/trivial-compile-file)

**ocicl recipes:** [trivial-compile-file](https://github.com/ocicl/trivial-compile-file/blob/main/README.org)

**ocicl registry names:** `trivial-compile-file`

---


## trivial-method-combinations

**System Name:** `trivial-method-combinations`

**Purpose:** Portability library for accessing method combination objects.

**Why Use It:**
- **Runtime Introspection**: Inspects method combination objects at runtime through a portable interface
- **Small API**: Exports `method-combination-name` and `method-combination-arglist`
- **Multiple Implementations**: Supports SBCL, ECL, CCL, CLISP, ABCL and Clasp

**Best For:** Best for code that needs to query method combination objects portably across Lisp implementations.

**Note:** CCL support requires a specific commit referenced in the README.

**Upstream:** [Project source](https://github.com/phoe/trivial-method-combinations)

**ocicl recipes:** [trivial-method-combinations](https://github.com/ocicl/trivial-method-combinations/blob/master/README.org)

**ocicl registry names:** `trivial-method-combinations`

---


## trivial-raw-io

**System Name:** `trivial-raw-io`

**Purpose:** Trivial portability for raw *nix IO in Common Lisp.

**Why Use It:**
- **Raw Terminal Input**: `with-raw-io` runs its body with the terminal in non-canonical mode
- **Restores Settings**: Previous termios settings are restored afterwards
- **Small API**: Exports `with-raw-io`, `read-char` and `read-line`

**Best For:** Best for reading single keypresses from a POSIX terminal.

**Note:** Tested on SBCL, CCL, CMUCL and CLISP, on Linux only.

**Upstream:** [Project source](https://github.com/kingcons/trivial-raw-io)

**ocicl recipes:** [trivial-raw-io](https://github.com/ocicl/trivial-raw-io/blob/master/README.org)

**ocicl registry names:** `trivial-raw-io`

---


## trivial-toplevel-prompt

**System Name:** `trivial-toplevel-prompt`

**Purpose:** Portability library to customize CL implementations' REPL prompt.

**Why Use It:**
- **Custom Prompt**: `set-toplevel-prompt` sets the implementation REPL prompt
- **Format or Function**: Accepts a format control string or a function that prints the prompt
- **Status Display**: Can show inspect, debug and stepping status, command number, package and thread
- **Supported Lisps**: Tested on SBCL, CCL, ECL, ABCL, CLISP and Allegro CL

**Best For:** Best for customizing the REPL prompt portably across Lisp implementations.

**Note:** CMUCL support is untested and incomplete.

**Upstream:** [Project source](https://github.com/aartaka/trivial-toplevel-prompt)

**ocicl recipes:** [trivial-toplevel-prompt](https://github.com/ocicl/trivial-toplevel-prompt/blob/master/README.org)

**ocicl registry names:** `trivial-toplevel-prompt`

---


## zacl

**System Names:** `zacl`, `zacl-aserve`

**Purpose:** ACL-like layer for AllegroServe porting.

**Upstream:** [Project source](https://gitlab.common-lisp.net/dcooper/zacl)

**ocicl recipes:** [zacl](https://github.com/ocicl/zacl/blob/master/README.org)

---
