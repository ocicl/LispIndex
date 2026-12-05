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

**Why Use It:**
- **Linear-Time Matching**: Compiles patterns to a Pike VM program and matches in time linear in the input
- **Untrusted Patterns**: README says it is safe for patterns and text from untrusted users
- **Native Closures**: Small programs are transpiled to a native closure
- **Search API**: `re2-search` returns match offsets and `re2-match-p` returns a boolean

**Best For:** Matching regular expressions where the pattern may come from an attacker.

**Note:** Backreferences and lookaround are unsupported and signal `re2-syntax-error`.

**Upstream:** [Project source](https://github.com/atgreen/cl-re2)

**ocicl recipes:** [cl-re2](https://github.com/ocicl/cl-re2/blob/main/README.org)

**ocicl registry names:** `cl-re2`

---


## pregexp

**System Name:** `pregexp`

**Purpose:** A portable regular-expression implementation for Scheme and Common Lisp.

**Why Use It:**
- **Perl-Compatible Notation**: Regular expression notation compatible with Perl's
- **Rich Directives**: Supports numeric and non-greedy quantifiers, POSIX classes, backreferences, lookahead and lookbehind, and more
- **Shared Scheme API**: `pregexp.lisp` implements the same routines as `pregexp.scm`, such as `pregexp-match` and `pregexp-replace`

**Best For:** Best for code shared between Scheme and Common Lisp that needs Perl-style regular expressions.

**Upstream:** [Project source](https://github.com/uternet/pregexp)

**ocicl recipes:** [pregexp](https://github.com/ocicl/pregexp/blob/master/README.org)

**ocicl registry names:** `pregexp`

---


## re

**System Name:** `re`

**Purpose:** Lua-style Pattern Matching for Common Lisp.

**Why Use It:**
- **Regex Library**: Small, portable, lightweight regular expression library, implemented as a non-recursive backtracking VM
- **Lua-Style Syntax**: Pattern syntax is similar to Lua-style patterns, such as `%d+`
- **Read-Time Compilation**: Use `compile-re` or the `#r` dispatch macro, which compiles the pattern at read time

**Best For:** Programs wanting a compact regular expression engine with Lua-like patterns.

**Upstream:** [Project source](https://github.com/massung/re)

**ocicl recipes:** [re](https://github.com/ocicl/re/blob/master/README.org)

**ocicl registry names:** `re`

---


## recursive-regex

**System Name:** `recursive-regex`

**Purpose:** A Common Lisp library that allows CL-PPCRE regexes to call each other recursively and return a parse tree of matching groups.

**Why Use It:**
- **CL-PPCRE Integration**: Makes named regex groups dispatch to custom matcher functions
- **Recursive Matching**: Custom matchers can recursively call another regex in the context of the original
- **Parse Trees**: Returns a tree of results, with named groups in `*` expressions returning all their matches
- **Non-Regular Matches**: Deferring to custom match functions allows matches beyond regular expressions

**Best For:** Extending existing CL-PPCRE patterns to return structured parse results.

**Note:** No streaming interface, and the README says it is not as theoretically founded as other parser kits.

**Upstream:** [Project source](https://github.com/AccelerationNet/recursive-regex)

**ocicl recipes:** [recursive-regex](https://github.com/ocicl/recursive-regex/blob/master/README.org)

**ocicl registry names:** `recursive-regex`

---


## trivial-renamer

**System Name:** `trivial-renamer`

**Purpose:** A library for managing and renaming named objects using rules and regex.

**Why Use It:**
- **Regex Renaming**: Renames objects using per-category rules of regex and substitution string
- **Mapping Tables**: Keeps hashtables mapping old names to new ones and exposes them to your application
- **One-to-One Check**: Results are checked for one-to-one correspondence between old and new names
- **Configurable**: Rule format and transformation function can both be replaced
- **Multiple Renamers**: Any number of renamers can be active at once

**Best For:** Best for building file managers, MP3 renamers or FFI generators that need rule-driven renaming with name mappings.

**Upstream:** [Project source](https://github.com/stacksmith/trivial-renamer)

**ocicl recipes:** [trivial-renamer](https://github.com/ocicl/trivial-renamer/blob/master/README.org)

**ocicl registry names:** `trivial-renamer`

---
