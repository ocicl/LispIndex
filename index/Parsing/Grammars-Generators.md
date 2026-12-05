# Parsing: Grammars-Generators

15 libraries

---

## cl-yacc

**System Name:** `yacc`

**Purpose:** LALR(1) parser generator for Common Lisp.

**Why Use It:**
- **Yacc-like**: Similar to traditional Unix yacc
- **LALR(1)**: Efficient parser generation
- **Pure Lisp**: No external dependencies
- **MIT License**: Permissive licensing
- **Simple**: Straightforward API
- **Lightweight**: Single file implementation

**Best For:** Generating parsers for context-free grammars.

**Note:** Lisp equivalent of yacc/bison for parser generation.

**ocicl recipes:** [cl-yacc](https://github.com/ocicl/cl-yacc/blob/master/README.org)

**ocicl registry names:** `yacc`

---


## cl-abnf

**System Name:** `abnf`

**Purpose:** ABNF parser generator (RFC2234) using cl-ppcre.

**Why Use It:**
- **RFC2234 Compliant**: Implements ABNF grammar format standard
- **cl-ppcre Backend**: Uses regex scanner for parsing
- **Parser Generator**: Generates parsers from ABNF grammars
- **Selective Capture**: Choose which rules to capture
- **Used in pgloader**: Battle-tested in production
- **Simple API**: `parse-abnf-grammar` function

**Best For:** Parsing ABNF grammars, protocol parsers, syslog parsing.

**Note:** Non-recursive grammars only (cl-ppcre limitation).

**ocicl recipes:** [cl-abnf](https://github.com/ocicl/cl-abnf/blob/master/README.org)

**ocicl registry names:** `abnf`

---


## abnf

**System Name:** `abnf`

**Purpose:** Parser generator for ABNF (Augmented Backus-Naur Form) grammars.

**Why Use It:**
- **RFC Compliance**: Implements ABNF grammar parsing according to RFC 5234 and RFC 7405
- **Parser Generation**: Automatically generates parsers from ABNF grammar definitions
- **Protocol Implementation**: Essential for implementing network protocols and data formats that use ABNF specifications
- **RFC-Based Parsing**: Parse formats like HTTP, SIP, email headers that are defined using ABNF

**Best For:** Network protocol implementation, parsing RFC-specified formats, grammar-based parsing.

**Note:** MIT License. Useful for implementing standards-compliant parsers.

---


## cl-bnf

**System Name:** `cl-bnf`

**Purpose:** Simple BNF (Backus-Naur Form) parser for defining grammars and parsing text.

**Why Use It:**
- **Simple Grammar Syntax**: Clean DSL for defining parsing rules with char, string, and, or, *, ? operators
- **Function Integration**: Execute arbitrary Lisp functions as parsing predicates
- **Multiple Rule Forms**: Support both explicit (:and/:or) and implicit (sequence/alternation) syntax
- **Transformations**: Apply functions to parsing results via :call, :apply, or :tag directives
- **Grammar Macros**: define-grammar macro for clean, declarative parser definitions

**Best For:** Simple text parsing, DSL implementation, configuration file parsing, lightweight alternative to full parser generators, and quick grammar prototyping.

**Note:** MIT licensed. Tested with CI. Alternative compact syntax available (sequence for :and, :/ for :or). Supports string/char matching and functional predicates.

**ocicl recipes:** [cl-bnf](https://github.com/ocicl/cl-bnf/blob/master/README.org)

**ocicl registry names:** `cl-bnf`

---


## cl-earley-parser

**System Name:** `cl-earley-parser`

**Purpose:** Natural language parser implementing Jay Earley's parsing algorithm.

**Why Use It:**
- **Proven Algorithm**: Well-known efficient parsing technique for context-free grammars
- **BNF Support**: Load grammar from BNF files with lexicon support
- **Tree Generation**: Convert chart listings to parse trees for analysis

**Best For:** Natural language processing, grammar parsing, linguistics applications.

**Note:** No explicit license mentioned in documentation.

**ocicl recipes:** [cl-earley-parser](https://github.com/ocicl/cl-earley-parser/blob/master/README.org)

**ocicl registry names:** `cl-earley-parser`

---


## earley-parser

**System Name:** `cl-earley-parser`

**Purpose:** Natural language parser using Jay Earley's well-known algorithm.

**Why Use It:**
- **Earley Algorithm**: Classic parsing algorithm for context-free grammars
- **Natural Language**: Designed specifically for natural language processing
- **BNF Grammar**: Load grammar rules from BNF format files
- **Lexicon Support**: Separate lexicon files for vocabulary
- **Parse Trees**: Generate parse trees from successful parses
- **Chart Parsing**: Full chart-based parsing with state tracking

**Best For:** Natural language processing, computational linguistics, grammar parsing, language tools.

**Note:** MIT license. By Oyvin Halfdan Thuv. Implements classic Earley parsing algorithm for NLP tasks.

---


## meta-sexp

**System Name:** `meta-sexp`

**Purpose:** META parser generator using LL(1) grammars with s-expressions.

**Why Use It:**
- **Lisp-Native Parsing**: Define grammars using s-expressions
- **Efficient**: Uses in-memory string vectors for fast forward/backward navigation
- **Extensible**: Add custom transformation methods
- **Built-in Transformations**: Regex-like operators (*, +, ?), type checking, rendering
- **Attachment Support**: Thread-safe state management between parser passes
- **Based on META**: Implements ideas from Henry G. Baker's Pragmatic Parsing paper

**Best For:** Custom parsers, DSL implementation, text processing, markup languages.

**ocicl recipes:** [meta-sexp](https://github.com/ocicl/meta-sexp/blob/master/README.org)

**ocicl registry names:** `meta-sexp`

---


## monkeylib-parser

**System Name:** `com.gigamonkeys.parser`

**Purpose:** Parser generator loosely based on Henry Baker's META paper.

**Why Use It:**
- **Parser Generation**: Create parsers from declarative specifications
- **META-based**: Inspired by Henry Baker's META parsing technique
- **Macro Support**: Uses macro utilities for parser construction

**Best For:** Language parsing, DSL implementation, text processing.

**Note:** Peter Seibel's parser generator. Part of monkeylib collection.

**ocicl recipes:** [monkeylib-parser](https://github.com/ocicl/monkeylib-parser/blob/master/README.org)

**ocicl registry names:** `com.gigamonkeys.parser`

---


## parser.common-rules

**System Name:** `parser.common-rules`

**Purpose:** Common parsing rules for Esrap-based grammars.

**Why Use It:**
- **Reusable Rules**: Whitespace, comments, anchors, literals for any grammar
- **Esrap Integration**: Works with Esrap parser combinator library
- **Tokenization Macros**: Helper macros for building tokenizers
- **Anchors**: Start/end of line, word boundaries
- **Comment Parsing**: C-style, shell-style, and custom comment rules

**Best For:** Building parsers, DSL implementation, configuration file parsers, language tooling.

**Note:** MIT by Jan Moringen. Depends on alexandria, split-sequence, let-plus, esrap 0.16+.

**ocicl recipes:** [parser.common-rules](https://github.com/ocicl/parser.common-rules/blob/master/README.org)

**Additional ASDF systems:** `parser.common-rules.operators`

**ocicl registry names:** `parser.common-rules`, `parser.common-rules.operators`

---


## meta

**System Name:** `meta`

**Purpose:** META syntax to easily write parsers.

**Why Use It:**
- **Parser Generation**: DSL for writing parsers
- **Baker's META**: Based on Henry Baker's Prag-Parse article
- **Readtable**: Custom readtable for META syntax
- **Pattern Matching**: Pattern-based parsing
- **Recursive Descent**: Recursive descent parser generator
- **DSL**: Domain-specific language for parsing

**Best For:** Writing parsers, DSL implementation, text processing, or projects requiring custom language parsing.

**ocicl recipes:** [meta](https://github.com/ocicl/meta/blob/master/README.org)

**ocicl registry names:** `meta`

---


## cl-iparse

**System Name:** `iparse`

**Purpose:** GLL (Generalized LL) parser library — a Common Lisp port of Clojure's instaparse.

**Why Use It:**
- **Any Context-Free Grammar**: Handles left-recursive and ambiguous grammars
- **EBNF, ABNF, and S-Expression DSL**: Three ways to define grammars
- **PEG Extensions**: Lookahead (`&`) and negative lookahead (`!`)
- **Idiomatic CL**: Conditions, restarts, streams, generic functions
- **Tree Transformation**: Transform parse trees via hash-table functions or generic functions
- **Parse from Streams**: Parse strings, streams, or files

**Best For:** Language tools, DSL implementation, protocol parsing, any grammar-based parsing task.

**Note:** EPL 1.0 license. Port of instaparse by Mark Engelberg. Dependencies: cl-ppcre, alexandria, fset, closer-mop.

**ocicl recipes:** [cl-iparse](https://github.com/ocicl/cl-iparse/blob/master/README.org)

**ocicl registry names:** `iparse`

---


## cl-treesitter

**System Name:** `cl-treesitter`

**Purpose:** Libtree-sitter bindings for Common Lisp.

**Why Use It:**
- **High-Level API**: `treesitter` package (nickname `ts`) is garbage collected with finalizers and aims to be lispier
- **Low-Level Bindings**: `treesitter/bindings` is a thin wrapper prefixed with `ts-*`
- **Parsing and Queries**: Load a grammar, parse strings and run queries for matching nodes

**Best For:** Parsing source code with tree-sitter grammars from Lisp.

**Upstream:** [Project source](https://github.com/garlic0x1/cl-treesitter)

**ocicl recipes:** [cl-treesitter](https://github.com/ocicl/cl-treesitter/blob/master/README.org)

**ocicl registry names:** `cl-treesitter`

---


## fucc

**System Name:** `fucc`

**Purpose:** FU Compiler-Compiler - Parser generator for Common Lisp.

**Why Use It:**
- **Grammar Compiler**: Converts LALR(1) or LR(1) context-free grammars into Common Lisp parsers with actions
- **Generator And Parser**: The generator produces parsing tables and the parser uses them
- **Generator Optional**: If the grammar is fixed, the generator is needed only for compilation and need not be distributed

**Best For:** Building LALR(1) or LR(1) parsers in Common Lisp from a grammar.

**Upstream:** [Project source](https://github.com/monoid/fucc)

**ocicl recipes:** [fucc](https://github.com/ocicl/fucc/blob/master/README.org)

---


## tree-sitter-cl

**System Name:** `tree-sitter-cl`

**Purpose:** Common Lisp bindings for tree-sitter.

**Why Use It:**
- **tree-sitter Bindings**: Common Lisp bindings for the tree-sitter incremental parsing library
- **Full FFI**: Full FFI bindings to the tree-sitter C API
- **CLOS Wrappers**: Wrapper classes with automatic memory management
- **Queries**: Query support with capture extraction
- **Dynamic Grammars**: Loads grammars from shared libraries, including Nix-style paths

**Best For:** Parsing source code with tree-sitter grammars from Common Lisp.

**Note:** Requires SBCL (others untested) and the native libtree-sitter library.

**Upstream:** [Project source](https://github.com/lem-project/tree-sitter-cl)

**ocicl recipes:** [tree-sitter-cl](https://github.com/ocicl/tree-sitter-cl/blob/main/README.org)

---


## uclp

**System Name:** `uclp`

**Purpose:** UCLP is an implementation of Parsing Expression Grammars in Lisp.

**Why Use It:**
- **PEG Parsing**: Experimental implementation of parsing expression grammars
- **Native Patterns**: Patterns are plain Lisp data structures, easy to compose in code
- **Readable Grammars**: Grammars use named rules with `choice`, `sequence` and `range`

**Best For:** Best for recognizing and transforming text with composable PEG patterns instead of regular expressions.

**Note:** Not a packrat parser, so linear time is not guaranteed.

**Upstream:** [Project source](https://github.com/ravi-delia/uclp)

**ocicl recipes:** [uclp](https://github.com/ocicl/uclp/blob/main/README.org)

**ocicl registry names:** `uclp`

---
