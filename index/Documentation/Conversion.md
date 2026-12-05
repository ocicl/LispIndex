# Documentation: Conversion

6 libraries

---

## common-doc-plump

**System Name:** `common-doc-plump`

**Purpose:** Bidirectional conversion between Plump DOM and CommonDoc.

**Why Use It:**
- **DOM Bridge**: Convert Plump DOM trees to CommonDoc and back
- **HTML Integration**: Parse HTML into CommonDoc documents
- **VerTeX Support**: Used by VerTeX for HTML/LaTeX conversion
- **Bidirectional**: Round-trip preservation between formats
- **Plump Integration**: Leverage Plump's HTML parsing

**Best For:** HTML processing, document conversion, web scraping to documents, VerTeX integration.

**Note:** MIT License. By Fernando Borretti. Bridge between HTML parsing and document object model.

**ocicl recipes:** [common-doc-plump](https://github.com/ocicl/common-doc-plump/blob/master/README.org)

**ocicl registry names:** `common-doc-plump`

---


## pandocl

**System Name:** `pandocl`

**Purpose:** A universal document converter.

**Why Use It:**
- **Format Conversion**: Convert between document formats
- **CommonDoc**: Uses common-doc as intermediate format
- **Multiple Formats**: Scriba, ParenML, Thorn, HTML support
- **Extensible**: Add new formats via common-doc
- **Document Processing**: Parse and emit various formats
- **CommonDoc Contrib**: Additional format support
- **Vertex**: Additional format capabilities

**Best For:** Converting documentation between different markup formats in Common Lisp build systems or documentation pipelines.

**ocicl recipes:** [pandocl](https://github.com/ocicl/pandocl/blob/master/README.org)

**ocicl registry names:** `pandocl`

---


## cl-adoc

**System Name:** `cl-adoc`

**Purpose:** An AsciiDoc parser for Common Lisp.

**Why Use It:**
- **AsciiDoc Parser**: Reads an AsciiDoc file into a document tree, then renders it to HTML5 in a separate step
- **Inspectable Tree**: A program can read attributes, build a table of contents or check image paths before rendering
- **Tree Walking**: `map-nodes`, `collect-nodes` and `find-node` visit block and inline nodes
- **Spec Document**: SPEC.adoc lists supported and unsupported AsciiDoc features

**Best For:** Programs that need to parse AsciiDoc and inspect or render the result as HTML.

**Note:** Built and tested on SBCL and meant for documents you control; the project is new and interfaces may change.

**Upstream:** [Project source](https://github.com/chrismecca/cl-adoc)

**ocicl recipes:** [cl-adoc](https://github.com/ocicl/cl-adoc/blob/main/README.org)

**ocicl registry names:** `cl-adoc`

---


## cl-docx

**System Name:** `cl-docx`

**Purpose:** A library providing functions to read data from and manipulate data (such as texts or table rows or cells) inside a docx file.

**Upstream:** [Project source](https://github.com/kagetora66/cl-docx)

**ocicl recipes:** [cl-docx](https://github.com/ocicl/cl-docx/blob/main/README.org)

**ocicl registry names:** `cl-docx`

---


## pdfparse

**System Name:** `pdfparse`

**Purpose:** Port of Python's pdfminer to Lisp.

**Why Use It:**
- **pdfminer Port**: Direct port of parts of the Python library pdfminer to Common Lisp
- **Text Extraction**: `process-pdf` with the example `simple-pdf-device` dumps the PDF text to standard output
- **Device Based**: Rendering goes through a device object that you supply

**Best For:** Best for experimenting with extracting text from PDF files in Common Lisp.

**Note:** The README says it is not quite useful yet.

**Upstream:** [Project source](https://github.com/jasom/pdfparse)

**ocicl recipes:** [pdfparse](https://github.com/ocicl/pdfparse/blob/master/README.org)

---


## pdfreader

**System Name:** `pdfreader`

**Purpose:** Reading and rendering PDF files in Common Lisp.

**Why Use It:**
- **PDF Reading**: Reads and renders PDF files in Common Lisp, with the original goal of extracting text
- **Octet Reader Macros**: Reader macros `#!` and `#"` produce octets and octet vectors for parsing PDF's binary format
- **Octet Streams**: Octet file and vector streams provide a `peek-byte` style operation

**Best For:** Best for early experimentation with text extraction from PDF files.

**Note:** Very early days for the project.

**Upstream:** [Project source](https://github.com/splittist/pdfreader)

**ocicl recipes:** [pdfreader](https://github.com/ocicl/pdfreader/blob/master/README.org)

---
