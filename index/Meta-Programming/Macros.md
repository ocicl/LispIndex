# Meta-Programming: Macros

37 libraries

---

## agutil

**System Name:** `agutil`

**Purpose:** Utility functions and macros not found in other utility packages.

**Why Use It:**
- **Gensyms Helper**: `gensyms` function for generating multiple unique symbols
- **Package Merging**: Merge multiple packages' exports into a new package
- **Symbol Shadowing**: Automatic symbol shadowing when merging packages
- **Macro Writing**: Utilities specifically for writing macros

**Best For:** Projects needing specific utilities for macro writing and package management.

**ocicl recipes:** [agutil](https://github.com/ocicl/agutil/blob/main/README.org)

**ocicl registry names:** `agutil`

---


## anaphora

**System Name:** `anaphora`

**Purpose:** Collection of anaphoric macros for implicit bindings.

**Why Use It:**
- **Implicit IT**: Macros like `aif`, `awhen`, `acond` that implicitly bind `it`
- **Two Families**: Basic anaphora and extended anaphora variants
- **Reduced Verbosity**: Avoid repeating expressions in conditional forms
- **Classic Pattern**: Well-known pattern from other Lisps

**Best For:** Code using anaphoric patterns for conciseness, though use sparingly for maintainability.

**Note:** Public domain. Extensive use can harm code clarity.

**ocicl recipes:** [anaphora](https://github.com/ocicl/anaphora/blob/master/README.org)

**ocicl registry names:** `anaphora`

---


## defclass-std

**System Name:** `defclass-std`

**Purpose:** DRY and succinct standard class writing macro.

**Why Use It:**
- **Less Boilerplate**: Reduce class definition boilerplate
- **Auto-Initforms**: Automatic initforms and accessors
- **Typo Prevention**: Prevent common typos in class definitions
- **Print Methods**: Easy print-object method generation
- **DRY**: Don't Repeat Yourself in class definitions

**Best For:** Quick class prototyping and reducing class boilerplate.

**ocicl recipes:** [defclass-std](https://github.com/ocicl/defclass-std/blob/master/README.org)

**ocicl registry names:** `defclass-std`

---


## defstar

**System Name:** `defstar`

**Purpose:** Enhanced function/method/variable definition macros with type declarations and contracts.

**Why Use It:**
- **Type Declarations**: Easy inline type declarations in lambda lists
- **Return Types**: Declare function return types
- **Ignored Variables**: Use `_` for ignored arguments
- **Assertions**: Simple programming by contract with assertions
- **All Macros**: defun*, defmethod*, defgeneric*, defvar*, lambda*, etc.
- **No Dependencies**: Standalone library

**Best For:** Type-safe programming with simple contract assertions.

**ocicl recipes:** [defstar](https://github.com/ocicl/defstar/blob/master/README.org)

**ocicl registry names:** `defstar`

---


## easy-macros

**System Name:** `easy-macros`

**Purpose:** Easy way to write with-* style macros using call-with pattern.

**Why Use It:**
- **Macro Automation**: Automates call-with pattern
- **90% of Macros**: Handles most common macro patterns
- **Less Error-Prone**: Avoid common macro mistakes
- **Recompilation**: Changes don't require recompiling callers

**Best For:** Writing with-* style macros quickly and correctly.

**ocicl recipes:** [easy-macros](https://github.com/ocicl/easy-macros/blob/master/README.org)

**ocicl registry names:** `easy-macros`

---


## let-plus

**System Name:** `let-plus`

**Purpose:** Destructuring extension of `let*`.

**Why Use It:**
- **Destructuring**: Powerful destructuring in let bindings
- **Clean Syntax**: More consistent than metabang-bind
- **&ign**: Ignore values cleanly
- **Placeholder Macros**: Editor hints and syntax highlighting
- **Easy Extension**: Very easy to extend
- **Multiple Forms**: Arrays, slots, structures, property lists, etc.
- **Read-Write and Read-Only**: Both forms available

**Best For:** Complex destructuring in let bindings.

**Note:** Small implementation (<300 LOC). Inspired by metabang-bind.

**ocicl recipes:** [let-plus](https://github.com/ocicl/let-plus/blob/master/README.org)

**ocicl registry names:** `let-plus`

---


## metabang-bind

**System Name:** `metabang-bind`

**Purpose:** Powerful destructuring bind macro (bind is let and more).

**Why Use It:**
- **Destructuring**: Advanced destructuring beyond let
- **Many Forms**: Supports lists, arrays, structures, slots, etc.
- **Classic**: Well-known in CL community
- **Inspiration**: Inspired let-plus

**Best For:** Complex destructuring patterns.

**Note:** Unmaintained but still widely used. See let-plus for maintained alternative.

**ocicl recipes:** [metabang-bind](https://github.com/ocicl/metabang-bind/blob/master/README.org)

**ocicl registry names:** `metabang-bind`

---


## cl-anonfun

**System Name:** `cl-anonfun`

**Purpose:** Simple anonymous function notation with special symbols.

**Why Use It:**
- **Concise Syntax**: `(fn (* % %))` instead of `(lambda (x) (* x x))`
- **Positional Args**: `%1`, `%2`, `%3` for arguments
- **Rest Args**: `%&` for rest arguments
- **Macro-based**: Expands to standard lambda forms
- **Clojure-like**: Similar to Clojure's `#()` reader macro
- **Simple**: Single macro, easy to use

**Best For:** Quick anonymous functions, functional programming, less verbose code.

**Note:** Similar to Clojure's anonymous function syntax.

**ocicl recipes:** [cl-anonfun](https://github.com/ocicl/cl-anonfun/blob/master/README.org)

**ocicl registry names:** `cl-anonfun`

---


## collectors

**System Name:** `collectors`

**Purpose:** Macros for collecting values (from arnesi).

**Why Use It:**
- **Collecting Macros**: Easy value aggregation
- **arnesi Origin**: Extracted from arnesi for lighter dependency
- **Aggregators**: Functions/objects that combine many values
- **Performance**: Optimized collection operations
- **API Evolution**: Diverged from arnesi for improvements
- **Common Patterns**: Reducing and collecting idioms

**Best For:** Accumulating values, functional-style collection operations.

**Note:** Useful standalone extraction from arnesi library.

**ocicl recipes:** [collectors](https://github.com/ocicl/collectors/blob/master/README.org)

**ocicl registry names:** `collectors`

---


## fn

**System Name:** `fn`

**Purpose:** Lambda shorthand macros with implicit arguments.

**Why Use It:**
- **Concise Lambdas**: Shorter than `lambda` for simple cases
- **Implicit Args**: `_`, `_1`, `_@` for arguments
- **Reader Macro**: `λ` for Clojure-like syntax
- **Partial Application**: `fn~` and `fn~r` functions
- **Composition**: `fn+` for function composition
- **Named Readtables**: Safe reader macro usage

**Best For:** Functional programming, map/reduce, concise code.

**Note:** Enable reader macro with `(named-readtables:in-readtable :fn.reader)`

**ocicl recipes:** [fn](https://github.com/ocicl/fn/blob/master/README.org)

**ocicl registry names:** `fn`

---


## lambda-fiddle

**System Name:** `lambda-fiddle`

**Purpose:** Lambda list argument destructuring library (moved to Codeberg).

**Why Use It:**
- **Lambda Destructuring**: Advanced lambda list parsing
- **Shinmera Library**: By Shinmera
- **Moved to Codeberg**: No longer on GitHub (August 2025)

**Best For:** Lambda list manipulation, macro writing tools.

**Note:** Check Shinmera's projects page on Codeberg for current version.

**ocicl recipes:** [lambda-fiddle](https://github.com/ocicl/lambda-fiddle/blob/master/README.org)

**ocicl registry names:** `lambda-fiddle`

---


## misc-extensions

**System Name:** `misc-extensions`

**Purpose:** Collection of macros for functional programming including mvlet, gmap, and more.

**Why Use It:**
- **mvlet/mvlet\***: Like let but binds multiple values elegantly
- **gmap**: Generalized mapping over any collection type
- **fn**: Short lambda with automatic ignore declarations
- **define-class**: Succinct class definitions
- **deflex**: Global lexical variables
- **nlet**: Nested let with flexible parallel/sequential binding

**Best For:** Functional programming, reducing boilerplate, iteration utilities.

**Note:** By Scott Burson. GMap is extensible with custom arg/result types.

**ocicl recipes:** [devel](https://github.com/ocicl/devel/blob/master/README.org), [misc-extensions](https://github.com/ocicl/misc-extensions/blob/master/README.org)

**ocicl registry names:** `misc-extensions`

---


## check-bnf

**System Name:** `check-bnf`

**Purpose:** BNF-like syntax checker for macro arguments providing documentation and validation.

**Why Use It:**
- **Macro Documentation**: BNF syntax serves as executable documentation
- **Compile-Time Validation**: Catch macro argument errors early with clear messages
- **Self-Documenting**: BNF included in docstrings via DOC macro
- **Global Definitions**: DEFBNF for reusable BNF patterns across macros
- **Error Messages**: Detailed failure reporting with BNF context
- **Multiple Implementations**: Tested on SBCL, CCL, CLISP, CMUCL, ECL, Allegro, ABCL

**Best For:** Macro authors who want better documentation and validation, DSL implementations, or complex macro systems requiring clear syntax specifications.

**Note:** MIT license. Some pretty-printing quirks on CLISP/ABCL/Allegro. Provides <LAMBDA-LIST>, <FUNCTION-TYPE>, <DECLARATION> patterns.

**ocicl recipes:** [check-bnf](https://github.com/ocicl/check-bnf/blob/master/README.org)

**ocicl registry names:** `check-bnf`

---


## cl-emacs-if

**System Name:** `cl-emacs-if`

**Purpose:** Emacs-style IF and WHILE statements for Common Lisp.

**Why Use It:**
- **Emacs-like Syntax**: Multiple body forms without progn
- **IF with Multiple Forms**: Multiple consequent/alternative forms
- **WHILE Loops**: Emacs-style while loops
- **Familiar**: For Emacs Lisp programmers

**Best For:** Emacs Lisp ports, alternative control flow syntax.

**Note:** Shadow-import to avoid conflicts with CL:IF.

**ocicl recipes:** [cl-emacs-if](https://github.com/ocicl/cl-emacs-if/blob/master/README.org)

**ocicl registry names:** `cl-emacs-if`

---


## Clith

**System Name:** `clith`

**Purpose:** Generic WITH macro for resource management and automatic cleanup.

**Why Use It:**
- **Unified Interface**: Single macro for all WITH-* operations
- **Extensible**: Define custom WITH expansions via defwith
- **Declarations**: Full support for Common Lisp declarations
- **Macro Detection**: Detects and handles symbol-macros correctly

**Best For:** Resource management, custom WITH-* macros, cleanup patterns, file handling.

**Note:** Comprehensive replacement for individual WITH-* macros.

**ocicl recipes:** [Clith](https://github.com/ocicl/Clith/blob/master/README.org)

**ocicl registry names:** `clith`

---


## cl-punch

**System Name:** `cl-punch`

**Purpose:** Scala-like anonymous lambda literals with concise syntax.

**Why Use It:**
- **Concise Syntax**: ^(* 2 _) instead of (lambda (x) (* 2 x))
- **Underscore Args**: Each _ becomes a lambda argument
- **Argument Reuse**: <_ reuses last argument
- **Argument Reordering**: _! brings argument to top of list
- **Reader Macro**: Enable via enable-punch-syntax
- **Less Typing**: Reduce boilerplate in functional code

**Best For:** Functional programming, quick lambdas, data transformation, REPL sessions.

**Note:** MIT License. Simple reader macro for cleaner code.

**ocicl recipes:** [cl-punch](https://github.com/ocicl/cl-punch/blob/master/README.org)

**ocicl registry names:** `cl-punch`

---


## cl-with

**System Name:** `cl-with`

**Purpose:** WITH- macro collection for resource allocation and slot rebinding.

**Why Use It:**
- **Resource Management**: Automatic cleanup with WITH- macros
- **Foreign Slots**: Work with CFFI foreign structures
- **MOP Integration**: Uses closer-mop for slot access
- **Ergonomic**: Simplifies common patterns

**Best For:** Resource management, CFFI code, automatic cleanup patterns.

**Note:** BSD 3-clause license. Version 0.0.1. Utility macro library.

**ocicl recipes:** [cl-with](https://github.com/ocicl/cl-with/blob/master/README.org)

**ocicl registry names:** `cl-with`

---


## defrec

**System Name:** `defrec`

**Purpose:** Define mutually recursive functions at the top level.

**Why Use It:**
- **Recursive Functions**: Define mutually recursive functions cleanly
- **Top-Level Definitions**: Works at the top level like defun
- **Simple Syntax**: Clean macro for defining function groups
- **Type Declarations**: Support for type declarations in recursive functions

**Best For:** Mutually recursive algorithms, state machines, interpreters, parsers.

**Note:** By Robert Smith. Enables clean definition of interdependent functions.

**ocicl recipes:** [defrec](https://github.com/ocicl/defrec/blob/master/README.org)

**ocicl registry names:** `defrec`

---


## destructuring-bind-star

**System Name:** `destructuring-bind-star`

**Purpose:** Enhanced destructuring-bind with better error handling.

**Why Use It:**
- **Better Errors**: Custom DESTRUCTURING-ERROR condition
- **Error Inspection**: Readers for expression, lambda-list, and reason
- **Drop-In Replacement**: Can replace standard destructuring-bind
- **Debuggability**: Easier to catch and handle destructuring failures

**Best For:** Debugging destructuring, error handling, macro development.

**Note:** Signals specific error type instead of generic ERROR condition.

**ocicl recipes:** [destructuring-bind-star](https://github.com/ocicl/destructuring-bind-star/blob/master/README.org)

**ocicl registry names:** `destructuring-bind-star`

---


## easy-bind

**System Name:** `easy-bind`

**Purpose:** Easy local binding for Common Lisp with paren-free syntax.

**Why Use It:**
- **Paren-Free Syntax**: Uses LOOP-style equational syntax for bindings
- **Clean Code**: Reduces parentheses clutter in LET-style forms
- **Extensible**: Easy facility for defining new binding forms
- **Pattern Matching**: LETMATCH for destructuring with patterns
- **No Dependencies**: Pure Common Lisp with no external dependencies
- **Portable**: Works with SBCL, CMUCL, ECL, and Clisp

**Best For:** Projects preferring less-nested syntax, developers coming from other languages, reducing visual clutter.

**Note:** MIT license. By Marius Gaarde. Makes local variable binding more convenient with cleaner syntax.

---


## let-over-lambda

**System Name:** `let-over-lambda`

**Purpose:** Production code from letoverlambda.com book with advanced Lisp macros.

**Why Use It:**
- **Advanced Macros**: Techniques from "Let Over Lambda" book by Doug Hoyte
- **Closure Patterns**: Advanced closure and macro patterns
- **Code from Book**: Production-ready code from the book
- **Reader Macros**: Named readtables support for custom syntax
- **Defmacro Utilities**: Powerful macro-writing tools

**Best For:** Advanced macro programming, closure techniques, metaprogramming.

**Note:** BSD Simplified license. Requires named-readtables, fare-quasiquote-extras.

**ocicl recipes:** [let-over-lambda](https://github.com/ocicl/let-over-lambda/blob/master/README.org)

**ocicl registry names:** `let-over-lambda`

---


## monkeylib-macro-utilities

**System Name:** `com.gigamonkeys.macro-utilities`

**Purpose:** Standard macro-writing macros (deprecated, use Alexandria instead).

**Why Use It:**
- **Macro Helpers**: Utilities for writing macros
- **Historical**: Legacy library from Peter Seibel

**Best For:** Legacy code maintenance.

**Note:** Deprecated. Peter Seibel recommends using Alexandria instead for new code.

**ocicl recipes:** [monkeylib-macro-utilities](https://github.com/ocicl/monkeylib-macro-utilities/blob/master/README.org)

**ocicl registry names:** `com.gigamonkeys.macro-utilities`

---


## new-op

**System Name:** `new-op`

**Purpose:** NEW operator that subsumes all Common Lisp make-* functions and methods.

**Why Use It:**
- **Unified Constructor**: Single NEW operator replaces make-instance, make-array, make-hash-table, etc.
- **Type-Based Dispatch**: Automatically calls appropriate make-* function based on type
- **Cleaner Syntax**: Consistent constructor syntax across all types

**Best For:** Code consistency, unified object creation, cleaner APIs.

**Note:** BSD licensed by Marco Antoniotti. Provides a uniform constructor interface for Common Lisp.

**ocicl recipes:** [new-op](https://github.com/ocicl/new-op/blob/master/README.org)

**ocicl registry names:** `new-op`

---


## definer

**System Name:** `definer`

**Purpose:** A DEF macro for Common Lisp.

**Why Use It:**
- **Unified DEF**: Single DEF macro replaces various def* forms
- **Extensible**: Custom definition types can be added
- **Cleaner Syntax**: More elegant than multiple def* macros
- **Simple**: Lightweight implementation

**Best For:** Projects preferring a unified definition macro over separate def* forms.

**Note:** Licensed under BSD. Author: Marco Antoniotti.

**ocicl recipes:** [definer](https://github.com/ocicl/definer/blob/master/README.org)

**ocicl registry names:** `definer`

---


## expanders

**System Name:** `expanders`

**Purpose:** Tool for defining expanders.

**Why Use It:**
- **Macro Utilities**: Framework for defining code expanders
- **Composable**: Build complex expanders from simple components
- **Minimal Dependencies**: Only depends on Alexandria
- **Extensible**: Easy to define custom expansion rules

**Best For:** Macro development, code transformation tools, DSL implementation.

**Note:** Licensed under MIT. Author: Héctor Galbis Sanchis.

**ocicl recipes:** [expanders](https://github.com/ocicl/expanders/blob/master/README.org)

**ocicl registry names:** `expanders`

---


## f-underscore

**System Name:** `f-underscore`

**Purpose:** A tiny library of functional programming utils.

**Why Use It:**
- **Functional Utilities**: Collection of functional programming helpers
- **Code Brevity**: Make functional programs shorter and easier to read
- **No Syntax Extensions**: Avoid complex reader macros
- **Public Domain**: Completely free to use and modify

**Best For:** Functional programming, code composition, utility functions.

**Note:** Public Domain. Author: Nick Allen. Version 0.1.

**ocicl recipes:** [f-underscore](https://github.com/ocicl/f-underscore/blob/master/README.org)

**ocicl registry names:** `f-underscore`

---


## hu.dwim.def

**System Name:** `hu.dwim.def`

**Purpose:** General purpose, homogenous, extensible definer macro.

**Why Use It:**
- **Unified Definers**: Single macro framework for all definitions
- **Extensible**: Easy to add new definition types
- **Namespace Support**: Built-in namespace management
- **Iterator Support**: Advanced iteration definition support

**Best For:** Building DSLs, unified definition syntax, macro frameworks.

**Note:** Part of the hu.dwim library collection.

**ocicl recipes:** [hu.dwim.def](https://github.com/ocicl/hu.dwim.def/blob/master/README.org)

**Additional ASDF systems:** `hu.dwim.def+hu.dwim.common`, `hu.dwim.def+contextl`, `hu.dwim.def+cl-l10n`, `hu.dwim.def+swank`

**ocicl registry names:** `hu.dwim.def`, `hu.dwim.def_plus_cl-l10n`, `hu.dwim.def_plus_contextl`, `hu.dwim.def_plus_hu.dwim.common`, `hu.dwim.def_plus_swank`

---


## letrec

**System Name:** `letrec`

**Purpose:** A simple alternative to Scheme's LETREC.

**Why Use It:**
- **Recursive Bindings**: Scheme-like letrec for CL
- **Mutual Recursion**: Support for mutually recursive functions
- **Simple**: Minimal, focused implementation
- **Utility**: Programming convenience

**Best For:** Functional programming, recursive definitions, Scheme-style coding.

**Note:** Public Domain. Author: Robert Smith. Uses alexandria.

**ocicl recipes:** [letrec](https://github.com/ocicl/letrec/blob/master/README.org)

**ocicl registry names:** `letrec`

---


## letv

**System Name:** `letv`

**Purpose:** Combine LET and MULTIPLE-VALUE-BIND with less verbosity.

**Why Use It:**
- **Concise Syntax**: Less verbose than nested bindings
- **Multiple Values**: Handle multiple values elegantly
- **LETV and LETV***: Both parallel and sequential versions
- **Less Indentation**: Cleaner code structure

**Best For:** Multiple value handling, cleaner code, reducing indentation.

**Note:** Licensed under BSD. Author: Marco Antoniotti. Exports LETV and LETV* macros.

**ocicl recipes:** [letv](https://github.com/ocicl/letv/blob/master/README.org)

**ocicl registry names:** `letv`

---


## lineva

**System Name:** `lineva`

**Purpose:** Linear evaluation macro system.

**Why Use It:**
- **Linear Evaluation**: Alternative evaluation order
- **Macro System**: Custom evaluation semantics
- **No Dependencies**: Standalone library
- **Experimental**: Novel programming paradigm

**Best For:** Macro experimentation, evaluation order control, language research.

**Note:** Licensed under GPLv3. Author: Li Dzangfan. Version 0.0.1.

**ocicl recipes:** [lineva](https://github.com/ocicl/lineva/blob/master/README.org)

**ocicl registry names:** `lineva`

---


## macrodynamics

**System Name:** `macrodynamics`

**Purpose:** A language extension for creating bindings scoped to the entire expansion process of a region of code.

**Why Use It:**
- **Macro Scope**: Bindings spanning entire macro expansion
- **Metaprogramming**: Advanced macro programming techniques
- **Expansion Control**: Control variable scope during macroexpansion
- **Code Generation**: Sophisticated code generation patterns
- **Alexandria**: Built on Alexandria utilities

**Best For:** Advanced macro systems, code generation frameworks, or projects requiring sophisticated control over macroexpansion environments.

**ocicl recipes:** [macrodynamics](https://github.com/ocicl/macrodynamics/blob/master/README.org)

**ocicl registry names:** `macrodynamics`

---


## mbe

**System Name:** `mbe`

**Purpose:** Scheme Macros for Common Lisp (Unhygienic).

**Why Use It:**
- **Scheme Macros**: Scheme-style pattern matching macros
- **Pattern Matching**: Pattern-based macro expansion
- **Syntax Rules**: Scheme syntax-rules style
- **Macro Programming**: Alternative macro definition style
- **Cross-Language**: Bridge Scheme and Common Lisp idioms

**Best For:** Scheme programmers using Common Lisp, learning different macro systems, or projects porting Scheme code to Common Lisp.

**ocicl recipes:** [mbe](https://github.com/ocicl/mbe/blob/master/README.org)

**ocicl registry names:** `mbe`

---


## trivial-macroexpand-all

**System Name:** `trivial-macroexpand-all`

**Purpose:** Call each implementation's macroexpand-all equivalent.

**Why Use It:**
- **Macroexpand All**: Full macro expansion
- **Portable**: Cross-implementation
- **Code Walking**: Full code expansion
- **SBCL CLTL2**: SBCL support
- **Unlicense**: Public domain

**Best For:** Macro writers, code analysis tools, or any code needing complete macro expansion.

**ocicl recipes:** [trivial-macroexpand-all](https://github.com/ocicl/trivial-macroexpand-all/blob/master/README.org)

**ocicl registry names:** `trivial-macroexpand-all`

---


## structure-ext

**System Name:** `structure-ext`

**Purpose:** Tiny structure extensions for Common Lisp.

**Why Use It:**
- **Structure Enhancements**: Extensions to defstruct
- **Left Arrow Accessors**: Special accessor syntax
- **Make-Instance**: CLOS-like make-instance for structures
- **As-Class**: Treat structures more like classes
- **Modular**: Sub-systems for different extensions
- **MIT License**: Permissive licensing

**Best For:** Projects using structures that want some CLOS-like conveniences or enhanced accessor syntax.

**ocicl recipes:** [structure-ext](https://github.com/ocicl/structure-ext/blob/master/README.org)

**ocicl registry names:** `structure-ext`

---


## cl-splicing-macro

**System Name:** `cl-splicing-macro`

**Purpose:** Macro, that actually inject several forms into surrounding macros, not just PROGN.

**Why Use It:**
- **Multi-Form Splicing**: Lets a macro inject several forms, not just one, into the surrounding macro's body
- **Definition Macro**: `define-maybe-splicing-macro` defines such macros, which use `sprogn`
- **Sampling Expansion**: `&sample` in the lambda list supplies a characteristic expansion used to detect splicing macros
- **DEFMACRO! Integration**: Usable from `defmacro!` in the DEFMACRO-ENHANCE system

**Best For:** Writing macros whose expansion should merge into the enclosing macro's argument list.

**Upstream:** [Project source](https://github.com/mabragor/cl-splicing-macro)

**ocicl recipes:** [cl-splicing-macro](https://github.com/ocicl/cl-splicing-macro/blob/master/README.org)

---


## defenum

**System Name:** `defenum`

**Purpose:** Macro for defining enumeration types in Common Lisp.

**Upstream:** [Project source](http://git.code.sf.net/p/defenum/code)

**ocicl recipes:** [defenum](https://github.com/ocicl/defenum/blob/master/README.org)

**ocicl registry names:** `defenum`

---


## x.let-star

**System Name:** `x.let-star`

**Purpose:** Extendible and minimalistic binding and destructuring.

**Why Use It:**
- **Combined Binding**: Combines `let*`, `destructuring-bind`, `multiple-value-bind`, `with-slots` and `with-accessors`
- **Slot Projection**: `:slotval` and `:accessorval` bind slot or accessor values to locals to avoid repeated lookup
- **Nested Destructuring**: Lists, arrays and multiple values can contain nested binders and `_` for don't-care
- **Array and Complex**: Destructures arrays and complex numbers

**Best For:** Best for code that wants one binding form for let*, destructuring and slot access.

**Upstream:** [Project source](https://github.com/ks/x.let-star)

**ocicl recipes:** [x.let-star](https://github.com/ocicl/x.let-star/blob/master/README.org)

**ocicl registry names:** `x.let-star`

---
