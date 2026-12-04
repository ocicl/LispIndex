# Languages: Experimental

5 libraries

---

## cl21

**System Name:** `cl21`

**Purpose:** Experimental redesign of Common Lisp for the 21st century with modern conveniences.

**Why Use It:**
- **Hash Table Literals**: `#H()` syntax and simplified getf/setf interface for hash tables
- **Better Iteration**: `doeach` macro works with all sequences, not just lists
- **Regular Expression Literals**: `#/regex/` syntax with cl-ppcre integration, regexes callable as functions
- **Functional Utilities**: compose, conjoin, disjoin, keep-if for functional programming
- **Process Execution**: Built-in subprocess management with `run-process` and backtick syntax
- **Lazy Sequences**: Full lazy evaluation support with lazy-sequence, take, and drop-while

**Best For:** Experimental projects, developers wanting more modern Lisp syntax, and applications benefiting from lazy evaluation or simpler hash table syntax.

**Note:** Public Domain license. Highly experimental - API will change. Requires special ASDF configuration. Maintains backwards compatibility with standard CL. Works on SBCL, CCL, CLISP, and Allegro CL.

**ocicl recipes:** [cl21](https://github.com/ocicl/cl21/blob/master/README.org)

**ocicl registry names:** `cl21`

---


## lila-20240503-39c14d0

**System Name:** `lila`

**Purpose:** A cleaner language based on Common Lisp.

**Why Use It:**
- **Language Extension**: Alternative syntax/semantics
- **Cleaner Syntax**: Simplified Common Lisp
- **Compiler**: Compiles to Common Lisp
- **REPL**: Interactive development environment

**Best For:** Language experimentation, alternative syntax, educational purposes.

**Note:** Licensed under MIT. Author: codr7. Version 28.

**ocicl recipes:** [lila](https://github.com/ocicl/lila/blob/master/README.org)

**ocicl registry names:** `lila`

---


## Caramel

**System Name:** `caramel`

**Purpose:** An experimental lisp-syntax-like programming language compiler.

**Upstream:** [Project source](https://github.com/pocket7878/Caramel)

**ocicl recipes:** [Caramel](https://github.com/ocicl/Caramel/blob/main/README.org)

---


## cl-cel

**System Name:** `cl-cel`

**Purpose:** A cost-bounded Common Expression Language (CEL) compiler and evaluator for Common Lisp.

**Upstream:** [Project source](https://github.com/atgreen/cl-cel)

**ocicl recipes:** [cl-cel](https://github.com/ocicl/cl-cel/blob/main/README.org)

**ocicl registry names:** `cl-cel`

---


## speechless

**System Name:** `speechless`

**Purpose:** A dialogue system language implementation.

**Upstream:** [Project source](https://codeberg.org/shirakumo/speechless)

**ocicl recipes:** [speechless](https://github.com/ocicl/speechless/blob/master/README.org)

**ocicl registry names:** `speechless`

---
