# Meta-Programming: Infix-Syntax

9 libraries

---

## arithmetic-operators-as-words

**System Name:** `arithmetic-operators-as-words`

**Purpose:** Word-based names for arithmetic operators (e.g., `greater-than` instead of `>`).

**Why Use It:**
- **Readable Code**: Use `greater-than` instead of `>` for clarity
- **Word Operators**: `add`, `subtract`, `multiply`, `divide`, `greater-than`, `less-than`, etc.
- **Learning**: Helpful for teaching or those new to symbolic operators
- **Wrappers**: Simple wrappers around standard operators

**Best For:** Teaching environments or projects prioritizing English-word readability over symbols.

**ocicl recipes:** [arithmetic-operators-as-words](https://github.com/ocicl/arithmetic-operators-as-words/blob/master/README.org)

**ocicl registry names:** `arithmetic-operators-as-words`

---


## binfix

**System Name:** `binfix`

**Purpose:** Powerful infix syntax notation for Common Lisp S-expressions.

**Why Use It:**
- **Infix Notation**: Write arithmetic and logic in infix style
- **Whole Programs**: Not just arithmetic - full program support
- **Function Definitions**: Semicolon-separated definitions
- **Local Functions**: Simplified local function definitions
- **No Imports**: No need to import symbols to use BINFIX
- **Let Extensions**: Support for multiple-value and destructuring bind
- **B-terms**: Indexing-like operations

**Best For:** Developers preferring infix notation or needing to write math-heavy code more naturally.

**Note:** In development (v0.50) - transitioning from experimental to stable.

**ocicl recipes:** [binfix](https://github.com/ocicl/binfix/blob/master/README.org)

**ocicl registry names:** `binfix`

---


## glyphs

**System Name:** `glyphs`

**Purpose:** Reduce verbosity in Common Lisp with Unicode glyphs and pattern matching syntax.

**Why Use It:**
- **Concise Syntax**: ƒ for defun, λ for lambda, → for pattern matching
- **Pattern Matching**: Match on values, types, predicates
- **Type Safety**: Built-in type annotations (ƒ→)
- **Regex Support**: ~"pattern"~ for regex matching, |"replacement"| for replacing
- **Multiple Args**: α, αb, αc for multiple parameters
- **Readtable**: Custom readtable for glyph syntax
- **Editor Support**: Keybindings for Emacs, Vim, OSX, StumpWM

**Best For:** Concise functional-style programming, pattern matching.

**Note:** Inspired by BODOL. Requires Unicode support.

**ocicl recipes:** [glyphs](https://github.com/ocicl/glyphs/blob/master/README.org)

**ocicl registry names:** `glyphs`

---


## infix-math

**System Name:** `infix-math`

**Purpose:** Infix mathematical notation for transcribing formulas into Lisp.

**Why Use It:**
- **Infix Syntax**: $ macro for infix math
- **Operator Precedence**: Shunting yard algorithm
- **Literal Coefficients**: 2x for (* 2 x), inspired by Julia
- **CSE**: Automatic common subexpression elimination
- **Calculator Mode**: Turn REPL into calculator
- **Extensible**: Declare custom operators
- **Fractions**: Smart handling of / vs over
- **^ Exponentiation**: Convenient power operator

**Best For:** Transcribing mathematical formulas, scientific computing, readable math.

**Note:** Makes screen formulas match paper formulas. Prevents transcription errors.

**ocicl recipes:** [infix-math](https://github.com/ocicl/infix-math/blob/master/README.org)

**ocicl registry names:** `infix-math`

---


## cmu-infix

**System Name:** `cmu-infix`

**Purpose:** Write mathematical expressions using infix notation in Common Lisp.

**Why Use It:**
- **Readable Math**: Write math as #I(a + b) instead of (+ a b)
- **Rich Operators**: Arithmetic, comparison, bitwise, array indexing
- **Named Readtables**: Clean integration via named-readtables
- **Original CMU Work**: Based on Mark Kantrowitz's 1993 library
- **Modern Updates**: Modernized by Robert Smith for contemporary CL

**Best For:** Mathematical code, scientific computing, formula-heavy code, porting math algorithms.

**Note:** Uses #I reader macro. Stewardship by Rigetti Computing. Includes comprehensive examples and tests.

**ocicl recipes:** [cmu-infix](https://github.com/ocicl/cmu-infix/blob/master/README.org)

**ocicl registry names:** `cmu-infix`

---


## mexpr

**System Name:** `mexpr`

**Purpose:** Macro for infix math expressions.

**Why Use It:**
- **Infix Notation**: Write mathematical expressions in infix notation
- **Math Syntax**: Traditional mathematical syntax
- **Reader Macro**: Custom reader for math expressions
- **Extensible**: Define custom operators
- **CL-Syntax**: Integration with cl-syntax
- **Natural Math**: More natural mathematical notation

**Best For:** Mathematical computations, scientific applications, educational code, or improving readability of complex mathematical expressions.

**ocicl recipes:** [mexpr](https://github.com/ocicl/mexpr/blob/master/README.org)

**ocicl registry names:** `mexpr`

---


## poler

**System Name:** `poler`

**Purpose:** An infix notation macro generator for Common Lisp.

**Why Use It:**
- **Infix To Prefix**: Generates macros that convert infix notation to prefix notation
- **Operator Types**: Supports `:infixl`, `:infixr`, `:infix` and `:prefix-n` operator types with precedence
- **Easy DSLs**: Aims to make building DSLs on Common Lisp easy via `define-poler`

**Best For:** Best for defining custom infix-notation macros or DSLs.

**Upstream:** [Project source](https://github.com/carrotflakes/poler)

**ocicl recipes:** [poler](https://github.com/ocicl/poler/blob/master/README.org)

**ocicl registry names:** `poler`

---


## polisher

**System Name:** `polisher`

**Purpose:** Infix notation to S-expression (Polish notation) translator for Common Lisp.

**Why Use It:**
- **Infix Reader Macro**: Formulae inside `#i{ ... }` are interpreted as infix notation after `activate-infix-syntax`
- **Function Form**: The `polish` macro does the same translation without the reader macro
- **Function Calls**: Supports calls like `#i{atan(1.0d0, 1.0d0)}` and complex literals such as `#c(1 2)`
- **Flexible Spacing**: Spaces can be inserted anywhere, though some are needed after literals like `#b101`

**Best For:** Best for writing math expressions in infix notation inside Common Lisp code.

**Upstream:** [Project source](https://github.com/mrcdr/polisher)

**ocicl recipes:** [polisher](https://github.com/ocicl/polisher/blob/master/README.org)

**ocicl registry names:** `polisher`

---


## ugly-tiny-infix-macro

**System Name:** `ugly-tiny-infix-macro`

**Purpose:** A tiny and simple macro to allow writing of binary operations in infix notation.

**Why Use It:**
- **Infix Syntax**: `($ 1 + 2)` expands to `(+ 1 2)`
- **Operator Precedence**: Operators are grouped by precedence, with defaults taken from the C++ standard
- **Lisp Operands**: A parenthesized operand is treated as an ordinary Lisp form
- **Customizable**: The operator list and priorities can be changed

**Best For:** Best for writing arithmetic and logical expressions in infix notation inside Lisp code.

**Upstream:** [Project source](https://github.com/peey/ugly-tiny-infix-macro)

**ocicl recipes:** [ugly-tiny-infix-macro](https://github.com/ocicl/ugly-tiny-infix-macro/blob/master/README.org)

**ocicl registry names:** `ugly-tiny-infix-macro`

---
