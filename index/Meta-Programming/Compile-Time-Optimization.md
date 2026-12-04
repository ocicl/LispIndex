# Meta-Programming: Compile-Time-Optimization

9 libraries

---

## compiler-macro-notes

**System Name:** `compiler-macro-notes`

**Purpose:** Compiler macro notes system (non-warning compilation notes).

**Why Use It:**
- **Compiler Notes**: Treat compiler notes separately from warnings
- **Optimization Notes**: Track optimization failures
- **Muffleable**: Selectively muffle note types
- **Swank/SLIME**: Integration with SLIME
- **No Nonlocal Exits**: Designed for proper expansion tracking

**Best For:** Libraries wanting to report compiler optimization notes.

**ocicl recipes:** [compiler-macro-notes](https://github.com/ocicl/compiler-macro-notes/blob/master/README.org)

**ocicl registry names:** `compiler-macro-notes`

---


## static-dispatch

**System Name:** `static-dispatch`

**Purpose:** Compile-time generic function dispatch (overloading) for performance-critical code.

**Why Use It:**
- **Static Dispatch**: Generic functions dispatched at compile-time (speed 3)
- **No Runtime Overhead**: Eliminates dynamic dispatch when types known
- **Overloading Support**: Function overloading via (space 3) declaration
- **Drop-In Replacement**: Use STATIC-DISPATCH-CL package instead of CL
- **Method Combinations**: Supports standard and user-defined combinations
- **EQL Specializers**: Supports EQL methods with constant/declared types
- **Fallback**: Falls back to dynamic dispatch when types unknown

**Best For:** Performance-critical numeric code, generic arithmetic/comparison, hot paths.

**Note:** Requires type declarations. Uses cl-form-types except on SBCL.

**ocicl recipes:** [static-dispatch](https://github.com/ocicl/static-dispatch/blob/master/README.org)

**ocicl registry names:** `static-dispatch`

---


## constantfold

**System Name:** `constantfold`

**Purpose:** User-defined constant folding facility for compile-time optimization.

**Why Use It:**
- **Compile-Time Evaluation**: Define which expressions can be constant-folded
- **Custom Folding Rules**: Specify your own constant folding behavior
- **Optimization Support**: Improve compiled code performance
- **Flexible Configuration**: Use Trivia pattern matching for folding rules

**Best For:** Compiler optimization, DSL implementation, performance-critical code generation.

**Note:** LGPL licensed. Depends on Trivia, Alexandria, iterate, lisp-namespace.

**ocicl recipes:** [constantfold](https://github.com/ocicl/constantfold/blob/master/README.org)

**ocicl registry names:** `constantfold`

---


## inner-conditional

**System Name:** `inner-conditional`

**Purpose:** Macros which optimize out inner conditional jumping.

**Why Use It:**
- **Optimization**: Eliminate redundant conditional checks
- **Control Flow**: Optimize nested conditionals
- **Macro Suite**: Series of optimization macros
- **Performance**: Reduce branch overhead
- **Code Generation**: Smarter conditional expansion

**Best For:** Performance optimization, reducing branches, code generation.

**Note:** Licensed under LLGPL. Author: Masataro Asai. Depends on Iterate, Alexandria, cl-syntax-annot, Trivia.

**ocicl recipes:** [inner-conditional](https://github.com/ocicl/inner-conditional/blob/master/README.org)

**ocicl registry names:** `inner-conditional`

---


## tailrec

**System Name:** `tailrec`

**Purpose:** Guaranteed tail call optimization.

**Why Use It:**
- **Tail Call Optimization**: Guaranteed TCO regardless of compiler
- **Macro-Based**: Uses macros to ensure tail recursion
- **Portable**: Works across implementations
- **Trivial Macroexpand All**: Code transformation support
- **Alexandria**: Common utilities
- **Source Form Tracking**: Better error messages
- **GPL License**: GNU GPL

**Best For:** Applications requiring guaranteed tail call optimization for recursive algorithms where stack overflow is a concern.

**ocicl recipes:** [tailrec](https://github.com/ocicl/tailrec/blob/master/README.org)

**ocicl registry names:** `tailrec`

---


## policy-cond

**System Name:** `policy-cond`

**Purpose:** Tools to insert code based on compiler policy.

**Why Use It:**
- **Policy-Based Compilation**: Execute code conditionally based on OPTIMIZE declarations
- **Expectations**: Contract-like dynamic checking that respects compiler policy
- **Performance Tuning**: Enable/disable checks based on speed vs safety settings
- **Portable**: Works across SBCL, LispWorks, CMUCL, CCL, Allegro, and others
- **Macro-based**: Compile-time decisions for zero runtime overhead
- **Debug-Friendly**: Automatically include/exclude debugging code based on policy
- **BSD License**: Permissive 3-clause BSD license

**Best For:** Library authors who want to provide debug-friendly code in development that compiles away in production, or applications with performance-critical sections.

**ocicl recipes:** [policy-cond](https://github.com/ocicl/policy-cond/blob/master/README.org)

**ocicl registry names:** `policy-cond`

---


## hu.dwim.partial-eval

**System Name:** `hu.dwim.partial-eval`

**Purpose:** Partial evaluation framework for Common Lisp.

**Upstream:** [Project source](https://github.com/hu-dwim/hu.dwim.partial-eval)

**ocicl recipes:** [hu.dwim.partial-eval](https://github.com/ocicl/hu.dwim.partial-eval/blob/master/README.org)

---


## Loopus

**System Names:** `loopus`, `loopus.sb-simd`

**Purpose:** A portable loop optimization framework for Common Lisp.

**Why Use It:**
- **Loop Optimization**: Portable loop optimization framework for Common Lisp
- **Two Uses**: Can be a building block for a compiler or used directly by application programmers via macros

**Best For:** Programmers interested in loop optimization and contributing to its early development.

**Note:** The README says it is not yet as sophisticated as the author would like.

**Upstream:** [Project source](https://github.com/marcoheisig/Loopus)

**ocicl recipes:** [Loopus](https://github.com/ocicl/Loopus/blob/master/README.org)

---


## trivial-tco

**System Name:** `trivial-tco`

**Purpose:** A Common Lisp library to assist in ensuring certain code is executed with tail call optimizations enabled.

**Upstream:** [Project source](https://github.com/rmoritz/trivial-tco)

**ocicl recipes:** [trivial-tco](https://github.com/ocicl/trivial-tco/blob/master/README.org)

**ocicl registry names:** `trivial-tco`

---
