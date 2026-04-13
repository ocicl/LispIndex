# Development: Code-Analysis

3 libraries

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

---

