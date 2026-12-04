# Meta-Programming: Control-Flow

11 libraries

---

## matrix-case

**System Name:** `matrix-case`

**Purpose:** Control flow macros for writing nested CASE statements easily.

**Why Use It:**
- **Nested Dispatch**: Simplify multi-dimensional case logic
- **Cleaner Code**: Reduce nested CASE statement complexity
- **Matrix Patterns**: Pattern matching on multiple values
- **Macro Utilities**: Convenient control flow abstractions

**Best For:** Multi-way dispatch, complex case logic, pattern matching.

**Note:** Public domain.

**ocicl recipes:** [matrix-case](https://github.com/ocicl/matrix-case/blob/master/README.org)

**ocicl registry names:** `matrix-case`

---


## enhanced-unwind-protect

**System Name:** `enhanced-unwind-protect`

**Purpose:** Enhanced UNWIND-PROTECT that detects non-local exits vs normal returns.

**Why Use It:**
- **Exit Detection**: Distinguish between normal returns and non-local exits
- **Error Handling**: Better cleanup code organization in exception scenarios
- **No Dependencies**: Pure Common Lisp with no external dependencies
- **Simple API**: Easy to use enhanced version of standard UNWIND-PROTECT

**Best For:** Advanced error handling, resource cleanup requiring exit type awareness.

**Note:** Licensed under Unlicense (Public Domain). Author: Jean-Philippe Paradis.

**ocicl recipes:** [enhanced-unwind-protect](https://github.com/ocicl/enhanced-unwind-protect/blob/master/README.org)

**ocicl registry names:** `enhanced-unwind-protect`

---


## ptc

**System Name:** `ptc`

**Purpose:** Proper Tail Calls for CL.

**Why Use It:**
- **Tail Call Optimization**: Portable tail call optimization across implementations
- **No Dependencies**: Zero dependencies for simplicity
- **Recursive Algorithms**: Enable deeply recursive algorithms without stack overflow
- **Portable**: Works on implementations without native TCO
- **Macro-based**: Compile-time transformation
- **Minimal**: Single file, focused implementation
- **MIT License**: Permissive licensing

**Best For:** Functional programming patterns, recursive algorithms, or porting code from Scheme and other languages with guaranteed tail call optimization.

**ocicl recipes:** [ptc](https://github.com/ocicl/ptc/blob/master/README.org)

**ocicl registry names:** `ptc`

---


## string-case

**System Name:** `string-case`

**Purpose:** Macro that generates specialized decision trees to dispatch on string equality.

**Why Use It:**
- **Optimized Dispatch**: Efficient string-based dispatch
- **Decision Trees**: Generates optimal decision trees
- **Performance**: Faster than naive string comparison chains
- **Compile-Time**: Optimization happens at compile time
- **3-clause BSD**: Permissive licensing

**Best For:** Applications with many string-based dispatch cases (parsers, command processors) where performance matters.

**ocicl recipes:** [string-case](https://github.com/ocicl/string-case/blob/master/README.org)

**ocicl registry names:** `string-case`

---


## cl-rail

**System Name:** `rail`

**Purpose:** Common Lisp functions for railway-oriented programming.

**Upstream:** [Project source](https://github.com/marad/cl-rail)

**ocicl recipes:** [cl-rail](https://github.com/ocicl/cl-rail/blob/master/README.org)

**ocicl registry names:** `rail`

---


## named-let

**System Name:** `named-let`

**Purpose:** Named LET special form for Common Lisp -- a Scheme-style named let.

**Why Use It:**
- **Scheme Binding Forms**: Provides `named-let`, `named-lambda`, `letrec`, `letrec*`, `flambda`, and a Lisp-1 style `define`
- **Extended let**: `let` accepts an optional name for recursion, `_` ignored bindings, and multi-form inits
- **No Dependencies**: Needs nothing beyond Common Lisp
- **Optional Shadowing**: Shadowing-import `let` to replace it, or just use `named-let` for the named form

**Best For:** Best for Common Lisp programmers who want Scheme-style local recursion and self-reference.

**Note:** The `NAMED-LET` package shadows `COMMON-LISP:LET`, so it must be shadowing-imported to use the extended `let`.

**Upstream:** [Project source](https://github.com/jrm-code-project/named-let)

**ocicl recipes:** [named-let](https://github.com/ocicl/named-let/blob/main/README.org)

---


## recur

**System Name:** `recur`

**Purpose:** A recursion utility for Common Lisp.

**Why Use It:**
- **Named LET**: Provides a single macro, `recur:recur`, replacing Scheme's named-LET
- **Scheme Idiom**: Lets Scheme-style named iteration be written directly in Common Lisp

**Best For:** Lisp programmers who like the Scheme named-LET looping idiom.

**Note:** Tail recursion is not strictly supported, though many implementations support it with suitable OPTIMIZE declarations.

**Upstream:** [Project source](https://github.com/stylewarning/recur)

**ocicl recipes:** [recur](https://github.com/ocicl/recur/blob/master/README.org)

**ocicl registry names:** `recur`

---


## simple-flow-dispatcher

**System Name:** `simple-flow-dispatcher`

**Purpose:** Trivial dispatcher for cl-flow system.

**Upstream:** [Project source](https://github.com/borodust/simple-flow-dispatcher)

**ocicl recipes:** [simple-flow-dispatcher](https://github.com/ocicl/simple-flow-dispatcher/blob/master/README.org)

**ocicl registry names:** `simple-flow-dispatcher`

---


## trivial-with

**System Name:** `trivial-with`

**Purpose:** Replace nested with-xxx invocations with a single with:all form.

**Why Use It:**
- **Flatten Nesting**: `with:all` collapses many nested `with-` forms into one
- **Macro Expansion**: Expands into ordinary nested `with-xxx` forms
- **Captured Values**: `side-effect` stores the return value of a `with-` form in a variable

**Best For:** Best for code with many nested `with-` forms that clutter the layout.

**Upstream:** [Project source](https://github.com/stacksmith/trivial-with)

**ocicl recipes:** [trivial-with](https://github.com/ocicl/trivial-with/blob/master/README.org)

**ocicl registry names:** `trivial-with`

---


## with-branching

**System Name:** `with-branching`

**Purpose:** An implementation of macroexpand-time conditionalization.

**Why Use It:**
- **Macroexpand-Time Branching**: Branches at macroexpansion time in portable Common Lisp
- **Avoid Closing Over**: Main use is avoiding closing over variables for performance
- **Serapeum Equivalent**: Available in Serapeum as `with-boolean`, `boolean-if`, `boolean-when` and `boolean-unless`

**Best For:** Best for generating specialized closures that skip runtime checks of flag variables.

**Upstream:** [Project source](https://github.com/phoe/with-branching)

**ocicl recipes:** [with-branching](https://github.com/ocicl/with-branching/blob/master/README.org)

**ocicl registry names:** `with-branching`

---


## with-contexts

**System Name:** `with-contexts`

**Purpose:** A WITH macro for context management inspired by Python.

**Upstream:** [Project source](https://gitlab.common-lisp.net/mantoniotti/with-contexts)

**ocicl recipes:** [with-contexts](https://github.com/ocicl/with-contexts/blob/master/README.org)

**ocicl registry names:** `with-contexts`

---
