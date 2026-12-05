# Parsing: Packrat

5 libraries

---

## esrap

**System Name:** `esrap`

**Purpose:** Packrat parser for Common Lisp with advanced features.

**Why Use It:**
- **Packrat Parsing**: PEG (Parsing Expression Grammar) parser
- **Dynamic Redefinition**: Redefine nonterminals at runtime
- **Inline Grammars**: Define grammars inline
- **Left Recursion**: Supports left-recursive grammars
- **Semantic Predicates**: Rich predicate support
- **Introspection**: Describe grammars, tracing, breakpoints
- **Functions as Terminals**: Use arbitrary functions as terminals
- **Error Reports**: Accurate, customizable parse errors

**Best For:** Writing parsers using PEG grammars with advanced features.

**Note:** CL parser library.

**ocicl recipes:** [esrap](https://github.com/ocicl/esrap/blob/master/README.org)

**ocicl registry names:** `esrap`

---


## esrap-liquid

**System Name:** `esrap-liquid`

**Purpose:** Packrat parser generator with full Common Lisp in rules.

**Why Use It:**
- **Full Common Lisp**: Use full CL when defining parsing rules
- **Fast Compilation**: No codewalker, faster rule compilation
- **Strings and Streams**: Operates on both strings and streams
- **Packrat**: Linear-time parsing with backtracking
- **ESRAP Fork**: Fork of ESRAP with different design

**Best For:** PEG parsing when you need full CL expressiveness in rules.

**Note:** Different from esrap: more flexible but less rigid syntax.

**ocicl recipes:** [esrap-liquid](https://github.com/ocicl/esrap-liquid/blob/master/README.org)

**ocicl registry names:** `esrap-liquid`

---


## esrap-peg

**System Name:** `esrap-peg`

**Purpose:** Generate ESRAP rules from PEG grammars.

**Why Use It:**
- **PEG to ESRAP**: Convert PEG grammars to ESRAP rules
- **Stable**: Stable enough that differences from the Monotone repository are minimal
- **Grammar Conversion**: Write in PEG syntax, use with ESRAP

**Best For:** Using PEG syntax to generate ESRAP parser rules.

**Note:** Monotone repository mirror.

**ocicl recipes:** [esrap-peg](https://github.com/ocicl/esrap-peg/blob/master/README.org)

**ocicl registry names:** `esrap-peg`

---


## parseq

**System Name:** `parseq`

**Purpose:** Parsing of sequences such as strings and lists using parsing expression grammars.

**Why Use It:**
- **Sequence Parsing**: Parses strings, vectors such as binary data, and lists, including nested structures like trees
- **PEG Based**: Uses parsing expression grammars with useful extensions, defined through a simple interface similar to Esrap
- **Packrat Option**: Packrat parsing can be enabled for individual PEG rules
- **Context-Aware Rules**: Rules can be parameterised, share data, and transform the parse tree

**Best For:** Best for parsing text, binary vectors or nested list structures with PEG grammars.

**Note:** Still under development; some features are not implemented and the interface may change.

**Upstream:** [Project source](https://github.com/mrossini-ethz/parseq)

**ocicl recipes:** [parseq](https://github.com/ocicl/parseq/blob/master/README.org)

**Additional ASDF systems:** `parseq`

**ocicl registry names:** `parseq`

---


## cl-squirrel

**System Name:** `cl-squirrel`

**Purpose:** A packrat parser with left recursion, bounded error recovery, and customizable syntax trees.

**Why Use It:**
- **Left Recursion**: Handles direct and indirect left recursion
- **Error Recovery**: Two-phase parsing with bounded error recovery
- **PEG Grammars**: Parses Parsing Expression Grammars with memoization
- **Custom Trees**: Build abstract or concrete syntax trees with factory functions

**Best For:** Parsing PEG-style grammars that need left recursion and error recovery.

**Note:** Transpiled from the Python Squirrel Parser under supervision of OpenCode.

**Upstream:** [Project source](https://github.com/amb007/cl-squirrel)

**ocicl recipes:** [cl-squirrel](https://github.com/ocicl/cl-squirrel/blob/main/README.org)

**ocicl registry names:** `cl-squirrel`

---
