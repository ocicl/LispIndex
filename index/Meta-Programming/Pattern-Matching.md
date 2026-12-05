# Meta-Programming: Pattern-Matching

10 libraries

---

## cl-unification

**System Name:** `cl-unification`

**Purpose:** Full-blown unification library for arbitrary CL objects.

**Why Use It:**
- **Unification**: Unify arbitrary Common Lisp objects
- **Template Language**: Sublanguage for templates with placeholders
- **Bindings**: Construct bindings for unification variables
- **Established**: Long-standing library (2004-2025)

**Best For:** Logic programming, pattern matching, and symbolic computation.

**ocicl recipes:** [cl-unification](https://github.com/ocicl/cl-unification/blob/master/README.org)

**ocicl registry names:** `cl-unification`

---


## trivia

**System Name:** `trivia`

**Purpose:** Pattern matching compiler compatible with Optima.

**Why Use It:**
- **Optima Compatible**: Drop-in replacement for Optima
- **Faster**: Runs faster than Optima
- **More Extensible**: Better `defpattern` system
- **Balland2006 Optimizer**: Advanced pattern compilation
- **Many Patterns**: Arrays, hash-tables, structs, classes, guards, etc.
- **FSet Support**: Works with FSet collections
- **Widely Used**: Very popular pattern matching library

**Best For:** Pattern matching in Common Lisp.

**Note:** Successor to Optima with better performance.

**ocicl recipes:** [trivia](https://github.com/ocicl/trivia/blob/main/README.org)

**Additional ASDF systems:** `trivia.quasiquote`, `trivia.trivial`, `trivia.cffi`, `trivia.ppcre`, `trivia.balland2006`, `trivia.level0`, `trivia.level1`, `trivia.fset`

**ocicl registry names:** `trivia`, `trivia.balland2006`, `trivia.cffi`, `trivia.fset`, `trivia.level0`, `trivia.level1`, `trivia.ppcre`, `trivia.quasiquote`, `trivia.trivial`

---


## optima

**System Name:** `optima`

**Purpose:** Optimized pattern matching library.

**Why Use It:**
- **Pattern Matching**: Comprehensive pattern matching
- **Optimized**: Uses optimization techniques from FP research
- **Many Patterns**: Constants, variables, guards, constructors, etc.
- **Extensible**: Easy to add new pattern types
- **Derived Patterns**: Define patterns in terms of others
- **Widely Used**: Very popular before Trivia

**Best For:** Pattern matching (though Trivia is now preferred).

**Note:** Trivia is the recommended successor with better performance.

**ocicl recipes:** [optima](https://github.com/ocicl/optima/blob/master/README.org)

**Additional ASDF systems:** `optima.ppcre`

**ocicl registry names:** `optima`, `optima.ppcre`

---


## cl-match

**System Name:** `cl-match`

**Purpose:** Extended ML-style pattern matching library for Common Lisp.

**Why Use It:**
- **Pattern Matching**: ML-style pattern matching for Common Lisp
- **Lisp Integration**: Works with standard Lisp data structures

**Best For:** Legacy code requiring pattern matching.

**Note:** SUPERSEDED by Optima (https://github.com/m2ym/optima). Use Optima for new projects. Licensed under LLGPL.

**ocicl recipes:** [cl-match](https://github.com/ocicl/cl-match/blob/master/README.org)

**ocicl registry names:** `cl-match`

---


## cl-pattern

**System Name:** `cl-pattern`

**Purpose:** Fast ML-like pattern matching library for Common Lisp.

**Why Use It:**
- **Fast**: Optimized pattern matching implementation
- **ML-Style**: Familiar syntax for functional programmers
- **Variable Patterns**: Match and bind values
- **Structure Patterns**: Destructure cons cells
- **Optional Patterns**: Handle optional elements
- **Constant Patterns**: Match specific values
- **lambda-match**: Combine lambda and match

**Best For:** Functional programming, data destructuring, control flow.

**Note:** Standard license. Much faster than destructuring-bind on some implementations.

**ocicl recipes:** [cl-pattern](https://github.com/ocicl/cl-pattern/blob/master/README.org)

**ocicl registry names:** `cl-pattern`

---


## dsm

**System Name:** `org.tfeb.dsm`

**Purpose:** Destructuring match for pattern matching on source code.

**Why Use It:**
- **Pattern Matching**: Generalized destructuring-bind with case-like syntax
- **Lambda Lists**: Match against lambda list patterns
- **Source Code Focus**: Designed for matching Lisp source code
- **Correctness Over Speed**: Prioritizes correctness for macro expansion
- **Extensions**: Support for literal matching extensions
- **Layers**: Modular implementation with layers

**Best For:** Macro development, pattern matching, DSL implementation, code analysis.

**Note:** By Tim Bradshaw. Pattern matching for lambda lists and source code structures.

**ocicl recipes:** [dsm](https://github.com/ocicl/dsm/blob/master/README.org)

**ocicl registry names:** `org.tfeb.dsm`

---


## optima.ppcre

**System Name:** `optima.ppcre`

**Purpose:** CL-PPCRE regular expression pattern support for optima.

**Why Use It:**
- **Regex Patterns**: Match strings with regular expressions in optima
- **Capture Groups**: Bind regex captures to variables
- **Integration**: Seamlessly combines pattern matching with regex

**Best For:** Text parsing with pattern matching, regex + destructuring, parsers.

**Note:** LLGPL by Tomohiro Matsuyama. Version 1.0. Depends on optima, alexandria, cl-ppcre.

---


## mcase

**System Name:** `mcase`

**Purpose:** Control flow macros with case comprehensiveness checking.

**Why Use It:**
- **Case Checking**: Ensure all cases are handled
- **Exhaustiveness**: Compile-time exhaustiveness checking
- **Type Safety**: Catch missing cases at compile time
- **Control Flow**: Enhanced case-like macros
- **Millet**: Implementation-dependent utilities
- **Jingoh**: Testing framework integration

**Best For:** Projects requiring exhaustive pattern matching, type-safe case handling, or compile-time case coverage verification.

**ocicl recipes:** [mcase](https://github.com/ocicl/mcase/blob/master/README.org)

**ocicl registry names:** `mcase`

---


## shadchen

**System Name:** `shadchen`

**Purpose:** Shadchen is a common lisp pattern matching library.

**Why Use It:**
- **Pattern Matching**: Pattern matching library combining destructuring with type-checking
- **Match Expression**: `MATCH` takes a value and clauses of a pattern followed by code run on success
- **Emacs Lisp Port**: An Emacs Lisp port of the library exists

**Best For:** Destructuring Lisp data with pattern matching.

**Upstream:** [Project source](https://github.com/VincentToups/shadchen)

**ocicl recipes:** [shadchen](https://github.com/ocicl/shadchen/blob/master/README.org)

**ocicl registry names:** `shadchen`

---


## toadstool

**System Name:** `toadstool`

**Purpose:** Toadstool is a library for pattern matching.

**Upstream:** [Project source](https://github.com/kisp/toadstool)

**ocicl recipes:** [toadstool](https://github.com/ocicl/toadstool/blob/master/README.org)

**ocicl registry names:** `toadstool`

---
