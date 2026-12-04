# Languages: Compilers-Transpilers

8 libraries

---

## parenscript

**System Name:** `parenscript`

**Purpose:** Translator from extended CL subset to JavaScript.

**Why Use It:**
- **CL to JavaScript**: Write JavaScript in Lisp syntax
- **Full Macro Power**: Lisp macros for JavaScript
- **No Runtime Dependencies**: Generated code runs as-is
- **Native Types**: Works with native JavaScript types
- **Native Calling**: Call JavaScript code without bindings
- **Readable Output**: Generates concise, idiomatic JavaScript
- **Efficient**: Minimal overhead, nearly as fast as hand-written JS
- **Debugger-Friendly**: Preserves identifier names

**Best For:** Writing JavaScript using Common Lisp.

**Note:** BSD license. Widely used for web development.

**ocicl recipes:** [parenscript](https://github.com/ocicl/parenscript/blob/master/README.org)

**ocicl registry names:** `parenscript`

---


## jwacs

**System Name:** `jwacs`

**Purpose:** JavaScript With Advanced Continuation Support - transforms extended JavaScript with continuations to standard JavaScript.

**Why Use It:**
- **Continuation Support**: Adds continuation support to JavaScript
- **CPS Transformation**: Transforms continuation code to regular JavaScript
- **Browser Compatible**: Output runs in any standards-compliant browser
- **Advanced Control Flow**: Enable sophisticated control flow in JavaScript
- **JavaScript Parser**: Includes full JavaScript parsing capabilities

**Best For:** Advanced JavaScript transformations, continuation-passing style, JavaScript compiler research.

**Note:** MIT license.

**ocicl recipes:** [jwacs](https://github.com/ocicl/jwacs/blob/master/README.org)

**ocicl registry names:** `jwacs`

---


## f2cl

**System Name:** `f2cl`

**Purpose:** F2CL: Fortran to Lisp converter.

**Why Use It:**
- **Fortran Translation**: Convert Fortran code to Common Lisp
- **Scientific Computing**: Port Fortran numerical libraries to Lisp
- **Runtime Library**: Includes f2cl-lib runtime support for converted code
- **Legacy Code**: Modernize legacy Fortran codebases
- **LAPACK/BLAS**: Foundation for porting mathematical libraries
- **ASDF Integration**: Uses f2cl-asdf for building converted Fortran

**Best For:** Porting Fortran numerical libraries to Common Lisp, accessing legacy Fortran code, or building scientific computing applications.

---


## js

**System Name:** `cl-js`

**Purpose:** JavaScript-to-CL compiler and runtime.

**Why Use It:**
- **JS to CL**: Compile JavaScript to Common Lisp
- **Runtime**: JavaScript runtime in Common Lisp
- **Parser Integration**: Uses parse-js for parsing
- **Date Support**: Optional local-time integration

**Best For:** JavaScript interop, web development, JavaScript execution in Lisp.

**Note:** Licensed under MIT. Author: Marijn Haverbeke. Uses parse-js library.

**ocicl recipes:** [js](https://github.com/ocicl/js/blob/master/README.org)

**ocicl registry names:** `cl-js`

---


## quilc

**System Names:** `boondoggle-tests`, `boondoggle`, `cl-quil-benchmarking`, `cl-quil-tests`, `cl-quil`, `quilc-tests`, `quilc`

**Purpose:** The optimizing Quil compiler.

**Why Use It:**
- **Quil Compiler**: Optimizing compiler for the quantum instruction language Quil
- **Two Projects**: `cl-quil` parses, compiles and optimizes Quil code; `quilc` provides the external interface
- **Flexible Interface**: Use the `quilc` binary directly or communicate with an RPCQ server
- **Custom Gates**: Quil's `DEFGATE` defines new non-standard gates

**Best For:** Compiling and optimizing quantum programs written in Quil.

**Upstream:** [Project source](https://github.com/quil-lang/quilc)

**ocicl recipes:** [quilc](https://github.com/ocicl/quilc/blob/master/README.org)

---


## Vacietis

**System Names:** `vacietis`, `vacietis.vcc`

**Purpose:** C to Common Lisp compiler.

**Why Use It:**
- **C Compiler**: Loads C code into a Common Lisp runtime as though it were Lisp code
- **Same Conventions**: Compiled C uses the regular CL calling convention and numerical representations
- **Array Memory**: C memory is backed by regular Common Lisp arrays
- **Portable libc**: Ships a libc implemented in portable Common Lisp
- **Reader Based**: C is read through a readtable, `vacietis:c-readtable`

**Best For:** Running C source inside a Common Lisp image.

**Upstream:** [Project source](https://github.com/vsedach/Vacietis)

**ocicl recipes:** [Vacietis](https://github.com/ocicl/Vacietis/blob/master/README.org)

**ocicl registry names:** `vacietis`, `vacietis.vcc`

---


## valtan

**System Name:** `valtan`

**Purpose:** Common Lisp to JavaScript compiler.

**Why Use It:**
- **Lisp to JavaScript**: Compiles Common Lisp to JavaScript
- **Source Maps**: Generates source-maps to aid debugging
- **JS Integration**: Integrates with other JavaScript libraries
- **Macros**: Can use Common Lisp macros, including to generate React components
- **Build Output**: Supports obfuscation and minification after building with webpack

**Best For:** Best for writing browser or React front ends in Common Lisp.

**Upstream:** [Project source](https://github.com/cxxxr/valtan)

**ocicl recipes:** [valtan](https://github.com/ocicl/valtan/blob/master/README.org)

**ocicl registry names:** `valtan`

---


## whistler

**System Name:** `whistler`

**Purpose:** A Lisp dialect that compiles to eBPF bytecode. Self-contained compiler with no C toolchain dependency.

**Why Use It:**
- **No C Toolchain**: Self-contained Common Lisp compiler (~7,000 lines). No LLVM, no clang, no kernel headers
- **Real Metaprogramming**: eBPF patterns become hygienic macros instead of C preprocessor tricks
- **Compiler-Aware Abstractions**: Struct accessors, protocol helpers, and map operations optimized intentionally
- **Automatic CO-RE**: Struct identity preserved; CO-RE relocations emitted automatically
- **Interactive Development**: Full REPL — compile, load, attach, inspect maps from one Lisp image
- **Pure Lisp Loader**: Load BPF programs, create maps, attach (kprobe, uprobe, tracepoint, XDP, TC, cgroup) without libbpf
- **Code Quality**: Matches or beats clang -O2 instruction counts

**Best For:** Writing eBPF programs (XDP, kprobe, tracepoint, TC, cgroup) with Lisp macros and REPL-driven development.

**Note:** MIT license. Requires SBCL and Linux kernel 5.3+. Emits valid ELF .bpf.o files.

**ocicl recipes:** [whistler](https://github.com/ocicl/whistler/blob/main/README.org)

**Additional ASDF systems:** `whistler/loader`

**ocicl registry names:** `whistler`, `whistler/loader`

---
