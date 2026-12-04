# Text: Regex

11 libraries

---

## cl-ppcre

**System Name:** `cl-ppcre`

**Purpose:** Portable Perl-compatible regular expressions.

**Why Use It:**
- **Perl Compatibility**: Compatible with Perl regex syntax
- **Fast**: High-performance regex implementation
- **Portable**: Works across all ANSI Common Lisp implementations
- **Thread-Safe**: Safe for concurrent use
- **S-expression Syntax**: Can use S-expressions for regex patterns
- **BSD License**: Permissive licensing
- **Widely Used**: One of the most common CL libraries

**Best For:** Any application needing regular expressions - this is the standard CL regex library.

**ocicl recipes:** [cl-ppcre](https://github.com/ocicl/cl-ppcre/blob/main/README.org)

**Additional ASDF systems:** `cl-ppcre-unicode`

**ocicl registry names:** `cl-ppcre`, `cl-ppcre-unicode`

---


## one-more-re-nightmare

**System Name:** `one-more-re-nightmare`

**Purpose:** Fast regular expression engine using derivatives and DFA compilation.

**Why Use It:**
- **Compiled RE**: Compiles to native machine code
- **O(n) Runtime**: Deterministic finite automaton
- **AVX2 SIMD**: Vectorized scanning on SBCL 2.1.10+
- **POSIX Semantics**: Implements POSIX regex matching
- **Specialized Code**: Per array type for inline optimization
- **all-string-matches**: Find all matches efficiently

**Best For:** Performance-critical regex, repeated matching, compiled patterns.

**Note:** Faster than CL-PPCRE for repeated matches. Longer compile time.

**ocicl recipes:** [one-more-re-nightmare](https://github.com/ocicl/one-more-re-nightmare/blob/master/README.org)

**ocicl registry names:** `one-more-re-nightmare`

---


## cl-irregsexp

**System Name:** `cl-irregsexp`

**Purpose:** Powerful text matching DSL alternative to regular expressions.

**Why Use It:**
- **No Regular Expressions**: More readable and powerful than regex patterns
- **Pattern Composition**: Build complex patterns from simple components
- **Type-Specialized**: Optimized for different string types
- **Bind and Replace**: Extract and substitute matched patterns

**Best For:** Text parsing, pattern matching, string manipulation without regex complexity.

**Note:** Designed as a more maintainable alternative to traditional regular expressions.

**ocicl recipes:** [cl-irregsexp](https://github.com/ocicl/cl-irregsexp/blob/master/README.org)

**ocicl registry names:** `cl-irregsexp`

---


## clj-re

**System Name:** `clj-re`

**Purpose:** Clojure-style regular expression functions wrapping cl-ppcre.

**Why Use It:**
- **Clojure Compatibility**: re-find, re-matches, re-seq, re-groups functions
- **Pattern Literals**: Optional #"pattern" syntax via named-readtables
- **String Support**: Accept strings as patterns for convenience
- **Tested**: Works on SBCL and CLISP

**Best For:** Regex operations for Clojure developers, pattern matching.

**Note:** Wraps cl-ppcre with Clojure-compatible API.

**ocicl recipes:** [clj-re](https://github.com/ocicl/clj-re/blob/master/README.org)

**ocicl registry names:** `clj-re`

---


## perlre

**System Name:** `perlre`

**Purpose:** Perl-like regular expression API (s///, m//, etc.) for CL-PPCRE and CL-INTERPOL.

**Why Use It:**
- **Perl Syntax**: Perl-like regex syntax in Lisp
- **CL-PPCRE**: Built on CL-PPCRE regex engine
- **CL-INTERPOL**: String interpolation support
- **s/// m/// d///**: Familiar Perl regex operators
- **Let Over Lambda**: Uses LOL idioms
- **Trivia**: Pattern matching integration
- **BSD License**: Simplified BSD

**Best For:** Lispers familiar with Perl regex syntax or porting Perl code that uses regular expressions.

**ocicl recipes:** [perlre](https://github.com/ocicl/perlre/blob/master/README.org)

**ocicl registry names:** `perlre`

---


## regex

**System Name:** `regex`

**Purpose:** A Regular Expression Engine.

**Why Use It:**
- **Pure Lisp**: Native Common Lisp regex implementation
- **No Dependencies**: Zero external dependencies
- **Closure Generation**: Compiles regexes to efficient closures
- **Optimization**: Built-in regex optimization
- **Parser**: Complete regex parser
- **Test Suite**: Includes comprehensive test suite
- **BSD License**: BSD-style licensing

**Best For:** Projects wanting a pure-Lisp regex engine, educational purposes, or environments where CFFI-based regex libraries are unavailable.

**ocicl recipes:** [regex](https://github.com/ocicl/regex/blob/master/README.org)

**ocicl registry names:** `regex`

---


## cl-re2

**System Name:** `cl-re2`

**Purpose:** A linear-time regular expression engine compatible with RE2 syntax.

**Upstream:** [Project source](https://github.com/atgreen/cl-re2)

**ocicl recipes:** [cl-re2](https://github.com/ocicl/cl-re2/blob/main/README.org)

**ocicl registry names:** `cl-re2`

---


## pregexp

**System Name:** `pregexp`

**Purpose:** A portable regular-expression implementation for Scheme and Common Lisp.

**Upstream:** [Project source](https://github.com/uternet/pregexp)

**ocicl recipes:** [pregexp](https://github.com/ocicl/pregexp/blob/master/README.org)

**ocicl registry names:** `pregexp`

---


## re

**System Name:** `re`

**Purpose:** Lua-style Pattern Matching for Common Lisp.

**Upstream:** [Project source](https://github.com/massung/re)

**ocicl recipes:** [re](https://github.com/ocicl/re/blob/master/README.org)

**ocicl registry names:** `re`

---


## recursive-regex

**System Name:** `recursive-regex`

**Purpose:** A Common Lisp library that allows CL-PPCRE regexes to call each other recursively and return a parse tree of matching groups.

**Upstream:** [Project source](https://github.com/AccelerationNet/recursive-regex)

**ocicl recipes:** [recursive-regex](https://github.com/ocicl/recursive-regex/blob/master/README.org)

**ocicl registry names:** `recursive-regex`

---


## trivial-renamer

**System Name:** `trivial-renamer`

**Purpose:** A library for managing and renaming named objects using rules and regex.

**Upstream:** [Project source](https://github.com/stacksmith/trivial-renamer)

**ocicl recipes:** [trivial-renamer](https://github.com/ocicl/trivial-renamer/blob/master/README.org)

**ocicl registry names:** `trivial-renamer`

---
