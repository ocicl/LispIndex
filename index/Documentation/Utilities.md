# Documentation: Utilities

7 libraries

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


## multilang-documentation

**System Name:** `multilang-documentation`

**Purpose:** Multi-language documentation support.

**Why Use It:**
- **Moved to Codeberg**: Project relocated in August 2025
- **By Shinmera**: Check https://shinmera.com/projects/multilang-documentation

**Best For:** Internationalized documentation.

**Note:** This repository no longer receives updates. Use Codeberg instead.

**ocicl recipes:** [multilang-documentation](https://github.com/ocicl/multilang-documentation/blob/master/README.org)

**ocicl registry names:** `multilang-documentation`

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


## thorn

**System Name:** `thorn`

**Purpose:** A CommonDoc extension for entering special characters.

**Why Use It:**
- **Special Characters**: Easy special character entry
- **CommonDoc**: Extends CommonDoc format
- **Character Entities**: Named character references
- **Documentation**: Enhanced documentation support
- **MIT License**: Permissive license

**Best For:** CommonDoc-based documentation systems needing convenient special character and entity support.

**ocicl recipes:** [thorn](https://github.com/ocicl/thorn/blob/master/README.org)

**ocicl registry names:** `thorn`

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

**Why Use It:**
- **License Report**: Prints the licenses of a project and its dependencies
- **Group By License**: `:group-by-license t` groups systems under each license
- **Unspecified Flagged**: Systems with no license in their ASDF definition are listed as `Unspecified`

**Best For:** Best for auditing the licenses of a project's dependency tree.

**Note:** The project must be quickloaded, so consider using a separate Lisp image.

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
