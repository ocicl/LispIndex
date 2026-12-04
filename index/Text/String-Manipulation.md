# Text: String-Manipulation

12 libraries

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


## cl-str (str)

**System Name:** `str` (nickname for `cl-str`)

**Purpose:** Modern and consistent string manipulation library.

**Why Use It:**
- **Modern API**: `(str:trim s)` instead of verbose standard functions
- **Consistent**: `s` always last argument (pipe-friendly)
- **Fixes Surprises**: `(str:downcase nil)` => `nil`, not `"nil"`
- **Discoverable**: Single library for string operations
- **Rich Functions**: trim, concat, split, join, contains, lines, words, etc.
- **Only Dependency**: cl-ppcre
- **Well-Documented**: Comprehensive README with examples

**Best For:** All string manipulation in Common Lisp projects.

**Note:** De facto modern standard for string handling.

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

**Upstream:** [Project source](https://github.com/traut/cl-portmanteau)

**ocicl recipes:** [cl-portmanteau](https://github.com/ocicl/cl-portmanteau/blob/master/README.org)

**ocicl registry names:** `portmanteau`

---


## cl-text-splitter

**System Name:** `text-splitter`

**Purpose:** A Common Lisp text splitting library.

**Upstream:** [Project source](https://github.com/atgreen/cl-text-splitter)

**ocicl recipes:** [cl-text-splitter](https://github.com/ocicl/cl-text-splitter/blob/master/README.org)

**ocicl registry names:** `text-splitter`

---


## petit.string-utils

**System Name:** `petit.string-utils`

**Purpose:** A toolbox Common Lisp about string modification.

**Upstream:** [Project source](https://github.com/ichimal/petit.string-utils)

**ocicl recipes:** [petit.string-utils](https://github.com/ocicl/petit.string-utils/blob/master/README.org)

**ocicl registry names:** `petit.string-utils`

---


## quaviver

**System Name:** `quaviver`

**Purpose:** A portable and extensible floating point base conversion and string library.

**Upstream:** [Project source](https://github.com/s-expressionists/Quaviver)

**ocicl recipes:** [quaviver](https://github.com/ocicl/quaviver/blob/master/README.org)

**ocicl registry names:** `quaviver`

---


## rexxparse

**System Name:** `rexxparse`

**Purpose:** A string parsing tool inspired by the REXX PARSE construct.

**Upstream:** [Project source](https://github.com/dtenny/rexxparse)

**ocicl recipes:** [rexxparse](https://github.com/ocicl/rexxparse/blob/master/README.org)

**ocicl registry names:** `rexxparse`

---


## trivial-left-pad

**System Name:** `trivial-left-pad`

**Purpose:** Left-pads strings to a specified width.

**Upstream:** [Project source](https://gitlab.com/mbabich/trivial-left-pad)

**ocicl recipes:** [trivial-left-pad](https://github.com/ocicl/trivial-left-pad/blob/master/README.org)

**ocicl registry names:** `trivial-left-pad`

---
