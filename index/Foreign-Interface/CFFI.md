# Foreign-Interface: CFFI

10 libraries

---

## grovel-locally

**System Name:** `grovel-locally`

**Purpose:** Build CFFI groveled wrappers in platform-specific system-local directories.

**Why Use It:**
- **Local Caching**: Build wrappers locally, not in source tree
- **:caching-wrapper-file**: Drop-in replacement for :wrapper-file
- **:caching-grovel-file**: Drop-in replacement for :grovel-file
- **include-local**: Include headers from :static-file
- **Platform-Specific**: Builds per-platform
- **Clean Source**: Keeps generated files out of source control

**Best For:** CFFI projects, cross-platform development, keeping sources clean.

**Note:** Intentionally builds locally - avoid if that's undesirable.

**ocicl recipes:** [grovel-locally](https://github.com/ocicl/grovel-locally/blob/master/README.org)

**ocicl registry names:** `grovel-locally`

---


## cffi-object

**System Name:** `cffi-object`

**Purpose:** Fast and convenient foreign object interoperation via CFFI with automatic memory management.

**Why Use It:**
- **CLOS Integration**: Generate CLOS classes from CFFI type definitions
- **Automatic GC**: Garbage collector manages foreign memory automatically
- **Low Overhead**: Direct pointer passing without conversion overhead
- **Unboxed Structs**: C-compatible memory layout for direct FFI use
- **By-value Assignment**: Support for copying structs and arrays
- **Reference Safety**: References prevent premature garbage collection

**Best For:** Game development, real-time applications, CFFI-heavy projects, high-performance foreign function interfaces.

**Note:** Works with any CFFI and trivial-garbage supporting implementation. Integrates with cffi-ops for compile-time optimization.

**ocicl recipes:** [cffi-object](https://github.com/ocicl/cffi-object/blob/master/README.org)

**ocicl registry names:** `cffi-object`

---


## cffi-ops

**System Name:** `cffi-ops`

**Purpose:** Write CFFI code quickly with C-like syntax and zero runtime overhead.

**Why Use It:**
- **C-like Syntax**: Dot operator-like functionality at compile time
- **Zero Runtime Overhead**: All operations expand at compile time
- **Type Inference**: Automatic type inference from CFFI declarations
- **Arrow Macros Compatible**: Fully compatible with arrow-macros package
- **Simplified CFFI**: Avoid repetitive type specifications
- **Cross-implementation**: Works on SBCL, CCL, ECL, ABCL, CLISP

**Best For:** FFI-intensive applications, C library bindings, performance-critical foreign function calls, reducing CFFI boilerplate.

**Note:** Requires implementations providing macroexpand-all. Compile-time only, no runtime overhead.

**ocicl recipes:** [cffi-ops](https://github.com/ocicl/cffi-ops/blob/master/README.org)

**ocicl registry names:** `cffi-ops`

---


## claw-utils

**System Name:** `claw-utils`

**Purpose:** Handy utilities to help with autowrapping C libraries using claw.

**Why Use It:**
- **Autowrapping Helpers**: Utilities to simplify C library binding generation
- **CLAW Integration**: Works with claw's automated binding system

**Best For:** Projects creating CFFI bindings for C libraries, especially using the claw autowrapping system.

**Note:** License unspecified. Minimal documentation. Depends on ASDF. Part of the claw ecosystem for C interop.

**ocicl recipes:** [claw-utils](https://github.com/ocicl/claw-utils/blob/master/README.org)

**ocicl registry names:** `claw-utils`

---


## more-cffi

**System Name:** `affinity`

**Purpose:** Higher layer of abstraction over CFFI (formerly called more-cffi).

**Why Use It:**
- **Simplified FFI**: Easier foreign function interface than raw CFFI
- **Structure Support**: Enhanced structure definitions with defaults
- **Function Wrappers**: Simplified function and callback definitions
- **Pointer Management**: Better pointer and memory management
- **String Handling**: Improved string array and pointer handling
- **List Integration**: Convert between Lisp lists and C arrays/pointers

**Best For:** Creating CFFI bindings, foreign library interfaces, C interoperability.

**Note:** MIT License by Hector Galbis Sanchis. Work in progress - API may change. Prioritizes ease of use over efficiency.

**ocicl recipes:** [more-cffi](https://github.com/ocicl/more-cffi/blob/master/README.org)

**ocicl registry names:** `affinity`, `more-cffi`

---


## c2ffi-blob

**System Name:** `c2ffi-blob`

**Purpose:** Precompiled c2ffi binaries for Common Lisp FFI generation.

**Why Use It:**
- **Prebuilt Binaries**: Precompiled `c2ffi` executables for several platforms
- **Claw Companion**: Intended for use with the `:claw` project
- **Build Notes**: Includes CMake and LLVM 8 build instructions

**Best For:** Projects using claw to generate FFI bindings who want a prebuilt `c2ffi`.

**Note:** Needs `libstdc++` on GNU/Linux and `libc++` on macOS.

**Upstream:** [Project source](https://github.com/borodust/c2ffi-blob)

**ocicl recipes:** [c2ffi-blob](https://github.com/ocicl/c2ffi-blob/blob/master/README.org)

---


## cl-isl

**System Name:** `cl-isl`

**Purpose:** Integer Set Library (ISL) Common Lisp ffi bindings.

**Upstream:** [Project source](https://github.com/guillaume-michel/cl-isl)

**ocicl recipes:** [cl-isl](https://github.com/ocicl/cl-isl/blob/master/README.org)

---


## cl-slp

**System Name:** `cl-slp`

**Purpose:** Common Lisp FFI bindings to OpenSLP library.

**Why Use It:**
- **OpenSLP Wrapper**: CFFI bindings to OpenSLP for discovering and advertising services over the Service Location Protocol
- **Thin Wrapper**: Wraps the OpenSLP functions directly, so the official programmer's guide applies
- **Handle Management**: `slp-open` and `slp-close` open and close the OpenSLP handle
- **Properties**: `get-property` reads SLP properties

**Best For:** Discovering and advertising network services via SLP from Lisp.

**Note:** Needs libslp.so or slp.dll available; call `slp-open` explicitly in multi-threaded programs.

**Upstream:** [Project source](https://github.com/fjames86/cl-slp)

**ocicl recipes:** [cl-slp](https://github.com/ocicl/cl-slp/blob/master/README.org)

---


## claw-support

**System Name:** `claw-support`

**Purpose:** Support utilities for CLAW (Common Lisp Autowrap).

**Upstream:** [Project source](https://github.com/borodust/claw-support)

**ocicl recipes:** [claw-support](https://github.com/ocicl/claw-support/blob/master/README.org)

**ocicl registry names:** `claw-support`

---


## verrazano

**System Names:** `verrazano`, `verrazano-runtime`

**Purpose:** A program will be created to automatically generate foreign function interface (FFI) bindings directly from C++ header files.

**Upstream:** [Project source](https://gitlab.common-lisp.net/fetter/verrazano)

**ocicl recipes:** [verrazano](https://github.com/ocicl/verrazano/blob/master/README.org)

**ocicl registry names:** `verrazano`, `verrazano-runtime`

---
