# Text: Pretty-Printing

8 libraries

---

## cl-wadler-pprint

**System Name:** `cl-wadler-pprint`

**Purpose:** Implementation of Philip Wadler's "A Prettier Printer" algorithm.

**Why Use It:**
- **Pretty Printing**: Intelligent pretty printing with width-awareness
- **Object Printing**: Define custom pretty printers for CLOS objects
- **Layout Algorithm**: Based on academic research
- **Width-Adaptive**: Adjusts output based on available width

**Best For:** Applications needing intelligent pretty printing of complex data structures.

**ocicl recipes:** [cl-wadler-pprint](https://github.com/ocicl/cl-wadler-pprint/blob/master/README.org)

**ocicl registry names:** `cl-wadler-pprint`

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


## utilities.print-items

**System Name:** `utilities.print-items`

**Purpose:** Composable, unreadable printing protocol for flexible print-object implementations.

**Why Use It:**
- **Composable Printing**: Mixin classes can contribute print items independently
- **Append Combination**: print-items methods use :append to build item lists
- **Constraint-Based Ordering**: (:before/:after key) to control item arrangement
- **Item Replacement**: Replace/suppress superclass items by key
- **Print-Items-Mixin**: Ready-to-use mixin with print-object implementation
- **Format Control**: format-item/format-items for custom formatting

**Best For:** Complex class hierarchies, mixin-based designs, composable object printing.

**Note:** Solves print-unreadable-object composability issues with CLOS.

**ocicl recipes:** [utilities.print-items](https://github.com/ocicl/utilities.print-items/blob/master/README.org)

**ocicl registry names:** `utilities.print-items`

---


## utilities.print-tree

**System Name:** `utilities.print-tree`

**Purpose:** Pretty-printing tree structures using ASCII or Unicode with parent-child relations.

**Why Use It:**
- **Tree Visualization**: ASCII/Unicode rendering of tree structures
- **Pretty-Printing Integration**: Works seamlessly with CL pretty-printing
- **Customizable**: print-component and print-details methods for node rendering
- **Node Details**: Optional detail printing for tree nodes
- **make-node-printer**: Combine component, details, and children functions

**Best For:** ASDF system visualization, directory trees, hierarchical data display, debugging.

**Note:** Plays nicely with CL pretty-printing.

**ocicl recipes:** [utilities.print-tree](https://github.com/ocicl/utilities.print-tree/blob/master/README.org)

**ocicl registry names:** `utilities.print-tree`

---


## inravina

**System Name:** `inravina`

**Purpose:** Portable and extensible Common Lisp pretty printer.

**Why Use It:**
- **Pretty Printing**: Alternative pretty printer implementation
- **Portable**: Works across implementations
- **Extensible**: Customize print dispatch
- **Gray Streams**: Nontrivial-gray-streams based
- **Form Printers**: Special handling for forms
- **List Printers**: Smart list printing
- **Object Printers**: Extensible object printing

**Best For:** Code formatting, custom pretty printing, portable printing.

**Note:** Licensed under MIT. Author: Tarn W. Burton. Part of S-Expressionists project.

**ocicl recipes:** [inravina](https://github.com/ocicl/inravina/blob/master/README.org)

**Additional ASDF systems:** `inravina-shim`, `inravina-native`, `inravina-extrinsic`, `inravina-examples`, `inravina-extension-intrinsic`, `inravina-extension-extrinsic`

**ocicl registry names:** `inravina`, `inravina-examples`, `inravina-extrinsic`, `inravina-native`, `inravina-shim`

---


## vivid-colors

**System Name:** `vivid-colors`

**Purpose:** Colored object printer.

**Why Use It:**
- **Colored Output**: Print objects with ANSI colors
- **Pretty Printing**: Enhanced visual output
- **ANSI Terminal**: Terminal color support
- **Customizable**: Control colors and formatting
- **CL-Colors2**: Color object integration
- **MOP Integration**: CLOS object printing
- **MIT License**: Permissive licensing

**Best For:** REPL enhancements, debugging output, or any application wanting colorful terminal output.

**ocicl recipes:** [vivid-colors](https://github.com/ocicl/vivid-colors/blob/master/README.org)

**Additional ASDF systems:** `vivid-colors.shared`, `vivid-colors.queue`, `vivid-colors.content`, `vivid-colors.stream`

**ocicl registry names:** `vivid-colors`, `vivid-colors.content`, `vivid-colors.queue`, `vivid-colors.shared`, `vivid-colors.stream`

---


## prettier-builtins

**System Name:** `prettier-builtins`

**Purpose:** A lightweight library to avoid being annoyed by the ugly lisp printer.

**Why Use It:**
- **Prettier Printing**: Changes how builtin types such as arrays and hash-tables are printed
- **Print Length Aware**: Hash-table and array output respects `*print-length*`
- **Easy Enable**: Load it and call `prettify` for the types you want

**Best For:** Best for REPL users who want more readable output for arrays and hash-tables.

**Note:** Currently only arrays and hash-tables are supported.

**Upstream:** [Project source](https://github.com/digikar99/prettier-builtins)

**ocicl recipes:** [prettier-builtins](https://github.com/ocicl/prettier-builtins/blob/master/README.org)

**ocicl registry names:** `prettier-builtins`

---


## pretty-function

**System Name:** `pretty-function`

**Purpose:** Utility for making functions and closures pprint useful information.

**Why Use It:**
- **Custom Function Printing**: Lets individual functions pprint differently when written to an output stream
- **Debugging Aid**: Intended to make code with many first-class functions and closures saner to debug
- **Graceful Fallback**: On unsupported implementations, pretty functions print like normal functions

**Best For:** Best for debugging code that passes around many closures.

**Note:** Works on ACL, CLISP, CMUCL, LispWorks, OpenMCL/MCL and SBCL; creating and garbage-collecting pretty functions has extra cost.

**Upstream:** [Project source](https://github.com/nallen05/pretty-function)

**ocicl recipes:** [pretty-function](https://github.com/ocicl/pretty-function/blob/master/README.org)

**ocicl registry names:** `pretty-function`

---
