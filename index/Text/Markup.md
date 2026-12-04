# Text: Markup

7 libraries

---

## cl-docutils

**System Name:** `docutils`

**Purpose:** Document utilities and reStructuredText parser for Common Lisp.

**Why Use It:**
- **reST Support**: Parse and process reStructuredText markup language
- **Multiple Outputs**: Writers for HTML and LaTeX output formats
- **Extensible**: Modular architecture with transforms, directives, and roles

**Best For:** Building documentation systems, parsing reStructuredText documents, generating documentation from markup.

**Note:** GPL v3 license by Dr. John A.R. Williams.

**ocicl recipes:** [cl-docutils](https://github.com/ocicl/cl-docutils/blob/master/README.org)

**ocicl registry names:** `docutils`

---


## cl-markless

**System Name:** `cl-markless`

**Purpose:** Implementation of Markless lightweight markup language standard v1.0.

**Why Use It:**
- **Extensible Markup**: Clean, readable markup syntax
- **Multiple Output Formats**: Compile to HTML, debug, and custom formats via output translators
- **Customizable Directives**: Add custom block/inline directives, instructions, embed types
- **Parser Control**: Fine control over parsing behavior and extensions
- **GitHub Actions Integration**: Can compile Markless in CI/CD workflows
- **Documentation System**: Ideal for project documentation

**Best For:** Documentation generation, static site generation, technical writing.

**Note:** Requires LF (Unix-style) line endings.

**ocicl recipes:** [cl-markless](https://github.com/ocicl/cl-markless/blob/master/README.org)

**Additional ASDF systems:** `cl-markless-standalone`, `cl-markless-latex`, `cl-markless-markdown`, `cl-markless-epub`, `cl-markless-plump`

**ocicl registry names:** `cl-markless`, `cl-markless-epub`, `cl-markless-latex`, `cl-markless-markdown`, `cl-markless-plump`, `cl-markless-standalone`

---


## cl-scribble-subset-parser

**System Name:** `cl-scribble-subset-parser`

**Purpose:** Parser for a subset of the Scribble Documentation Language.

**Why Use It:**
- **Scribble Support**: Parse Racket's Scribble documentation format
- **Documentation Integration**: Extract documentation from Scribble files
- **Subset Implementation**: Focused on commonly-used Scribble features
- **Common Lisp Native**: Pure Common Lisp implementation

**Best For:** Documentation parsing, Racket interoperability, cross-language documentation.

**Note:** AGPL 3.0 or later. REUSE compliant. Funded by EU ERDF/INTERFACER Project.

**ocicl recipes:** [cl-scribble-subset-parser](https://github.com/ocicl/cl-scribble-subset-parser/blob/master/README.org)

**ocicl registry names:** `cl-scribble-subset-parser`

---


## parenml

**System Name:** `parenml`

**Purpose:** S-expression based markup language (SML) for CommonDoc.

**Why Use It:**
- **S-Expression Markup**: Write documents using Lisp syntax
- **CommonDoc Backend**: Converts to CommonDoc document model
- **Plump Integration**: HTML parsing via plump
- **Parser/Emitter**: Both parse SML and emit to formats
- **Esrap Parser**: PEG-based parsing with esrap

**Best For:** Document generation, Lisp-based markup, CommonDoc workflows, programmatic documents.

**Note:** MIT by Fernando Borretti. Version 0.1. Depends on plump, common-doc-plump, esrap.

**ocicl recipes:** [parenml](https://github.com/ocicl/parenml/blob/master/README.org)

**ocicl registry names:** `parenml`

---


## cl-org-mode

**System Name:** `cl-org-mode`

**Purpose:** Parser for Org-mode files.

**Why Use It:**
- **Org Format**: Parse and process Emacs Org-mode documents
- **Protocol-Based**: Extensible protocol for handling Org elements
- **MOP Integration**: Uses closer-mop for advanced object-oriented features
- **Alexandria Utilities**: Built on solid utility foundation

**Best For:** Processing Org-mode files and integrating with Emacs-based workflows.

**Note:** No explicit license information in .asd file.

**ocicl recipes:** [cl-org-mode](https://github.com/ocicl/cl-org-mode/blob/master/README.org)

**ocicl registry names:** `cl-org-mode`

---


## monkeylib-markup

**System Name:** `com.gigamonkeys.markup`

**Purpose:** Library for parsing Markup-formatted text.

**Why Use It:**
- **Markup Parser**: Parse custom markup format
- **Text Processing**: Process structured text documents
- **Regular Expressions**: Uses cl-ppcre for parsing
- **Utilities Integration**: Uses com.gigamonkeys.utilities
- **Pathname Handling**: Integrated pathname utilities

**Best For:** Projects needing to parse and process Peter Seibel's Markup text format.

**ocicl recipes:** [monkeylib-markup](https://github.com/ocicl/monkeylib-markup/blob/master/README.org)

**ocicl registry names:** `com.gigamonkeys.markup`

---


## vertex

**System Name:** `vertex`

**Purpose:** A markup language with TeX syntax.

**Why Use It:**
- **TeX Syntax**: Familiar TeX-like markup
- **CommonDoc**: Uses CommonDoc document model
- **Plump Integration**: HTML parsing with Plump
- **Document Processing**: Parse and emit documents
- **Extensible**: Build on CommonDoc infrastructure
- **MIT License**: Permissive licensing

**Best For:** Documentation systems that want TeX-like syntax with CommonDoc's document model.

**ocicl recipes:** [vertex](https://github.com/ocicl/vertex/blob/master/README.org)

**ocicl registry names:** `vertex`

---
