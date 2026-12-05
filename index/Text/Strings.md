# Text: Strings

15 libraries

---

## cl-interpol

**System Name:** `cl-interpol`

**Purpose:** String interpolation for Common Lisp (like Perl/shell scripts).

**Why Use It:**
- **String Interpolation**: Embed Lisp expressions in strings
- **Perl-like Syntax**: Familiar to Perl/shell script users
- **Special Characters**: Easy insertion of special Unicode characters
- **Named Readtable**: Uses named readtable `:interpol-syntax`
- **Variable Expansion**: Expand variables with `${var}` syntax

**Best For:** String processing and template generation with embedded expressions.

**ocicl recipes:** [cl-interpol](https://github.com/ocicl/cl-interpol/blob/master/README.org)

**ocicl registry names:** `cl-interpol`

---


## cl-str

**System Name:** `str`

**Purpose:** Modern and consistent string manipulation library.

**Why Use It:**
- **Modern API**: Clean, discoverable string functions
- **Consistent**: `s` always last argument for piping
- **Comprehensive**: trim, concat, join, split, case conversion, and more
- **Fixes Surprises**: `(str:downcase nil)` => `nil` (not `"nil"`)
- **One Dependency**: Only depends on cl-ppcre
- **Well Documented**: Extensive documentation and examples
- **Ultralisp**: Available on Ultralisp

**Best For:** Any project doing string manipulation - this is a modern, ergonomic alternative to built-in functions.

**Note:** Very popular library, highly recommended.

**ocicl recipes:** [cl-str](https://github.com/ocicl/cl-str/blob/main/README.org)

**ocicl registry names:** `str`

---


## cl-strings

**System Name:** `cl-strings`

**Purpose:** Small, portable, dependency-free set of string utilities.

**Why Use It:**
- **No Dependencies**: Completely standalone
- **100% Test Coverage**: Thoroughly tested
- **Portable**: Works on SBCL, ECL, CCL, ABCL, CLISP
- **Number Parsing**: Parse numbers from strings
- **Number Formatting**: Format numbers with precision and separators
- **Simple**: Focused utility set

**Best For:** Projects needing basic string utilities without dependencies.

**ocicl recipes:** [cl-strings](https://github.com/ocicl/cl-strings/blob/master/README.org)

**ocicl registry names:** `cl-strings`

---


## f-string

**System Name:** `com.dieggsy.f-string`

**Purpose:** Tiny string interpolation library for Common Lisp, inspired by Python's f-strings.

**Why Use It:**
- **Simple Syntax**: Python-style string interpolation with `{variable}` syntax
- **Format Support**: Inline format directives for formatted interpolation
- **Minimal**: Around 120 lines of code with no dependencies
- **Lightweight**: Focused solely on string interpolation

**Best For:** Projects needing simple string interpolation without the full feature set of cl-interpol.

**Note:** Licensed under MIT. Author: Diego A. Mundo.

**ocicl recipes:** [f-string](https://github.com/ocicl/f-string/blob/master/README.org)

**ocicl registry names:** `com.dieggsy.f-string`

---


## ascii-strings

**System Name:** `ascii-strings`

**Purpose:** Operations on ASCII-only strings with performance optimizations.

**Why Use It:**
- **Performance**: Optimized for ASCII-only string operations
- **Type Safety**: Ensures strings contain only ASCII characters
- **String Utilities**: Case conversion, trimming, searching optimized for ASCII
- **Low-Level Control**: Direct byte-level operations when working with ASCII

**Best For:** Protocol implementation, network programming, ASCII text processing, performance-critical code.

**Note:** Use when ASCII restriction allows for performance gains.

---


## big-string

**System Name:** `big-string`

**Purpose:** Efficient handling of large string concatenation and manipulation.

**Why Use It:**
- **Linear Time Operations**: Guarantees linear time complexity for string operations
- **Lazy Building**: Build strings lazily without repeated allocations
- **String-like Interface**: Supports operations like substring, length, and character access on the builder
- **Performance Optimized**: Can be faster than string streams with less memory usage
- **No Stream Overhead**: Direct manipulation without the overhead of output streams

**Best For:** Applications that concatenate many strings, building large strings incrementally, log aggregation, text processing.

**Note:** BSD 3-clause license. Inspired by Java's StringBuilder. Can be more efficient than WITH-OUTPUT-TO-STRING for large concatenations.

**ocicl recipes:** [big-string](https://github.com/ocicl/big-string/blob/master/README.org)

**ocicl registry names:** `big-string`

---


## clawk

**System Name:** `clawk`

**Purpose:** AWK implementation embedded into Common Lisp for text processing.

**Why Use It:**
- **AWK Syntax**: Familiar AWK-style pattern-action programming in Lisp
- **Embedded DSL**: Use AWK patterns within Common Lisp programs
- **Text Processing**: Line-oriented processing with field splitting

**Best For:** Text file processing, log analysis, data extraction from structured text, and porting AWK scripts to Common Lisp.

**Note:** BSD-style license. Originally by Michael Parker, updated by Michael Weber and Zach Beane. Depends on regex library. Includes test suite and example data.

**ocicl recipes:** [clawk](https://github.com/ocicl/clawk/blob/master/README.org)

**ocicl registry names:** `clawk`

---


## cl-ffc

**System Name:** `cl-ffc`

**Purpose:** File format conversion utilities for Common Lisp.

**Why Use It:**
- **UTF-8 Support**: Handle UTF-8 encoding with trivial-utf-8
- **Pattern Matching**: Uses cl-ppcre for text processing
- **File Operations**: Built on cl-fad for file system access

**Best For:** Text file conversion, encoding transformations, file processing pipelines.

**Note:** Version 0.1 by Nick Allen.

**ocicl recipes:** [cl-ffc](https://github.com/ocicl/cl-ffc/blob/master/README.org)

**ocicl registry names:** `cl-ffc`

---


## cl-string-complete

**System Name:** `cl-string-complete`

**Purpose:** Simple string completion in Common Lisp.

**Why Use It:**
- **Prefix Completion**: Find suffixes given a prefix
- **Auto-completion**: Implement command-line or text completion
- **Exact Matching**: Precise string completion algorithm
- **Lightweight**: Simple, focused functionality
- **No Dependencies**: Minimal footprint

**Best For:** REPL completions, command-line interfaces, text editors, auto-suggest features.

**Note:** By Robert Smith.

**ocicl recipes:** [cl-string-complete](https://github.com/ocicl/cl-string-complete/blob/master/README.org)

**ocicl registry names:** `cl-string-complete`

---


## mnas-string

**System Name:** `mnas-string`

**Purpose:** String manipulation utilities including parsing, splitting, transliteration, and formatting.

**Why Use It:**
- **String Parsing**: Parse floating-point numbers from strings
- **String Splitting**: Divide strings into substrings
- **Pattern Replacement**: Replace substrings and consolidate repeated patterns
- **SQL Support**: Prepare strings for SQL LIKE queries
- **Date/Time Formatting**: Output date and time representations
- **Transliteration**: Convert between character sets (e.g., Cyrillic to Latin)
- **Framing**: Add prefixes and postfixes to strings

**Best For:** Text processing, string manipulation, SQL query building, internationalization.

**Note:** GNU GPL v3. Multiple subsystems for core, parsing, database, printing, and transliteration features.

**ocicl recipes:** [mnas-string](https://github.com/ocicl/mnas-string/blob/master/README.org)

**ocicl registry names:** `mnas-string`

---


## cl-portmanteau

**System Name:** `portmanteau`

**Purpose:** Common Lisp portmanteau library.

**Why Use It:**
- **Word Blending**: `portmanteau:portmanteau` blends two words, such as "mock" and "documentary" into "mocumentary"
- **CLI Mode**: Run from the command line via Roswell
- **Test Suite**: Includes `portmanteau-tests`

**Best For:** Generating portmanteau words from two inputs.

**Upstream:** [Project source](https://github.com/traut/cl-portmanteau)

**ocicl recipes:** [cl-portmanteau](https://github.com/ocicl/cl-portmanteau/blob/master/README.org)

**ocicl registry names:** `portmanteau`

---


## cl-text-splitter

**System Name:** `text-splitter`

**Purpose:** A Common Lisp text splitting library.

**Why Use It:**
- **Document Splitting**: `split` breaks a document into a list of strings
- **Structure Aware**: Uses document structure, such as `html-document`, when computing splits
- **Size and Overlap**: Defaults to 5000 and 200 characters, adjustable with `:size` and `:overlap`
- **File Loading**: `make-document-from-file` creates a document, for example from a PDF

**Best For:** Chunking documents for LLM or embedding workflows.

**Note:** Returns `nil` for unrecognized document types.

**Upstream:** [Project source](https://github.com/atgreen/cl-text-splitter)

**ocicl recipes:** [cl-text-splitter](https://github.com/ocicl/cl-text-splitter/blob/master/README.org)

**ocicl registry names:** `text-splitter`

---


## petit.string-utils

**System Name:** `petit.string-utils`

**Purpose:** A toolbox Common Lisp about string modification.

**Why Use It:**
- **Coercion**: Generic function `coerce-string` converts strings, characters, symbols and numbers to strings, extensible for your own types
- **Concatenation**: `string-++` concatenates objects, recursing into lists and vectors
- **Prefix Matching**: `head-match-p` tests whether an item matches the head of a string and returns its length
- **Short Nicknames**: Package nicknames are `PSU` and `PETIT.SU`

**Best For:** Best for small string conversion and concatenation helpers.

**Upstream:** [Project source](https://github.com/ichimal/petit.string-utils)

**ocicl recipes:** [petit.string-utils](https://github.com/ocicl/petit.string-utils/blob/master/README.org)

**ocicl registry names:** `petit.string-utils`

---


## rexxparse

**System Name:** `rexxparse`

**Purpose:** A string parsing tool inspired by the REXX PARSE construct.

**Why Use It:**
- **Parsing DSL**: DSL to scan, tokenize, extract and transform semi-structured strings
- **Variable Binding**: Binds the extracted results to variables in the body of `parse`
- **REXX-Inspired**: Inspired by the REXX PARSE command
- **Typed Captures**: Templates can convert pieces, such as `(float dollars)`

**Best For:** Extracting fields from log lines and other semi-structured text.

**Upstream:** [Project source](https://github.com/dtenny/rexxparse)

**ocicl recipes:** [rexxparse](https://github.com/ocicl/rexxparse/blob/master/README.org)

**ocicl registry names:** `rexxparse`

---


## trivial-left-pad

**System Name:** `trivial-left-pad`

**Purpose:** Left-pads strings to a specified width.

**Why Use It:**
- **left-pad Port**: Common Lisp version of the node.js left-pad package
- **Similar API**: Designed to have an API similar to node's while remaining idiomatic Lisp

**Best For:** Padding strings on the left as in node's left-pad.

**Note:** Not on Quicklisp; link into local-projects.

**Upstream:** [Project source](https://gitlab.com/mbabich/trivial-left-pad)

**ocicl recipes:** [trivial-left-pad](https://github.com/ocicl/trivial-left-pad/blob/master/README.org)

**ocicl registry names:** `trivial-left-pad`

---
