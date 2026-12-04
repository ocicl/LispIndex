# System: Printing

3 libraries

---

## incless

**System Name:** `incless`

**Purpose:** Portable and extensible Common Lisp printer implementation.

**Why Use It:**
- **Portable Printer**: Works on ABCL, Clasp, ECL, SBCL
- **print-object**: Implements print-object for standard classes
- **Extrinsic**: Interface via incless-extrinsic package
- **Stack Integration**: Works with Inravina (pretty printer) and Invistra (format)
- **Extensible**: Add custom print-object methods
- **Gray Streams**: Uses nontrivial-gray-streams

**Best For:** Alternative printer implementations, SICL project, portable printing.

**Note:** Part of the s-expressionists project. Doesn't implement format or pretty printing alone.

**ocicl recipes:** [incless](https://github.com/ocicl/incless/blob/master/README.org)

**Additional ASDF systems:** `incless-native`, `incless-extrinsic`, `incless-extension-intrinsic`, `incless-extension-extrinsic`

**ocicl registry names:** `incless`, `incless-extrinsic`, `incless-native`

---


## prettier-builtins

**System Name:** `prettier-builtins`

**Purpose:** A lightweight library to avoid being annoyed by the ugly lisp printer.

**Upstream:** [Project source](https://github.com/digikar99/prettier-builtins)

**ocicl recipes:** [prettier-builtins](https://github.com/ocicl/prettier-builtins/blob/master/README.org)

**ocicl registry names:** `prettier-builtins`

---


## pretty-function

**System Name:** `pretty-function`

**Purpose:** Utility for making functions and closures pprint useful information.

**Upstream:** [Project source](https://github.com/nallen05/pretty-function)

**ocicl recipes:** [pretty-function](https://github.com/ocicl/pretty-function/blob/master/README.org)

**ocicl registry names:** `pretty-function`

---
