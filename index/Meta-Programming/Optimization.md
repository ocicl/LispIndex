# Meta-Programming: Optimization

7 libraries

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


## defmemo

**System Name:** `defmemo`

**Purpose:** Memoizing defun.

**Why Use It:**
- **Automatic Memoization**: Cache function results automatically
- **Performance**: Speed up repeated function calls with same arguments
- **Garbage Collection**: Weak references via trivial-garbage
- **Simple API**: Drop-in replacement for defun
- **Alexandria Integration**: Built on solid utilities

**Best For:** Optimizing pure functions with expensive computations.

**Note:** Licensed under Unlicense (Public Domain). Author: Orivej Desh.

**ocicl recipes:** [defmemo](https://github.com/ocicl/defmemo/blob/master/README.org)

**ocicl registry names:** `defmemo`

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


## hu.dwim.partial-eval

**System Name:** `hu.dwim.partial-eval`

**Purpose:** Partial evaluation framework for Common Lisp.

**Upstream:** [Project source](https://github.com/hu-dwim/hu.dwim.partial-eval)

**ocicl recipes:** [hu.dwim.partial-eval](https://github.com/ocicl/hu.dwim.partial-eval/blob/master/README.org)

---


## Loopus

**System Names:** `loopus`, `loopus.sb-simd`

**Purpose:** A portable loop optimization framework for Common Lisp.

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
