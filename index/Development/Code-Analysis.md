# Development: Code-Analysis

8 libraries

---

## cl-moss

**System Name:** `cl-moss`

**Purpose:** Utility for submitting code to Stanford's MOSS plagiarism detection system.

**Why Use It:**
- **Plagiarism Detection**: Submit code to MOSS for similarity analysis
- **Multiple Languages**: Supports 25+ programming languages including Lisp, C, Java, Python
- **Batch Submission**: Submit multiple source files at once
- **Base Files**: Exclude template/starter code from analysis
- **Wildcard Support**: Easy file selection with wildcards

**Best For:** Educational institutions, coding assessments, academic integrity checking.

**Note:** MIT License. Requires MOSS user ID from Stanford.

**ocicl recipes:** [cl-moss](https://github.com/ocicl/cl-moss/blob/master/README.org)

**ocicl registry names:** `cl-moss`

---


## lisp-critic-20240717-42b7dec

**System Name:** `lisp-critic`

**Purpose:** A Lisp code critiquing package.

**Why Use It:**
- **Code Review**: Automated code quality analysis
- **Best Practices**: Detect bad Lisp programming patterns
- **Educational**: Learn better Lisp idioms
- **Pattern Matching**: Rule-based code analysis

**Best For:** Code review, education, code quality, learning Lisp idioms.

**Note:** Licensed under MIT. Author: Chris Riesbeck. Maintainer: CHIBA Masaomi. Version 1.1.

**ocicl recipes:** [lisp-critic](https://github.com/ocicl/lisp-critic/blob/master/README.org)

**ocicl registry names:** `lisp-critic`

---


## clgrep

**System Name:** `clgrep`

**Purpose:** Semantic grep for Common Lisp codebases.

**Upstream:** [Project source](https://github.com/masatoi/clgrep)

**ocicl recipes:** [clgrep](https://github.com/ocicl/clgrep/blob/master/README.org)

**ocicl registry names:** `clgrep`

---


## pro-lisp-critic

**System Name:** `pro-lisp-critic`

**Purpose:** Source analysis for Common Lisp programming style.

**Upstream:** [Project source](https://github.com/gpcz/pro-lisp-critic)

**ocicl recipes:** [pro-lisp-critic](https://github.com/ocicl/pro-lisp-critic/blob/master/README.org)

**ocicl registry names:** `pro-lisp-critic`

---


## rewrite-cl

**System Name:** `rewrite-cl`

**Purpose:** Read, modify, and write Common Lisp source code while preserving whitespace, comments, and formatting.

**Why Use It:**
- **Format-Preserving**: AST retains all whitespace, comments, and original style
- **Zipper-Based Editing**: Functional navigation and editing via zippers
- **Full Roundtrip**: Parse source → modify AST → emit identical formatting for untouched code
- **Tree Traversal**: prewalk, postwalk, find, collect, transform operations
- **Multiple Parse Modes**: Parse strings, files, single forms or all forms
- **Node Construction**: Create nodes from Lisp values or explicit constructors

**Best For:** Code refactoring tools, automated code modifications, linters, formatters, source-to-source transformations.

**Note:** MIT license. Inspired by Clojure's rewrite-clj. Dependencies: cl-ppcre, alexandria.

**ocicl recipes:** [rewrite-cl](https://github.com/ocicl/rewrite-cl/blob/master/README.org)

**ocicl registry names:** `rewrite-cl`

---


## sblint

**System Name:** `sblint`

**Purpose:** A linter for Common Lisp source code using SBCL.

**Upstream:** [Project source](https://github.com/cxxxr/sblint)

**ocicl recipes:** [sblint](https://github.com/ocicl/sblint/blob/master/README.org)

**ocicl registry names:** `sblint`

---


## sel

**System Name:** `software-evolution-library`

**Purpose:** Programmatic modification and evaluation of software.

**Upstream:** [Project source](https://github.com/GrammaTech/sel)

**ocicl recipes:** [sel](https://github.com/ocicl/sel/blob/master/README.org)

**ocicl registry names:** `software-evolution-library`

---


## skiptrace

**System Name:** `skiptrace`

**Purpose:** Audits Common Lisp reader conditionals and ASDF `:if-feature` expressions, reporting impossible chains and typo-like feature names without loading or reading the audited system.

**Upstream:** [Project source](https://github.com/Michael-A-Kuykendall/skiptrace)

**ocicl recipes:** [skiptrace](https://github.com/ocicl/skiptrace/blob/main/README.org)

**ocicl registry names:** `skiptrace`

---
