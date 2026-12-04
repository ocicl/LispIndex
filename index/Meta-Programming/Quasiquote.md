# Meta-Programming: Quasiquote

4 libraries

---

## fare-quasiquote

**System Name:** `fare-quasiquote`

**Purpose:** Pattern-matching friendly implementation of quasiquote.

**Why Use It:**
- **Trivia Integration**: Works with trivia pattern matching
- **Named Readtable**: Use with `in-readtable :fare-quasiquote`
- **Extended Quasiquote**: More powerful than standard quasiquote
- **Pattern Matching**: Match quasiquoted patterns
- **Well-Documented**: Clear examples and usage
- **Modern Design**: Redesigned for contemporary CL practices

**Best For:** Pattern matching with quasiquote, trivia users.

**Note:** Recommended for trivia-based pattern matching.

**ocicl recipes:** [fare-quasiquote](https://github.com/ocicl/fare-quasiquote/blob/main/README.org)

**Additional ASDF systems:** `fare-quasiquote-extras`, `fare-quasiquote-readtable`

**ocicl registry names:** `fare-quasiquote`, `fare-quasiquote-extras`, `fare-quasiquote-readtable`

---


## quasiquote-2.0

**System Name:** `quasiquote-2.0`

**Purpose:** Enhanced quasiquotation for writing macro-writing macros.

**Why Use It:**
- **Nested Quasiquotes**: `` works intuitively in macros
- **DIG/INJECT/SPLICE**: Core abstraction for quasiquote depth
- **Depth Control**: Optional N argument for multi-level injection
- **Macro Injection**: macro-inject and macro-splice
- **Opaque Versions**: ODIG, OINJECT, OSPLICE for controlled expansion
- **Reader Syntax**: enable-quasiquote-2.0 for convenient ` , ,@ syntax

**Best For:** Metaprogramming, macro-writing macros, code generation.

**Note:** Destroys shared structure (uses copy-tree). For code, not data.

**ocicl recipes:** [quasiquote-2.0](https://github.com/ocicl/quasiquote-2.0/blob/master/README.org)

**ocicl registry names:** `quasiquote-2.0`

---


## quasiquote

**System Name:** `quasiquote-2.0`

**Purpose:** Writing macros that write macros. Effortless.

**Why Use It:**
- **Nested Quasiquoting**: Simplified syntax for macros generating macros
- **Version 2.0**: Enhanced quasiquote beyond standard CL
- **Macro Writers**: Tools specifically for metaprogramming
- **Reader Support**: Custom reader macros for enhanced syntax
- **Iterate Integration**: Works well with iterate
- **Educational**: Great for understanding advanced macro techniques
- **MIT License**: Permissive licensing

**Best For:** Advanced macro development, code generation, DSL implementation, or any metaprogramming that requires multiple levels of quasiquoting.

---


## hu.dwim.quasi-quote

**System Name:** `hu.dwim.quasi-quote`

**Purpose:** Quasi-quotation framework for Common Lisp.

**Upstream:** [Project source](https://github.com/hu-dwim/hu.dwim.quasi-quote)

**ocicl recipes:** [hu.dwim.quasi-quote](https://github.com/ocicl/hu.dwim.quasi-quote/blob/master/README.org)

**ocicl registry names:** `hu.dwim.quasi-quote`

---
