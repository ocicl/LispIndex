# Meta-Programming: Places-Variables

5 libraries

---

## global-vars

**System Name:** `global-vars`

**Purpose:** Define efficient, true global variables (not special variables).

**Why Use It:**
- **True Globals**: Cannot be dynamically bound (compiler error if attempted)
- **More Efficient**: Faster than special variables, especially with threads
- **Clear Intent**: Communicate usage different from special variables
- **defvar/defparameter Style**: Similar macros (`define-global-var`, `define-global-parameter`)
- **Compile-time Optimization**: Values known at compile time enable optimizations
- **Load-time Variants**: `*` variants evaluate at load time

**Best For:** Variables that should never be dynamically bound.

**Note:** Compiler-supported true globals where available.

**ocicl recipes:** [global-vars](https://github.com/ocicl/global-vars/blob/main/README.org)

**ocicl registry names:** `global-vars`

---


## cl-locatives

**System Name:** `cl-locatives`

**Purpose:** First-class references to places (Lisp equivalent of pointers without arithmetic).

**Why Use It:**
- **First-Class Places**: Make SETF places first-class objects
- **Pointer-Like Semantics**: Similar to C pointers but without arithmetic
- **Simple API**: locative-for macro and dereference function
- **C Code Porting**: Useful for porting C code using pointers and by-reference values
- **Multiple Values Support**: Can handle multiple values via locative-writer

**Best For:** Porting C code to Lisp, implementing data structures requiring references.

**ocicl recipes:** [cl-locatives](https://github.com/ocicl/cl-locatives/blob/master/README.org)

**ocicl registry names:** `cl-locatives`

---


## trivial-update

**System Name:** `trivial-update`

**Purpose:** Easy modification of places with any given function.

**Why Use It:**
- **Place Updating**: `update` replaces the value at a place by applying a function to it
- **Extra Arguments**: Additional arguments are passed to the function after the old value
- **Partial Application**: Partial application lets the old value go in any argument position
- **Complex Places**: Most useful when the place has complex structure

**Best For:** Best for modifying nested places with a function without writing the place twice.

**Upstream:** [Project source](https://github.com/cbaggers/trivial-update)

**ocicl recipes:** [trivial-update](https://github.com/ocicl/trivial-update/blob/master/README.org)

**ocicl registry names:** `trivial-update`

---


## trivial-variable-bindings

**System Name:** `trivial-variable-bindings`

**Purpose:** A Common Lisp library that offers a way to handle associations between a place-holder (aka. variable) and a value.

**Why Use It:**
- **Place-Holders**: `place-holder` class represents a named variable
- **Variable Bindings**: `variable-binding` class associates a place-holder with a value
- **Companion Library**: README points to trivial-filter as an example application

**Best For:** Best for code that needs simple associations between named place-holders and values.

**Upstream:** [Project source](https://gitlab.com/ediethelm/trivial-variable-bindings)

**ocicl recipes:** [trivial-variable-bindings](https://github.com/ocicl/trivial-variable-bindings/blob/master/README.org)

**ocicl registry names:** `trivial-variable-bindings`

---


## with-setf

**System Name:** `with-setf`

**Purpose:** Macros for setting a place for the duration of a scope.

**Why Use It:**
- **Scoped Assignment**: `with-setf` sets a place for the duration of a scope, then restores the original value
- **Unwind Safe**: Contains an implicit `unwind-protect` so the value is restored on non-local exit
- **Multiple Places**: `with-setf*` sets several places at once

**Best For:** Best for APIs built around mutating state, such as OpenGL contexts, where you want scope-based changes.

**Upstream:** [Project source](https://github.com/cbaggers/with-setf)

**ocicl recipes:** [with-setf](https://github.com/ocicl/with-setf/blob/master/README.org)

**ocicl registry names:** `with-setf`

---
