# Meta-Programming: Reader-Macros

28 libraries

---

## advanced-readtable

**System Name:** `advanced-readtable`

**Purpose:** Enhanced readtable with package aliases, shortcuts, and local package usage.

**Why Use It:**
- **Package Aliases**: Define per-package aliases for convenience
- **Package Shortcuts**: Shortcuts for package hierarchies
- **Local Use Package**: Use packages locally in forms with `package:(form)`
- **Local Intern**: Intern symbols with `package::(sym1 sym2)` syntax
- **Extensible**: Extend find-package and find-symbol behavior
- **SLIME Integration**: Works with SLIME editor integration

**Best For:** Projects with complex package hierarchies or those wanting more convenient package syntax.

**ocicl recipes:** [advanced-readtable](https://github.com/ocicl/advanced-readtable/blob/master/README.org)

**ocicl registry names:** `advanced-readtable`

---


## allioli

**System Name:** `allioli`

**Purpose:** Named readtable for easier lambda creation with `#¿` reader macro.

**Why Use It:**
- **Short Lambdas**: Simplified syntax for creating short anonymous functions
- **Reader Macro**: Single dispatch character `#¿` for lambda shorthand
- **Code Golf**: Reduce verbosity in functional code
- **Named Readtable**: Clean integration via named-readtables

**Best For:** Projects with heavy functional programming style wanting terser lambda syntax.

**ocicl recipes:** [allioli](https://github.com/ocicl/allioli/blob/master/README.org)

**ocicl registry names:** `allioli`

---


## curry-compose-reader-macros

**System Name:** `curry-compose-reader-macros`

**Purpose:** Reader macros for function partial application and composition.

**Why Use It:**
- **Concise Syntax**: `{+ 1}` for currying, `[f g]` for composition
- **Alexandria-Based**: Expands to Alexandria's curry/compose
- **Argument Order**: `_` for rcurry (reversed argument order)
- **Function Composition**: Square brackets for composition
- **Arity Specification**: Optional arity hints for efficiency
- **Split-Join**: `«»` brackets for splitting args across functions

**Best For:** Functional programming with concise point-free style.

**ocicl recipes:** [curry-compose-reader-macros](https://github.com/ocicl/curry-compose-reader-macros/blob/master/README.org)

**ocicl registry names:** `curry-compose-reader-macros`

---


## named-readtables

**System Name:** `named-readtables`

**Purpose:** Namespace for readtables like packages.

**Why Use It:**
- **Named Readtables**: Associate readtables with names
- **File Association**: Associate source files with readtable names
- **Localized**: Use readtables locally
- **Modular**: Modular readtable composition
- **defreadtable**: Macro to define readtable contents
- **SLIME Integration**: Development environment support

**Best For:** Managing and using readtables in a modular way.

**Note:** Provides named readtables for projects using custom reader syntax.

**ocicl recipes:** [named-readtables](https://github.com/ocicl/named-readtables/blob/main/README.org)

**ocicl registry names:** `named-readtables`

---


## cl-syntax

**System Name:** `cl-syntax`

**Purpose:** Reader syntax conventions for Common Lisp and SLIME integration.

**Why Use It:**
- **SLIME Compatible**: Solves reader macro problems in SLIME
- **Declarative Syntax**: Syntax defined as data structures, not procedures
- **Named Readtables**: Uses named-readtables for management
- **Multiple Syntaxes**: Interpol, annot, markup, and more
- **`defsyntax` Macro**: Define new syntaxes declaratively
- **Swank Integration**: Handles swank server readtables correctly

**Best For:** Managing reader macros in SLIME, combining multiple syntaxes.

**Note:** Solves common SLIME reader macro compatibility issues.

**ocicl recipes:** [cl-syntax](https://github.com/ocicl/cl-syntax/blob/master/README.org)

**Additional ASDF systems:** `cl-syntax-annot`, `cl-syntax-anonfun`, `cl-syntax-clsql`, `cl-syntax-fare-quasiquote`, `cl-syntax-interpol`, `cl-syntax-markup`

**ocicl registry names:** `cl-syntax`, `cl-syntax-annot`, `cl-syntax-anonfun`, `cl-syntax-clsql`, `cl-syntax-fare-quasiquote`, `cl-syntax-interpol`, `cl-syntax-markup`

---


## cl-heredoc

**System Name:** `cl-heredoc`

**Purpose:** Here-document syntax for embedding multi-line strings.

**Why Use It:**
- **Multi-line Strings**: Embed large text blocks without escaping
- **Readability**: Cleaner code for SQL, HTML, or long text
- **Syntax Extension**: Reader macro for here-document support

**Best For:** Embedding SQL queries, HTML templates, multi-line text.

**Note:** Implements heredoc syntax via reader macros.

**ocicl recipes:** [cl-heredoc](https://github.com/ocicl/cl-heredoc/blob/master/README.org)

**ocicl registry names:** `cl-heredoc`

---


## cl-extended-comma

**System Name:** `cl-extended-comma`

**Purpose:** Extend the comma reader macro with dispatch-like functionality.

**Why Use It:**
- **Reader Extension**: Add two-character comma sequences
- **Dispatch Style**: Like dispatch reader macros but for comma
- **Custom Macros**: Define new comma reader behaviors
- **Backward Compatible**: Standard comma still works

**Best For:** Reader macro experimentation, DSL development.

**Note:** SBCL, ABCL, and ECL supported.

**ocicl recipes:** [cl-extended-comma](https://github.com/ocicl/cl-extended-comma/blob/master/README.org)

**Additional ASDF systems:** `extended-comma`

**ocicl registry names:** `extended-comma`

---


## lambda-reader

**System Name:** `lambda-reader`, `lambda-reader-8bit`

**Purpose:** Use Unicode character λ for LAMBDA in reader and printer.

**Why Use It:**
- **Unicode Lambda**: Write λ instead of LAMBDA for concise code
- **Reader Macro**: Integrates with named-readtables
- **Printer Support**: Print functions with λ character
- **8-bit Version**: Version specifically for 8-bit encodings

**Best For:** Concise code, Unicode-enabled editors, functional programming aesthetics.

**Note:** MIT license. Requires named-readtables.

**ocicl recipes:** [lambda-reader](https://github.com/ocicl/lambda-reader/blob/master/README.org)

**ocicl registry names:** `lambda-reader`, `lambda-reader-8bit`

---


## mstrings

**System Name:** `mstrings`

**Purpose:** Reader macro for pretty multiline strings with whitespace trimming.

**Why Use It:**
- **Trim Whitespace**: Automatically remove leading indentation from multiline strings
- **Escape Support**: Respect escaped whitespace characters
- **Line Concatenation**: Join lines with escaped newlines
- **Folding Mode**: Optional mode to fold multiple lines into one (space-separated)
- **Named Readtables**: Integration with named-readtables system
- **Shorthand Syntax**: Both #M"..." and #"..." syntax options

**Best For:** Multiline string literals, docstrings, embedded text, configuration strings.

**Note:** BSD 3-Clause License by Samuel Hunter. Helps keep source code aligned while removing unwanted indentation from string content.

**ocicl recipes:** [mstrings](https://github.com/ocicl/mstrings/blob/master/README.org)

**ocicl registry names:** `mstrings`

---


## curly

**System Name:** `curly`

**Purpose:** Reader macros for easy function currying and composition.

**Why Use It:**
- **Function Currying**: Convenient syntax for partial application
- **Function Composition**: Easy-to-read function composition operators
- **Reader Macros**: Extends Lisp syntax for functional programming
- **Concise Code**: More compact functional code

**Best For:** Functional programming with convenient currying and composition syntax.

**Note:** Licensed under BSD sans advertising clause. Author: Maciej Pasternacki.

**ocicl recipes:** [curly](https://github.com/ocicl/curly/blob/master/README.org)

**ocicl registry names:** `curly`

---


## datum-comments

**System Name:** `datum-comments`

**Purpose:** datum #;(comments) for common lisp.

**Why Use It:**
- **Datum Comments**: Scheme-style #; comment syntax for commenting out s-expressions
- **Reader Extension**: Extends the Lisp reader with datum comment syntax
- **Convenient**: Comment out entire forms without removing delimiters
- **Portable**: Works across Common Lisp implementations

**Best For:** Temporarily disabling s-expressions during development.

**Note:** Licensed under Public Domain (Unlicense). Author: Tom Gillespie.

**ocicl recipes:** [datum-comments](https://github.com/ocicl/datum-comments/blob/master/README.org)

**ocicl registry names:** `datum-comments`

---


## external-symbol-not-found

**System Name:** `external-symbol-not-found`

**Purpose:** Portability library for detecting reader errors from reading non-existing or non-external symbols.

**Why Use It:**
- **Error Detection**: Catch symbol reading errors portably
- **Package Safety**: Detect invalid package references
- **Cross-Implementation**: Works across different Lisp implementations
- **Simple Interface**: Easy to use condition detection

**Best For:** Package system tools, symbol validation, error handling.

**Note:** Licensed under Unlicense. Author: Michał "phoe" Herda. Version 0.0.2.

**ocicl recipes:** [external-symbol-not-found](https://github.com/ocicl/external-symbol-not-found/blob/master/README.org)

**ocicl registry names:** `external-symbol-not-found`

---


## illusion

**System Name:** `illusion`

**Purpose:** Customize and manage Lisp parentheses reader.

**Why Use It:**
- **Reader Customization**: Customize paren behavior
- **Named Readtables**: Integration with named-readtables
- **Syntax Control**: Fine-grained reader control
- **Paren Management**: Alternative paren handling
- **Custom Syntax**: Create custom Lisp syntax

**Best For:** DSLs, custom syntax, reader macros, syntax experiments.

**Note:** Licensed under MIT. Author: Bo Yao. Depends on named-readtables, alexandria, let-over-lambda.

**ocicl recipes:** [illusion](https://github.com/ocicl/illusion/blob/master/README.org)

**ocicl registry names:** `illusion`

---


## infix-dollar-reader

**System Name:** `infix-dollar-reader`

**Purpose:** Infix $ operator for reducing redundant parentheses.

**Why Use It:**
- **Infix Syntax**: Use $ for infix operations
- **Less Parens**: Reduce parenthesis clutter
- **Math Expressions**: More readable math
- **Reader Macro**: Integrates with cl-syntax
- **Optional Syntax**: Enable when desired

**Best For:** Mathematical code, reducing parentheses, DSLs with infix notation.

**Note:** Licensed under MIT. Author: SUZUKI Shingo. Depends on cl-syntax.

**ocicl recipes:** [infix-dollar-reader](https://github.com/ocicl/infix-dollar-reader/blob/master/README.org)

**ocicl registry names:** `infix-dollar-reader`

---


## infix-reader

**System Name:** `infix-reader`

**Purpose:** Reader macro for infix syntax with { ... }.

**Why Use It:**
- **Infix in Braces**: {a + b * c} syntax
- **Math Notation**: Familiar infix for math
- **Reader Macro**: Simple infix support
- **Optional**: Use where it helps readability

**Best For:** Mathematical expressions, readable arithmetic, DSLs.

**Note:** Licensed under Unlicense (public domain). Author: Allan Wei.

**ocicl recipes:** [infix-reader](https://github.com/ocicl/infix-reader/blob/master/README.org)

**ocicl registry names:** `infix-reader`

---


## hu.dwim.syntax-sugar

**System Name:** `hu.dwim.syntax-sugar`

**Purpose:** Various syntax extensions.

**Why Use It:**
- **Reader Extensions**: Multiple reader syntax extensions
- **Quasi-Quoting**: Enhanced quasi-quote support
- **String Quotes**: Custom string quote syntax
- **Number Literals**: Enhanced number literal syntax
- **Case Preservation**: Case-preserving readtable support
- **Feature Conditionals**: Enhanced feature conditional syntax
- **Unicode Support**: Optional unicode syntax extensions
- **Readtime Wrappers**: Readtime evaluation wrappers

**Best For:** Projects wanting enhanced Lisp syntax for better ergonomics and expressiveness.

**ocicl recipes:** [hu.dwim.syntax-sugar](https://github.com/ocicl/hu.dwim.syntax-sugar/blob/master/README.org)

**ocicl registry names:** `hu.dwim.syntax-sugar`

---


## named-read-macros

**System Name:** `named-read-macros`

**Purpose:** Make read macros more Lispy by attaching them to symbols.

**Why Use It:**
- **Symbol-Based Read Macros**: Attach read macros to symbols
- **Collision Avoidance**: Prevent readtable character conflicts
- **Named Readtables**: Built on named-readtables
- **Clean Interface**: Lispy read macro definition
- **Namespace Safety**: Avoid character conflicts

**Best For:** Projects with complex reader macros that need better organization and namespace management than character-based dispatch.

**ocicl recipes:** [named-read-macros](https://github.com/ocicl/named-read-macros/blob/master/README.org)

**ocicl registry names:** `named-read-macros`

---


## pythonic-string-reader

**System Name:** `pythonic-string-reader`

**Purpose:** Simple string literal definition that doesn't require escaping characters.

**Why Use It:**
- **Triple-Quoted Strings**: Python-style string literals
- **No Escaping**: Include quotes without backslashes
- **Named Readtables**: Uses named-readtables for clean integration
- **Multi-line Strings**: Natural multi-line string support
- **Code Clarity**: More readable string literals in source code
- **Non-invasive**: Only active when readtable is enabled
- **Simple**: Minimal, focused functionality

**Best For:** Projects with many string literals containing quotes, SQL queries, JSON templates, or any code where escaping becomes cumbersome.

**ocicl recipes:** [pythonic-string-reader](https://github.com/ocicl/pythonic-string-reader/blob/master/README.org)

**ocicl registry names:** `pythonic-string-reader`

---


## reader

**System Name:** `reader`

**Purpose:** Configurable reader macros for common tasks.

**Why Use It:**
- **Accessor Shortcuts**: Simplified syntax for hash tables, arrays, and nested accessors
- **Shell Commands**: Easy syntax for uiop:run-program
- **Set Literals**: Reader macro for set creation
- **Hash Table Syntax**: Concise hash table literals
- **Array Notation**: Convenient array syntax
- **Configurable**: Choose which reader macros to enable
- **MIT License**: Permissive licensing (beta version 0.11.0)

**Best For:** Interactive development, reducing boilerplate in REPL sessions, or projects wanting convenient syntactic sugar for common operations.

**ocicl recipes:** [reader](https://github.com/ocicl/reader/blob/master/README.org)

**ocicl registry names:** `reader`

---


## vernacular

**System Name:** `vernacular`

**Purpose:** Module system for language embeddings.

**Why Use It:**
- **Embedded Languages**: Support for embedded DSLs
- **Module System**: Modular language extensions
- **Package-Inferred**: Uses package-inferred-system
- **Language Extensions**: Build new language features
- **Extensible**: Framework for language embedding
- **MIT License**: Permissive licensing

**Best For:** Creating embedded domain-specific languages or extending Common Lisp with new language features.

**ocicl recipes:** [vernacular](https://github.com/ocicl/vernacular/blob/master/README.org)

**ocicl registry names:** `vernacular`

---


## with-cached-reader-conditionals

**System Name:** `with-cached-reader-conditionals`

**Purpose:** Read whilst collecting reader conditionals.

**Why Use It:**
- **Reader Conditionals**: Track reader conditional usage
- **Code Analysis**: Analyze conditional compilation
- **Reader Control**: Capture reader state
- **Metaprogramming**: Tools for code introspection
- **BSD 2 Clause License**: Permissive licensing

**Best For:** Code analysis tools, linters, or metaprogramming utilities that need to track reader conditionals.

**ocicl recipes:** [with-cached-reader-conditionals](https://github.com/ocicl/with-cached-reader-conditionals/blob/master/README.org)

**ocicl registry names:** `with-cached-reader-conditionals`

---


## Function-Literal

**System Name:** `function-literal`

**Purpose:** Clojure inspired Common Lisp function literal read macro.

**Why Use It:**
- **Clojure-style Literals**: `#f(- % %2)` expands to a lambda taking positional arguments
- **Nestable**: Function literals can be nested freely, unlike Clojure's
- **Sharp Backquote**: Supports `#f` followed by a backquote, as in `#f`(,% ,%)`
- **Constant Functions**: `#f10` makes a function that always returns 10

**Best For:** Writing short anonymous functions with Clojure-like syntax.

**Upstream:** [Project source](https://github.com/GordianNaught/Function-Literal)

**ocicl recipes:** [Function-Literal](https://github.com/ocicl/Function-Literal/blob/master/README.org)

---


## line-readtable

**System Name:** `line-readtable`

**Purpose:** Readtable library suited for line editing of Lisp code.

**Why Use It:**
- **Line-Oriented**: Line-by-line code editing support
- **REPL Enhancement**: Improved REPL interaction
- **Swank/Slynk Integration**: Special support for SLIME/SLY editors
- **Editor-Friendly**: Designed for interactive development
- **Named Readtable**: Clean integration via named-readtables

**Best For:** Interactive development, REPL usage, line-oriented code editing.

**Note:** Includes separate systems for Swank and Slynk integration.

**ocicl recipes:** [line-readtable](https://github.com/ocicl/line-readtable/blob/master/README.org)

**Additional ASDF systems:** `line-readtable/tests`, `line-readtable/slynk`, `line-readtable/swank`

**ocicl registry names:** `line-readtable`, `line-readtable_slash_slynk`, `line-readtable_slash_swank`, `line-readtable_slash_tests`

---


## pseudonyms

**System Name:** `pseudonyms`

**Purpose:** A reader-macro way to create non-destructive nicknames within portable Common Lisp.

**Why Use It:**
- **Non-Destructive Nicknames**: Reader-macro way to create package nicknames without `rename-package` side effects
- **Collision Avoidance**: Addresses nickname collisions, such as `GL` being used by at least three packages
- **User-Defined**: `defpseudonym` defines one in your code and `pmakunbound` removes it, referenced as `$lpn:something`
- **Settable Macro Character**: The reader macro character defaults to `$` and can be changed

**Best For:** Best for historical interest in portable package nicknames.

**Note:** The README says not to use it; use package-local nicknames instead.

**Upstream:** [Project source](https://github.com/phoe/pseudonyms)

**ocicl recipes:** [pseudonyms](https://github.com/ocicl/pseudonyms/blob/master/README.org)

**ocicl registry names:** `pseudonyms`

---


## reader-interception

**System Name:** `reader-interception`

**Purpose:** This library allows you to intercept the Lisp reader and replace the Lisp syntax with your own.

**Upstream:** [Project source](https://gitlab.common-lisp.net/frideau/reader-interception)

**ocicl recipes:** [reader-interception](https://github.com/ocicl/reader-interception/blob/master/README.org)

**ocicl registry names:** `reader-interception`

---


## trivial-escapes

**System Name:** `trivial-escapes`

**Purpose:** C-style escape directives for Common Lisp.

**Why Use It:**
- **C-Style Escapes**: Lets strings use escape sequences like `\n` and `\x4E00` through a `#"..."` reader
- **Four Readtables**: Provides `readtable`, `dq-readtable` and two mixins
- **Named Readtables**: Enable with `named-readtables:in-readtable trivesc:readtable`

**Best For:** Writing string literals with the escape sequences found in other languages.

**Upstream:** [Project source](https://github.com/williamyaoh/trivial-escapes)

**ocicl recipes:** [trivial-escapes](https://github.com/ocicl/trivial-escapes/blob/master/README.org)

**ocicl registry names:** `trivial-escapes`

---


## uneval

**System Name:** `uneval`

**Purpose:** Uneval provides a simple mechanism to do #. printing right and more.

**Why Use It:**
- **Correct #. Printing**: Prints `#.` notation that reads back correctly
- **Nested Coalescing**: Avoids unnecessary nested `#.` prefixes
- **Cross-Library**: Coalescing works across libraries that all use `uneval`

**Best For:** Best for authors who define `#.` printers for their own data types.

**Upstream:** [Project source](https://github.com/kchanqvq/uneval)

**ocicl recipes:** [uneval](https://github.com/ocicl/uneval/blob/main/README.org)

**ocicl registry names:** `uneval`

---


## with-c-syntax

**System Name:** `with-c-syntax`

**Purpose:** C language syntax in Common Lisp.

**Why Use It:**
- **C Syntax in Lisp**: Introduces C language syntax into Common Lisp
- **ISO C 90**: Has all features of an ISO C 90 freestanding implementation
- **Preprocessor**: Includes a C preprocessor and C numeric literals
- **Extensions**: Adds statement expressions and `with-` like macro support

**Best For:** Best for experimenting with writing C-style code inside Lisp.

**Note:** The author describes it as a fun package that is not for practical coding.

**Upstream:** [Project source](https://github.com/y2q-actionman/with-c-syntax)

**ocicl recipes:** [with-c-syntax](https://github.com/ocicl/with-c-syntax/blob/master/README.org)

**ocicl registry names:** `with-c-syntax`

---
