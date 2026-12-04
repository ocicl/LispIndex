# Meta-Programming: Iteration

18 libraries

---

## iterate

**System Name:** `iterate`

**Purpose:** Lispy and extensible loop facility.

**Why Use It:**
- **Lispy Syntax**: More Lispy than LOOP
- **Extensible**: Easy to add new clauses
- **Powerful**: At least as powerful as LOOP
- **Better Errors**: Better error messages than LOOP
- **Code Walker**: Can analyze iteration code
- **Maintained Fork**: Active maintenance on common-lisp.net

**Best For:** Iteration when you want something more Lispy than LOOP.

**Note:** Version 1.6.0. Preferred by many over LOOP.

**ocicl recipes:** [iterate](https://github.com/ocicl/iterate/blob/main/README.org)

**ocicl registry names:** `iterate`

---


## series

**System Name:** `series`

**Purpose:** Series data structure for functional-style iteration.

**Why Use It:**
- **Functional Style**: Process sequences functionally
- **Lazy Evaluation**: Series are lazy/on-demand
- **Optimizing**: Can optimize to efficient loops
- **Richard Waters**: Classic library by Richard Waters
- **No Consing**: Can compile to non-consing code
- **MIT License**: Permissive licensing

**Best For:** Functional-style sequence processing with optimization.

**Note:** Classic CL library. See http://series.sourceforge.net/

**ocicl recipes:** [series](https://github.com/ocicl/series/blob/master/README.org)

**ocicl registry names:** `series`

---


## for

**System Name:** `for`

**Purpose:** Extensible iteration macro library (Shinmera).

**Why Use It:**
- **Iteration**: Flexible iteration constructs
- **Extensible**: Define custom iteration clauses
- **Shinmera Project**: Part of Shinmera's ecosystem
- **Repository Moved**: Now on Codeberg (shinmera.com/projects/for)

**Best For:** Custom iteration patterns, alternative to LOOP/ITERATE.

**Note:** Repository moved from GitHub to Codeberg in August 2025.

**ocicl recipes:** [for](https://github.com/ocicl/for/blob/master/README.org)

**ocicl registry names:** `for`

---


## trivial-do

**System Name:** `trivial-do`

**Purpose:** Additional dolist-style iteration macros for convenient looping.

**Why Use It:**
- **doalist**: Iterate key-value pairs of alist
- **dohash**: Iterate key-value pairs of hash-table
- **dolist***: dolist with position variable
- **doplist**: Iterate key-value pairs of plist
- **doseq**: Iterate values of sequence
- **doseq***: Iterate sequence with position variable

**Best For:** Iterating alists/plists/hash-tables, position-aware looping, cleaner iteration code.

**Note:** All macros support optional return-form.

**ocicl recipes:** [trivial-do](https://github.com/ocicl/trivial-do/blob/master/README.org)

**ocicl registry names:** `trivial-do`

---


## cl-itertools

**System Name:** `cl-itertools`

**Purpose:** Port of Python's itertools library to Common Lisp.

**Why Use It:**
- **Python Compatibility**: Familiar API for Python developers
- **Coroutine-Based**: Built on cl-coroutine for efficient iteration
- **Rich Operators**: imap, ifilter, ichain, izip, igroupby, and more
- **ITERATE Integration**: Driver for ITERATE macro

**Best For:** Lazy sequence processing, iterator-based algorithms, Python-style iteration.

**Note:** Prefix "i" added to function names to avoid CL name collisions.

**ocicl recipes:** [cl-itertools](https://github.com/ocicl/cl-itertools/blob/master/README.org)

**ocicl registry names:** `cl-itertools`

---


## cl-lc

**System Name:** `cl-lc`

**Purpose:** List comprehensions for Common Lisp using Iterate as backend.

**Why Use It:**
- **Pythonic Syntax**: Familiar list comprehension syntax for Lisp
- **Iterate Integration**: Compiles to efficient Iterate loops rather than LOOP
- **Multiple Comprehensions**: list-of, count-of, sum-of, product-of, any-of, all-of, dict-of
- **Destructuring Support**: Can destructure in generators
- **Parallel Generators**: Support for parallel iteration
- **Extensible**: Inherits Iterate's extensibility for custom iteration patterns

**Best For:** Developers familiar with list comprehensions from Python/Haskell, data processing tasks.

**ocicl recipes:** [cl-lc](https://github.com/ocicl/cl-lc/blob/master/README.org)

**ocicl registry names:** `cl-lc`

---


## com.clearly-useful.iterate-plus

**System Name:** `com.clearly-useful.iterate+`

**Purpose:** Iterate extensions for sequences and iterators.

**Why Use It:**
- **Per Keyword**: New iterate driver for enhanced iteration
- **Four Styles**: IN (seq), ON (tails), ACROSS (indexable), OF (iterator)
- **Generic**: Works with seq, indexable, associative, and iterator protocols
- **Cleanup**: Ensures iterator-finish! is called
- **Seamless Integration**: Works with existing iterate code

**Best For:** Advanced iteration, generic collection processing, functional programming with iterate.

**Note:** Must :use package for symbol equality with iterate. Requires generic-collection-interface protocols.

**ocicl recipes:** [com.clearly-useful.iterate-plus](https://github.com/ocicl/com.clearly-useful.iterate-plus/blob/master/README.org)

**ocicl registry names:** `com.clearly-useful.iterate_plus`

---


## com.clearly-useful.iterator-protocol

**System Name:** `com.clearly-useful.iterator-protocol`

**Purpose:** Simple iterator protocol with minimal stateful iteration.

**Why Use It:**
- **Minimal Protocol**: Just iterator-next! and iterator-finish! methods
- **Seq Integration**: Works with sequence protocol
- **Built-in Support**: Vectors, arrays, and seq implementations
- **Dynamic Extent**: Designed for local use, not passing around
- **Clean Abstraction**: Hide iteration details behind constructs

**Best For:** Implementing iteration for custom types, lazy evaluation, resource cleanup, generic iteration.

**Note:** Intentionally minimal. Do-iterator macro like dolist. Iterators are stateful and should have dynamic extent.

**ocicl recipes:** [com.clearly-useful.iterator-protocol](https://github.com/ocicl/com.clearly-useful.iterator-protocol/blob/master/README.org)

**ocicl registry names:** `com.clearly-useful.iterator-protocol`

---


## gtwiwtg

**System Name:** `gtwiwtg`

**Purpose:** Generators (lazy iterators) The Way I Want Them Generated - composable lazy sequences.

**Why Use It:**
- **Lazy Evaluation**: Process infinite sequences without memory explosion (ranges, primes, Fibonacci)
- **Functional Composition**: map!, filter!, inflate! for building complex generators from simple ones
- **Multiple Constructors**: ranges, sequences, files (lines/chars/bytes), recurrence relations, thunks, noise
- **Rich Combinators**: zip!, concat!, merge!, intersperse!, indexed!, skip!, truncate!
- **Flexible Consumers**: for macro, fold accumulator, collect, take, pick-out, argmax/argmin
- **Memory Efficient**: Generate large sequences (permutations, Cartesian products) without storing all values

**Best For:** Lazy evaluation, infinite sequences, memory-constrained iteration, functional programming, streaming data.

**ocicl recipes:** [gtwiwtg](https://github.com/ocicl/gtwiwtg/blob/master/README.org)

**ocicl registry names:** `gtwiwtg`

---


## Khazern

**System Name:** `khazern`, `khazern-intrinsic`, `khazern-extrinsic`

**Purpose:** Portable and extensible Common Lisp LOOP implementation.

**Why Use It:**
- **LOOP Replacement**: Can replace built-in LOOP in existing implementations
- **Portable**: Works across multiple Common Lisp implementations
- **Extensible**: Highly customizable LOOP facility
- **Intrinsic/Extrinsic**: Load as replacement or coexist with native LOOP
- **S-Expressions Project**: Part of the S-Expressionists project

**Best For:** Custom LOOP extensions, portable LOOP implementation, LOOP research.

**Note:** BSD license. Originally from SICL.

**ocicl recipes:** [Khazern](https://github.com/ocicl/Khazern/blob/master/README.org)

**Additional ASDF systems:** `khazern-extension`, `khazern-extension-extrinsic`, `khazern-extension-intrinsic`

**ocicl registry names:** `khazern`, `khazern-extension`, `khazern-extension-extrinsic`, `khazern-extension-intrinsic`, `khazern-extrinsic`, `khazern-intrinsic`, `khazern-sequence-intrinsic`

---


## loop-continue

**System Name:** `loop-continue`

**Purpose:** Extension to the CL:LOOP macro: CONTINUE, TAG, GO.

**Why Use It:**
- **LOOP Extension**: Adds CONTINUE, TAG, and GO to LOOP
- **Control Flow**: Enhanced loop control flow operations
- **Multiple Implementations**: Supports SBCL, CMUCL, CCL, Allegro, CLASP, ABCL, ECL
- **Fallback**: Graceful fallback for unsupported implementations
- **Enable/Disable**: Can be enabled or disabled as needed
- **MIT-LOOP**: Based on MIT LOOP implementation

**Best For:** Complex loop logic requiring early continuation, labeled jumps, or enhanced control flow within LOOP constructs.

**ocicl recipes:** [loop-continue](https://github.com/ocicl/loop-continue/blob/master/README.org)

**ocicl registry names:** `loop-continue`

---


## stateless-iterators

**System Name:** `stateless-iterators`

**Purpose:** Stateless iterators similar to those in Lua or Julia.

**Why Use It:**
- **Stateless Design**: Iterators without mutable state
- **Functional Style**: Pure functional iteration
- **Serapeum Integration**: Uses Serapeum utilities
- **Composable**: Combine iterators easily
- **2-clause BSD**: Permissive licensing

**Best For:** Functional programming projects that prefer stateless iteration patterns over stateful iteration.

**ocicl recipes:** [stateless-iterators](https://github.com/ocicl/stateless-iterators/blob/master/README.org)

**ocicl registry names:** `stateless-iterators`

---


## charje.loop

**System Name:** `charje.loop`

**Purpose:** Ergonomic, extensible, efficient loop library for Common Lisp.

**Why Use It:**
- **Ergonomic Syntax**: Clean and intuitive iteration syntax
- **Extensible**: Easy to add custom iteration patterns
- **Efficient**: Compiles to performant code
- **Modern Design**: Contemporary approach to iteration
- **Alternative to LOOP**: Modern replacement for CL:LOOP

**Best For:** Projects wanting a modern, ergonomic iteration facility with good extensibility.

**Note:** Hosted on SourceHut, actively maintained.

**ocicl recipes:** [charje.loop](https://github.com/ocicl/charje.loop/blob/master/README.org)

**ocicl registry names:** `charje.loop`

---


## cl-transducers

**System Name:** `transducers`

**Purpose:** Ergonomic, efficient data processing.

**Why Use It:**
- **No Intermediate Allocation**: Chain operations like `map` and `filter` without allocating memory between steps
- **Data-Source Agnostic**: Works over lists, vectors, large files or infinite generators
- **Not Lazy**: Transducers have nothing to do with lazy evaluation
- **Composable**: Combine steps with `comp` inside `transduce`

**Best For:** Processing collections or large data sources with composable transformation steps.

**Upstream:** [Project source](https://github.com/fosskers/cl-transducers)

**ocicl recipes:** [cl-transducers](https://github.com/ocicl/cl-transducers/blob/master/README.org)

**ocicl registry names:** `transducers`

---


## doplus

**System Name:** `doplus`

**Purpose:** Extended DO iteration macro for Common Lisp.

**Why Use It:**
- **Iteration DSL**: A higher-level DSL over `CL:DO`, written DO+
- **No Code Walker**: Designed so iteration does not require a code walker
- **Extensible**: Extensions are written as ordinary macros that produce doplus syntax
- **SLIME Friendly**: Uses regular macros and dummy top-level macros so SLIME completion works
- **Atomic Stepping**: Supports atomic initialization and stepping of iteration variables

**Best For:** Programmers who want an extensible iteration construct simpler than LOOP or iterate.

**Upstream:** [Project source](https://github.com/alessiostalla/doplus)

**ocicl recipes:** [doplus](https://github.com/ocicl/doplus/blob/master/README.org)

**ocicl registry names:** `doplus`

---


## hu.dwim.reiterate

**System Name:** `hu.dwim.reiterate`

**Purpose:** Iteration framework for Common Lisp.

**Why Use It:**
- **Iterate Rewrite**: Advanced iteration library that is mostly a rewrite of iterate using a proper code walker
- **Code Walking Fixes**: Addresses iterate problems inside delimited continuations and the Lisp to SQL query compiler in hu.dwim.perec
- **Source Locations**: Retains cons cell identity where possible so jumping to source inside a form works in Slime
- **Compat Layer**: Goal is an improved API plus a compatibility layer for use as a drop-in replacement for iterate

**Best For:** Developers whose iterate usage conflicts with code walking.

**Note:** About 80% complete and unworked on for years; the author invites someone to take over.

**Upstream:** [Project source](https://github.com/hu-dwim/hu.dwim.reiterate)

**ocicl recipes:** [hu.dwim.reiterate](https://github.com/ocicl/hu.dwim.reiterate/blob/master/README.org)

**ocicl registry names:** `hu.dwim.reiterate`

---


## star

**System Name:** `org.tfeb.star`

**Purpose:** Štar: an iteration construct for Common Lisp.

**Upstream:** [Project source](https://tfeb.org/computer/repos/star)

**ocicl recipes:** [star](https://github.com/ocicl/star/blob/master/README.org)

**ocicl registry names:** `org.tfeb.star`

---


## tm

**System Name:** `tm`

**Purpose:** Common Lisp formalized iteration library.

**Upstream:** [Project source](https://github.com/Antigonus/tm)

**ocicl recipes:** [tm](https://github.com/ocicl/tm/blob/master/README.org)

---
