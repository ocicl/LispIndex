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

**Why Use It:**
- **Monadic Combinators**: Monadic parser combinator library where small parsers compose together
- **Simple Interface**: Designed as a simple interface for public consumption, avoiding heavy macro use
- **Error Recovery**: Targets user-facing compilers and interpreters that recover from or give insight about parser errors
- **Single Dependency**: Depends only on Alexandria

**Best For:** Best for parsing character-based languages in compilers or interpreters where good parser errors matter.

**Note:** Does not target performance-intensive or byte-based decoders.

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

**Why Use It:**
- **Parser Combinators**: Concise parser combinator library in the style of Haskell's `parsec` and Rust's `nom`
- **Format Subsystems**: Includes independent subsystems `parcom/json`, `parcom/toml`, `parcom/xml`, `parcom/datetime` and `parcom/email`
- **No Dependencies**: `parcom` and its child systems have no dependencies
- **Zero Copy**: Extracted substrings of the original input are not reallocated

**Best For:** Best for writing string parsers in Common Lisp or reading JSON, TOML, XML, datetime and email formats.

**Note:** Operates strictly on strings, not streamed byte data.

**Upstream:** [Project source](https://github.com/fosskers/parcom)

**ocicl recipes:** [parcom](https://github.com/ocicl/parcom/blob/master/README.org)

**ocicl registry names:** `parcom`

---


## parse

**System Name:** `parse`

**Purpose:** Monadic parsing for Common Lisp.

**Why Use It:**
- **Parsec-Inspired**: Token parsing library based on Haskell's Parsec, using macros to be more accessible to Lisp
- **Parsing Style**: Top-down, recursive-descent, backtracking LL(k), combinatory and monadic
- **Token Function Input**: `parse` takes a zero-arity next-token function returning a token class and optional value

**Best For:** Best for building parsers over a stream of tokens with Parsec-style combinators.

**Upstream:** [Project source](https://github.com/massung/parse)

**ocicl recipes:** [parse](https://github.com/ocicl/parse/blob/master/README.org)

**ocicl registry names:** `parse`

---


## parseltongue

**System Name:** `parseltongue`

**Purpose:** A monadic parser combinator library for Common Lisp.

**Why Use It:**
- **Parser Combinators**: Parser combinator library for Common Lisp inspired by SMUG
- **Do-Style Syntax**: `parser` and `defparser` forms give syntax familiar to users of Haskell's do notation
- **Extensible Input**: `next` is defined for lists and strings by default and can be extended to other inputs
- **No Monad Knowledge Needed**: You only need to know what parsers are, how to combine them, and the `parser` syntax

**Best For:** Best for writing monadic-style parsers in Common Lisp.

**Note:** Parsers return a list of `parser-pair` structs, each pairing a parse with the remaining input.

**Upstream:** [Project source](https://github.com/VincentToups/parseltongue)

**ocicl recipes:** [parseltongue](https://github.com/ocicl/parseltongue/blob/master/README.org)

**ocicl registry names:** `parseltongue`

---


## parsonic

**System Names:** `parsonic`, `parsonic.stream`

**Purpose:** A parser combinator framework for Common Lisp with an optimizing compiler that compiles parsers into efficient Lisp functions.

**Why Use It:**
- **Optimizing Compiler**: Parser combinator framework that compiles parser definitions to Lisp code specialized for the input type
- **Compile-Time Analysis**: Automatic inlining, CSE optimization and Trie jump table generation
- **Flexible Rules**: Supports context-sensitive rules, right-recursion, higher-order parsers and runtime parser selection
- **Worked Examples**: Example parsers include a JSON parser in roughly 100 lines and a YAML 1.2 parser

**Best For:** Best for building efficient parsers in Common Lisp using combinators.

**Note:** Developed mainly for the author's own projects, with no guarantee of API or implementation stability.

**Upstream:** [Project source](https://github.com/bohonghuang/parsonic)

**ocicl recipes:** [parsonic](https://github.com/ocicl/parsonic/blob/main/README.org)

**ocicl registry names:** `parsonic`, `parsonic.stream`

---


## smug

**System Name:** `smug`

**Purpose:** Super Monadic Über Go-into : parser combinators for Common Lisp.

**Why Use It:**
- **Monadic Parsers**: Parses text using monadic parser combinators
- **First-Class Parsers**: Parsers are first class values written in basic Lisp
- **Infinite Look-Ahead**: Supports non-deterministic infinite look-ahead
- **Extensible Input**: Input protocol is extensible to strings, streams, lists and more
- **Tutorial**: Comes with an in-depth tutorial requiring no previous experience

**Best For:** Building quick, extensible recursive descent parsers without special syntax or heavy macros.

**Upstream:** [Project source](https://github.com/drewc/smug)

**ocicl recipes:** [smug](https://github.com/ocicl/smug/blob/main/README.org)

**ocicl registry names:** `smug`

---
