# Meta-Programming: Arrows

6 libraries

---

## arrow-macros

**System Name:** `arrow-macros`

**Purpose:** Clojure-like threading macros (`->`, `->>`) and swiss-arrows diamond wands.

**Why Use It:**
- **Threading**: Chain function calls with `->`and `->>`
- **Diamond Wands**: Swiss-arrows style `<>` placeholder threading
- **Readable Pipelines**: Make data transformation pipelines more readable
- **Clojure Style**: Familiar to Clojure programmers

**Best For:** Code with deep nesting or long chains of transformations that benefit from threading syntax.

**ocicl recipes:** [arrow-macros](https://github.com/ocicl/arrow-macros/blob/master/README.org)

**ocicl registry names:** `arrow-macros`

---


## arrows

**System Name:** `arrows`

**Purpose:** Threading macros inspired by Clojure and swiss-arrows.

**Why Use It:**
- **Comprehensive**: `->`, `->>`, `-<>`, `-<>>`, `as->`, `some->`, `some->>`, `cond->`, `cond->>`, and more
- **Maybe Threading**: `some->` and `some->>` stop on nil
- **Conditional Threading**: `cond->` and `cond->>` for conditional transformations
- **Nesting Support**: `->*` and `as->*` for nested threading
- **Well Maintained**: Active development and maintenance

**Best For:** Functional pipelines and data transformation chains, especially complex ones requiring conditional or nested threading.

**ocicl recipes:** [arrows](https://github.com/ocicl/arrows/blob/main/README.org)

**ocicl registry names:** `arrows`

---


## binding-arrows

**System Name:** `binding-arrows`

**Purpose:** Threading macros based on binding anonymous variables (fork of arrows with different semantics).

**Why Use It:**
- **Binding Semantics**: Expands to `let*` form, preserving intermediate bindings
- **Debugger-Friendly**: Preserves intermediate steps for debugging
- **Thread and Diamond**: `->`, `->>`, `-<>`, `-<>>` threading macros
- **Short-Circuiting**: `some->`, `some->>`, `some-<>`, `some-<>>` variants
- **Conditional**: `cond->` and `cond->>` for conditional threading
- **Evaluation**: Actually evaluates intermediate forms (unlike purely syntactic threading)

**Best For:** Data transformation pipelines where you want intermediate bindings preserved for debugging.

**Note:** Different semantics from classical Clojure threading macros - evaluates intermediate forms.

**ocicl recipes:** [binding-arrows](https://github.com/ocicl/binding-arrows/blob/main/README.org)

**ocicl registry names:** `binding-arrows`

---


## chain

**System Name:** `chain`

**Purpose:** Chaining/threading macros, one of them SETFing its first argument.

**Why Use It:**
- **Anaphoric Threading**: Thread values through transformations with <> placeholder
- **Setf Support**: SET=> macro updates place with threaded result
- **Early Exit**: Built-in BAIL and FINISH for short-circuiting
- **Conditional Forms**: :REQ and :COND for conditional threading
- **Lambda Support**: Direct lambda form support in chain
- **Let Bindings**: Inline variable bindings with :LET

**Best For:** Data transformation pipelines, functional programming style, reducing nested function calls, data processing workflows.

**Note:** BSD-3 License. Migrated to Codeberg. Different from typical threading macros, uses explicit <> placeholder.

**ocicl recipes:** [chain](https://github.com/ocicl/chain/blob/master/README.org)

**ocicl registry names:** `chain`

---


## clj-arrows

**System Name:** `clj-arrows`

**Purpose:** Clojure-compatible threading and arrow macros for Common Lisp.

**Why Use It:**
- **Full Compatibility**: Exact Clojure behavior for -> ->> as-> cond-> etc
- **Diamond Wands**: -<> -<>> with multiple <> substitutions
- **Documented**: Comprehensive docstrings with examples
- **Multi-Implementation**: Tested on SBCL, ABCL, ACL, CCL

**Best For:** Data pipeline transformation, functional composition, Clojure code porting.

**Note:** Provides exact Clojure semantics, unlike some other arrow macro packages.

**ocicl recipes:** [clj-arrows](https://github.com/ocicl/clj-arrows/blob/master/README.org)

**ocicl registry names:** `clj-arrows`

---


## piping

**System Name:** `piping`

**Purpose:** A library to enable simple message pipelines.

**Why Use It:**
- **Message Pipelines**: Build data processing pipelines with composable operations
- **No Dependencies**: Zero external dependencies for simplicity
- **Clean Design**: Enables functional-style data transformation chains
- **Array Processing**: Includes utilities for efficient array manipulation
- **Extensible**: Easy to add custom pipeline operations
- **Zlib License**: Permissive open source license

**Best For:** Applications that need to process data through multiple transformation stages, ETL operations, or functional programming patterns with data flow pipelines.

**ocicl recipes:** [piping](https://github.com/ocicl/piping/blob/master/README.org)

**ocicl registry names:** `piping`

---
