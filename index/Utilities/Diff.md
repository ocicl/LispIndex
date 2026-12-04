# Utilities: Diff

7 libraries

---

## cl-difflib

**System Name:** `cl-difflib`

**Purpose:** Compute differences between sequence pairs - port of Python's difflib.

**Why Use It:**
- **Unified Diffs**: unified-diff for standard diff output
- **Context Diffs**: context-diff for context-based diffs
- **Sequence Generic**: Works on any sequence (lists, vectors, strings)
- **Similarity Measures**: get-close-matches for fuzzy matching
- **Low-Level Building Blocks**: sequence-matcher, get-opcodes for custom processing
- **Ratcliff-Obershelp**: "Gestalt pattern matching" algorithm (fancier than R-O)
- **Human-Friendly**: Matches "look right" to people

**Best For:** Diff generation, version control tools, similarity detection, fuzzy string matching.

**Note:** MIT license. Transcription of Python difflib. Portable CL. Available via ASDF-INSTALL.

**ocicl recipes:** [cl-difflib](https://github.com/ocicl/cl-difflib/blob/master/README.org)

**ocicl registry names:** `cl-difflib`

---


## cl-html-diff

**System Name:** `cl-html-diff`

**Purpose:** Generate human-readable diffs of HTML documents using HTML.

**Why Use It:**
- **HTML Diffs**: Compare HTML documents visually
- **Human Readable**: Output designed for humans
- **CL-DIFFLIB**: Built on difflib algorithm
- **Web-Friendly**: HTML output format

**Best For:** Document comparison, web content versioning, change tracking.

**Note:** MIT license by John Wiseman. Depends on cl-difflib.

**ocicl recipes:** [cl-html-diff](https://github.com/ocicl/cl-html-diff/blob/master/README.org)

**ocicl registry names:** `cl-html-diff`

---


## clos-diff

**System Name:** `clos-diff`

**Purpose:** Create and apply diffs of CLOS objects in compact representation.

**Why Use It:**
- **Object Diffs**: Track changes between CLOS object states
- **Compact Storage**: Efficient representation using minimal space
- **Recursive**: Handle infinite layers of nested objects
- **Apply/Create**: Both diff creation and application
- **Customizable Test**: Configurable equality test function
- **MOP Integration**: Uses closer-mop for introspection

**Best For:** Object versioning, change tracking, undo/redo systems, state synchronization.

**Note:** GPL License. Minimal dependencies (closer-mop only).

**ocicl recipes:** [clos-diff](https://github.com/ocicl/clos-diff/blob/master/README.org)

**ocicl registry names:** `clos-diff`

---


## diff

**System Name:** `diff`

**Purpose:** Diff and patch algorithms for text and binary data.

**Why Use It:**
- **Text Diff**: Compute differences between text sequences
- **Patch Support**: Apply patches to data
- **VDelta**: Variable-length delta encoding
- **SVNDiff**: Subversion diff format support
- **Gray Streams**: Stream-based diff operations

**Best For:** Version control, file comparison, patch generation, delta compression.

**Note:** By Nathan Froyd. Implements diff, patch, vdelta, and svndiff algorithms.

**ocicl recipes:** [diff](https://github.com/ocicl/diff/blob/master/README.org)

**ocicl registry names:** `diff`

---


## monkeylib-prose-diff

**System Name:** `com.gigamonkeys.prose-diff`

**Purpose:** Diff tool for prose text with HTML output.

**Why Use It:**
- **Prose Diffing**: Specialized diffing for natural language text
- **Longest Common Subsequence**: LCS algorithm implementation
- **Tokenization**: Smart tokenization for prose text
- **HTML Output**: Generate HTML diff visualizations
- **Text Utilities**: Utilities for text comparison

**Best For:** Document comparison, prose version control, change visualization.

**Note:** Peter Seibel's prose diff tool. Uses cl-ppcre and markup libraries.

**ocicl recipes:** [monkeylib-prose-diff](https://github.com/ocicl/monkeylib-prose-diff/blob/master/README.org)

**ocicl registry names:** `com.gigamonkeys.prose-diff`

---


## vivid-diff

**System Name:** `vivid-diff`

**Purpose:** Colored object diff viewer.

**Why Use It:**
- **Visual Diff**: Show differences with colors
- **Object Comparison**: Compare Lisp objects visually
- **Vivid-Colors**: Built on vivid-colors framework
- **REPL Tool**: Enhanced REPL experience
- **Debugging**: Visual debugging aid
- **MIT License**: Permissive licensing

**Best For:** Testing frameworks, REPL tools, or debugging utilities that need to display object differences.

**ocicl recipes:** [vivid-diff](https://github.com/ocicl/vivid-diff/blob/master/README.org)

**ocicl registry names:** `vivid-diff`

---


## diff-match-patch

**System Name:** `diff-match-patch`

**Purpose:** A Common Lisp port of Neil Fraser's library of the same name.

**Why Use It:**
- **Diff**: Compares two sequences and returns edit operations using Myers 1986 algorithm
- **Fuzzy Match**: Bitap-based search finds approximate matches near a given position
- **Patch**: Creates contextual hunks from a diff and applies them to a third sequence, even when it only fuzzily matches
- **Any Sequences**: Works on sequences of Lisp objects, in particular strings

**Best For:** Synchronizing text or other sequences through diff, fuzzy match and patch operations.

**Note:** A port of Neil Fraser's Diff, Match and Patch library.

**Upstream:** [Project source](https://github.com/agrostis/diff-match-patch)

**ocicl recipes:** [diff-match-patch](https://github.com/ocicl/diff-match-patch/blob/master/README.org)

---
