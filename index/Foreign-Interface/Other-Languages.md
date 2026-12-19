# Foreign-Interface: Other-Languages

7 libraries

---

## cl-prolog2

**System Name:** `cl-prolog2`

**Purpose:** Common interface to ISO Prolog implementations from Common Lisp.

**Why Use It:**
- **Prolog Integration**: Call Prolog from Common Lisp
- **Multiple Engines**: Supports SWI-Prolog, YAP, XSB, B-Prolog, GNU Prolog
- **S-expression Syntax**: Write Prolog in S-expressions
- **Performance**: Choose best-performing Prolog for your application
- **CLI Interface**: Roswell script for command-line use
- **Batch Mode**: Uses batch mode for portability

**Best For:** Applications needing logic programming capabilities via Prolog.

**ocicl recipes:** [cl-prolog2](https://github.com/ocicl/cl-prolog2/blob/master/README.org)

**ocicl registry names:** `cl-prolog2`

---


## cltcl

**System Name:** `cltcl`

**Purpose:** Embed Tcl/Tk scripts in Common Lisp.

**Why Use It:**
- **Tcl/Tk Integration**: Use Tcl/Tk for GUIs from Common Lisp
- **Cross-Platform**: Tcl/Tk works across platforms
- **Examples**: Includes working examples

**Best For:** Projects needing Tcl/Tk GUI integration.

**ocicl recipes:** [cltcl](https://github.com/ocicl/cltcl/blob/master/README.org)

**ocicl registry names:** `cltcl`

---


## cl-cxx

**System Name:** `cl-cxx`

**Purpose:** Common Lisp wrappers and interface to C++ code.

**Why Use It:**
- **C++ Integration**: Call C++ code from Lisp
- **Type Support**: Fundamental types, pointers, classes, functions
- **CLCXX Based**: Built on CLCXX library infrastructure
- **Memory Management**: Automatic finalization for allocated objects

**Best For:** C++ library integration, legacy code wrapping, performance-critical code.

**Note:** Requires CLCXX to be installed. Inspired by Julia's libcxxwrap.

**ocicl recipes:** [cl-cxx](https://github.com/ocicl/cl-cxx/blob/master/README.org)

**Additional ASDF systems:** `cxx`

**ocicl registry names:** `cxx`

---


## rcl

**System Name:** `rcl`

**Purpose:** Common Lisp interface to R that embeds the R interpreter through CFFI.

**Why Use It:**
- **Embedded R**: Start and stop an R session in the Lisp image (`r-init`, `r-quit`)
- **Call R From Lisp**: Call R functions and evaluate R code strings (`r`, `r-parse-eval`)
- **Data Conversion**: Convert values, matrices and data frames between Lisp and R (`lisp-to-r`, `r-to-lisp`)
- **Graphics Devices**: Draw R plots to PDF or X11 devices (`with-pdf`, `with-device`)
- **Reader Syntax**: Optional read syntax for R calls (`enable-rcl-syntax`)
- **Conda Support**: Finds `libR` under `$CONDA_PREFIX` when a conda environment is active

**Best For:** Statistics and plotting with R packages from Lisp, data analysis that mixes Lisp and R.

**Note:** MIT license, by Carlos Ungil. Needs R's shared library (`libR`) at load time: `/usr/lib/R` on Linux, the R framework on macOS, or `$CONDA_PREFIX/lib/R`.

**Upstream:** [Project source](https://github.com/metarepl/rcl)

**ocicl recipes:** [rcl](https://github.com/ocicl/rcl/blob/main/README.org)

**ocicl registry names:** `rcl`

---


## cocoas

**System Name:** `cocoas`

**Purpose:** Toolkit for CoreFoundation, Cocoa, and Objective-C FFI.

**Why Use It:**
- **Mac Integration**: Access macOS frameworks from Common Lisp
- **Objective-C Bridge**: Call Objective-C methods from Lisp
- **CoreFoundation**: Low-level macOS system APIs
- **CFFI-Based**: Standard CFFI for FFI operations
- **Type System**: Handle Objective-C types and classes

**Best For:** macOS application development, system integration, native UI access, platform-specific features.

**Note:** Zlib license. Shinmera project. Repository moved to Codeberg in August 2025. See documentation at shinmera.com.

**ocicl recipes:** [cocoas](https://github.com/ocicl/cocoas/blob/master/README.org)

**ocicl registry names:** `cocoas`

---


## com-on

**System Name:** `com-on`

**Purpose:** Utilities for dealing with COM-style interfaces, specifically under Windows.

**Upstream:** [Project source](https://codeberg.org/shinmera/com-on)

**ocicl recipes:** [com-on](https://github.com/ocicl/com-on/blob/master/README.org)

**ocicl registry names:** `com-on`

---


## objc

**System Name:** `objc`

**Purpose:** The LispWorks Objective-C and Cocoa interface, reimplemented for SBCL on macOS.

**Why Use It:**
- **LispWorks Compatible**: Superset of the LispWorks Objective-C interface, using the same names and lambda lists in packages `OBJC` and `COCOA`
- **Native Apps**: Builds macOS apps with SBCL or ECL and iOS apps with ECL
- **Define Classes In Lisp**: `define-objc-class` and `define-objc-method` define Objective-C classes and methods from Lisp
- **Live Development**: Connect to an iOS app via SLIME/SLY and redefine code at runtime

**Best For:** Best for writing macOS and iOS applications in Common Lisp, or porting LispWorks Objective-C code.

**Note:** iOS support needs a fork of ECL, and GCD use on macOS needs a safepoint build of SBCL.

**Upstream:** [Project source](https://github.com/lispnik/objc)

**ocicl recipes:** [objc](https://github.com/ocicl/objc/blob/main/README.org)

**ocicl registry names:** `objc`

---
