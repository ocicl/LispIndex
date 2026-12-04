# Parsing: Combinators

11 libraries

---

## cl-parser-combinators

**System Name:** `parser-combinators`

**Purpose:** Parser combinators implementation for Common Lisp.

**Why Use It:**
- **Combinator Style**: Compose parsers functionally
- **Parsec-inspired**: Similar to Haskell's Parsec
- **Lazy Evaluation**: Efficient parsing
- **Memoization**: Optional memoization for performance
- **Token Parsers**: Built-in token parsing utilities
- **BSD License**: Permissive licensing
- **Elegant**: Functional approach to parsing

**Best For:** Parsing with composable, reusable parser components.

**Note:** Functional alternative to traditional parser generators.

**ocicl recipes:** [cl-parser-combinators](https://github.com/ocicl/cl-parser-combinators/blob/master/README.org)

**Additional ASDF systems:** `parser-combinators-cl-ppcre`

**ocicl registry names:** `parser-combinators`, `parser-combinators-cl-ppcre`

---


## maxpc

**System Name:** `maxpc`

**Purpose:** Parser combinator library for writing parsers and lexers.

**Why Use It:**
- **Combinator Parsing**: Compose parsers from smaller parts
- **Pragmatic Design**: Simple and practical approach
- **Flexible Input**: Parse lists, vectors, or streams
- **Expressive**: Build complex parsers declaratively

**Best For:** Parser development, lexer creation, DSL implementation.

**Note:** GNU AGPL license.

**ocicl recipes:** [maxpc](https://github.com/ocicl/maxpc/blob/master/README.org)

**ocicl registry names:** `maxpc`

---


## mpc

**System Name:** `mpc`

**Purpose:** Monadic Parser Combinators library (deprecated, use MaxPC instead).

**Why Use It:**
- **Parser Combinators**: Build parsers by combining small parsers
- **Monadic Style**: Functional monadic approach to parsing
- **Multiple Inputs**: Parse arrays, streams, and lists
- **Error Handling**: Built-in error handling facilities
- **Predefined Parsers**: Toolbox of common parsers

**Best For:** Legacy code maintenance (use MaxPC for new projects).

**Note:** GNU Affero GPL. Deprecated in favor of MaxPC. Friendly fork of Drew Crampsie's Smug library.

**ocicl recipes:** [mpc](https://github.com/ocicl/mpc/blob/master/README.org)

**ocicl registry names:** `mpc`

---


## parsnip

**System Name:** `parsnip`

**Purpose:** Monadic parser combinator library.

**Upstream:** [Project source](https://git.sr.ht/~shunter/parsnip)

**ocicl recipes:** [parsnip](https://github.com/ocicl/parsnip/blob/master/README.org)

**Additional ASDF systems:** `parsnip`

**ocicl registry names:** `parsnip`

---


## parser-combinators

**System Name:** `parser-combinators`

**Purpose:** Parser combinator library for building composable parsers.

**Why Use It:**
- **Combinator Approach**: Compose small parsers into larger ones
- **Lazy Evaluation**: Efficient lazy stream processing
- **Memoization**: Optional memoization for performance
- **Context Management**: Track parsing state and backtracking
- **Token Parsers**: Pre-built parsers for common token types
- **Recursive Grammars**: Support for left-recursive and mutually recursive rules

**Best For:** Language implementation, protocol parsing, data format parsers, DSLs.

**Note:** BSD-style by Jakub Higersberger. Version 0. Depends on iterate, alexandria.

---


## proc-parse

**System Name:** `proc-parse`

**Purpose:** Procedural vector parser.

**Why Use It:**
- **Vector Parsing**: Efficient parsing of byte vectors
- **Procedural Style**: Imperative parsing approach for clarity
- **Fast**: Optimized for performance on vector data
- **Low-Level**: Direct control over parsing operations
- **Babel Integration**: Character encoding support
- **Zero-Copy**: Efficient parsing without unnecessary copying
- **BSD License**: 2-Clause BSD license

**Best For:** Network protocol parsers, binary file format readers, or any application requiring fast procedural parsing of byte vectors.

**ocicl recipes:** [proc-parse](https://github.com/ocicl/proc-parse/blob/master/README.org)

**ocicl registry names:** `proc-parse`

---


## parcom

**System Name:** `parcom`

**Purpose:** Simple parser combinators for Common Lisp.

**Upstream:** [Project source](https://github.com/fosskers/parcom)

**ocicl recipes:** [parcom](https://github.com/ocicl/parcom/blob/master/README.org)

**ocicl registry names:** `parcom`

---


## parse

**System Name:** `parse`

**Purpose:** Monadic parsing for Common Lisp.

**Upstream:** [Project source](https://github.com/massung/parse)

**ocicl recipes:** [parse](https://github.com/ocicl/parse/blob/master/README.org)

**ocicl registry names:** `parse`

---


## parseltongue

**System Name:** `parseltongue`

**Purpose:** A monadic parser combinator library for Common Lisp.

**Upstream:** [Project source](https://github.com/VincentToups/parseltongue)

**ocicl recipes:** [parseltongue](https://github.com/ocicl/parseltongue/blob/master/README.org)

**ocicl registry names:** `parseltongue`

---


## parsonic

**System Names:** `parsonic`, `parsonic.stream`

**Purpose:** A parser combinator framework for Common Lisp with an optimizing compiler that compiles parsers into efficient Lisp functions.

**Upstream:** [Project source](https://github.com/bohonghuang/parsonic)

**ocicl recipes:** [parsonic](https://github.com/ocicl/parsonic/blob/main/README.org)

**ocicl registry names:** `parsonic`, `parsonic.stream`

---


## smug

**System Name:** `smug`

**Purpose:** Super Monadic Über Go-into : parser combinators for Common Lisp.

**Upstream:** [Project source](https://github.com/drewc/smug)

**ocicl recipes:** [smug](https://github.com/ocicl/smug/blob/main/README.org)

**ocicl registry names:** `smug`

---
