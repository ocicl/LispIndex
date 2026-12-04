# Documentation: Utilities

5 libraries

---

## documentation-utils

**System Name:** `documentation-utils`

**Purpose:** Helper library for managing docstrings.

**Why Use It:**
- **define-docs Macro**: Centralized documentation definition
- **Type Specification**: Explicit or implicit documentation types
- **Aliases**: def* style aliases (defun, defvar, etc.)
- **Extensible**: Define custom documentation translators
- **Formatters**: Support rich markup via formatters
- **Verification**: Check that documentation is set

**Best For:** Managing documentation systematically in libraries.

**ocicl registry names:** `documentation-utils`

---


## documentation-utils-extensions

**System Name:** `documentation-utils-extensions`

**Purpose:** Extensions for documentation-utils with rich formatting.

**Why Use It:**
- **Rich Formatting**: Format docs with structured sections
- **Multiple Sections**: Syntax, arguments, examples, description, returns, etc.
- **Executable Docs**: Execute code stored in documentation
- **Documentation Aggregation**: Gather documentation with rich-aggregating-formatter
- **Documentation-Utils Integration**: Extends documentation-utils

**Best For:** API documentation, structured documentation, literate programming.

**Note:** Works on SBCL and CCL. See src/documentation.lisp for examples.

**ocicl recipes:** [documentation-utils-extensions](https://github.com/ocicl/documentation-utils-extensions/blob/master/README.org)

**ocicl registry names:** `documentation-utils-extensions`

---


## practical-cl

**System Names:** `pcl-html`, `pcl-mp3-browser`, `pcl-shoutcast`, `pcl-mp3-database`, `pcl-url-function`, `pcl-id3v2`, `pcl-binary-data`, `pcl-spam`, `pcl-pathnames`, `pcl-macro-utilities`, `pcl-simple-database`, `practical-cl`

**Purpose:** Source code for 'Practical Common Lisp' by Peter Seibel.

**Upstream:** [Project source](https://github.com/snmsts/practical-cl)

**ocicl recipes:** [practical-cl](https://github.com/ocicl/practical-cl/blob/master/README.org)

**ocicl registry names:** `pathnames`

---


## print-licenses

**System Name:** `print-licenses`

**Purpose:** Print licenses used by the given project and its dependencies.

**Upstream:** [Project source](https://github.com/vindarel/print-licenses)

**ocicl recipes:** [print-licenses](https://github.com/ocicl/print-licenses/blob/master/README.org)

**ocicl registry names:** `print-licenses`

---


## quickdocs

**System Name:** `NIL`

**Purpose:** Library Documentation Hosting for Common Lisp.

**Upstream:** [Project source](https://github.com/fukamachi/quickdocs)

**ocicl recipes:** [quickdocs](https://github.com/ocicl/quickdocs/blob/master/README.org)

---
