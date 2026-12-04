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

**Upstream:** [Project source](https://github.com/jasom/pdfparse)

**ocicl recipes:** [pdfparse](https://github.com/ocicl/pdfparse/blob/master/README.org)

---


## pdfreader

**System Name:** `pdfreader`

**Purpose:** Reading and rendering PDF files in Common Lisp.

**Upstream:** [Project source](https://github.com/splittist/pdfreader)

**ocicl recipes:** [pdfreader](https://github.com/ocicl/pdfreader/blob/master/README.org)

---
