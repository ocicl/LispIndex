# Web: HTML-Parsing

14 libraries

---

## cl-html-parse

**System Name:** `cl-html-parse`

**Purpose:** HTML parser (port of Franz's phtml parser).

**Why Use It:**
- **HTML Parsing**: Parse HTML into S-expressions
- **Simple**: Straightforward HTML to Lisp data conversion
- **S-expression Output**: Returns nested lists representing HTML structure

**Best For:** Simple HTML parsing when you don't need full HTML5 compliance.

**Note:** Unmaintained. Consider cl-html5-parser for HTML5.

**ocicl recipes:** [cl-html-parse](https://github.com/ocicl/cl-html-parse/blob/master/README.org)

**ocicl registry names:** `cl-html-parse`

---


## cl-html5-parser

**System Name:** `html5-parser`

**Purpose:** HTML5 parser for Common Lisp (port of Python's html5lib).

**Why Use It:**
- **HTML5 Compliant**: Follows HTML5 parsing specification
- **Test Suite**: Passes all relevant html5lib tests
- **DOM Independence**: Not tied to specific DOM implementation
- **Encoding Detection**: Supports encoding detection from streams
- **Strict Mode**: Optional strict parsing mode

**Best For:** Parsing modern HTML5 documents correctly and robustly.

**Note:** Works best with SBCL or ECL.

**ocicl recipes:** [cl-html5-parser](https://github.com/ocicl/cl-html5-parser/blob/master/README.org)

**Additional ASDF systems:** `cl-html5-parser`

**ocicl registry names:** `cl-html5-parser`

---


## css-selectors

**System Name:** `css-selectors`

**Purpose:** jQuery-style DOM query language for XML/HTML.

**Why Use It:**
- **CSS Selectors**: Use CSS selector syntax to query DOM
- **Multiple Backends**: Works with CXML, CXML-STP, cl-html5-parser
- **jQuery-like**: Familiar API for web developers
- **Compile-Time**: CSS selectors compiled at compile-time when constant
- **Simple API**: Main `query` function

**Best For:** Parsing/querying HTML/XML documents with CSS selectors.

**ocicl recipes:** [css-selectors](https://github.com/ocicl/css-selectors/blob/master/README.org)

**ocicl registry names:** `css-selectors`

---


## html-entities

**System Name:** `html-entities`

**Purpose:** Encode and decode HTML/SGML entities.

**Why Use It:**
- **Encoding**: Convert special chars to HTML entities
- **Decoding**: Convert entities back to characters
- **Named Entities**: Use entity names when possible
- **Hexadecimal**: Optional hex encoding
- **Regex Control**: Control which chars to encode
- **SGML Mode**: Support SGML entity mappings
- **cl-ppcre Based**: Uses cl-ppcre for parsing

**Best For:** HTML entity encoding/decoding.

**Note:** Originally by Aaron Sokoloski.

**ocicl recipes:** [html-entities](https://github.com/ocicl/html-entities/blob/master/README.org)

**ocicl registry names:** `html-entities`

---


## lquery

**System Name:** `lquery`

**Purpose:** jQuery-like DOM manipulation library.

**Why Use It:**
- **jQuery-Style**: Familiar API for web developers
- **DOM Manipulation**: Query and modify HTML/XML documents
- **CSS Selectors**: Use CSS selectors to find elements
- **Traversal**: Navigate DOM trees

**Best For:** HTML/XML parsing and manipulation.

**Note:** Repository moved to Codeberg.

**ocicl recipes:** [lquery](https://github.com/ocicl/lquery/blob/master/README.org)

**ocicl registry names:** `lquery`

---


## plump

**System Name:** `plump`

**Purpose:** Lenient HTML/XML parser.

**Why Use It:**
- **Lenient**: Parses even malformed HTML
- **Fast**: Optimized for speed
- **By Shinmera**: Quality Shirakumo library
- **DOM-like**: Tree structure for parsed documents
- **Serialization**: Can serialize back to HTML/XML

**Best For:** Parsing real-world HTML (not just well-formed XML).

**Note:** Repository moved to Codeberg. Better than strict parsers for web scraping.

**ocicl recipes:** [plump](https://github.com/ocicl/plump/blob/master/README.org)

**Additional ASDF systems:** `plump-dom`, `plump-lexer`, `plump-parser`

**ocicl registry names:** `plump`, `plump-dom`, `plump-lexer`, `plump-parser`

---


## closure-html

**System Name:** `closure-html`

**Purpose:** HTML parser written in Common Lisp (from Closure browser).

**Why Use It:**
- **Lenient Parsing**: Handles malformed HTML gracefully
- **DOM Interface**: Provides DOM-like tree structure
- **Browser-grade**: Originally from Closure web browser
- **Integration**: Works with Closure XML
- **MIT License**: Permissive licensing
- **Well-tested**: Battle-tested in browser environment
- **Robust**: Handles real-world HTML

**Best For:** Parsing HTML from web pages, web scraping.

**Note:** More lenient than strict XML parsers for HTML content.

**ocicl recipes:** [closure-html](https://github.com/ocicl/closure-html/blob/master/README.org)

**ocicl registry names:** `closure-html`

---


## cl-htmlprag

**System Name:** `cl-htmlprag`

**Purpose:** Pragmatic HTML parser and generator.

**Why Use It:**
- **Permissive Parsing**: Handle real-world messy HTML
- **S-expressions**: Convert HTML to/from S-expressions
- **Practical**: Focused on practical HTML processing

**Best For:** Web scraping, HTML manipulation, quick HTML parsing.

**Note:** Pragmatic approach to HTML parsing.

**ocicl recipes:** [cl-htmlprag](https://github.com/ocicl/cl-htmlprag/blob/master/README.org)

**ocicl registry names:** `cl-htmlprag`

---


## common-html

**System Name:** `common-html`

**Purpose:** HTML parser and emitter for CommonDoc documents.

**Why Use It:**
- **HTML Output**: Emit CommonDoc as clean HTML
- **Metadata Attributes**: Add HTML attributes via node metadata (html:class, etc.)
- **Multi-File Emission**: Split documents into multiple HTML files by section
- **Depth Control**: Configure section depth for file splitting
- **Parser/Emitter**: Both parse HTML to CommonDoc and emit back

**Best For:** Documentation generation, static site generation, multi-page documentation, HTML publishing.

**Note:** MIT License. By Fernando Borretti. Texinfo/Sphinx-style multi-file output. Slug-based filenames.

**ocicl recipes:** [common-html](https://github.com/ocicl/common-html/blob/master/README.org)

**ocicl registry names:** `common-html`

---


## CLSS

**System Name:** `clss`

**Purpose:** CSS-like selector engine for DOM tree searching using CSS selectors.

**Why Use It:**
- **CSS Selectors**: Query DOM trees using familiar CSS syntax
- **DOM Traversal**: Fast searching and filtering of HTML/XML documents
- **Plump Integration**: Works with Plump DOM library
- **Pseudo-Selectors**: Supports CSS pseudo-selectors for complex queries

**Best For:** Web scraping, HTML parsing, DOM manipulation, testing web output.

**Note:** zlib license. By Shinmera. Part of the Shirakumo ecosystem.

**ocicl recipes:** [CLSS](https://github.com/ocicl/CLSS/blob/master/README.org)

**ocicl registry names:** `clss`

---


## cl-tidy

**System Name:** `cl-tidy`

**Purpose:** FFI bindings to HTML Tidy for HTML validation and cleanup.

**Why Use It:**
- **HTML Cleanup**: Fix malformed HTML automatically
- **Validation**: Check HTML for errors
- **HTML Tidy**: Leverage battle-tested HTML Tidy library
- **CFFI**: Foreign function interface to libtidy

**Best For:** HTML processing, web scraping, HTML validation, markup cleanup.

**Note:** MIT License. Wraps the standard HTML Tidy library for HTML cleaning.

**ocicl recipes:** [cl-tidy](https://github.com/ocicl/cl-tidy/blob/master/README.org)

**ocicl registry names:** `cl-tidy`

---


## plump-sexp

**System Name:** `plump-sexp`

**Purpose:** Turning SEXPs into a Plump DOM and back.

**Why Use It:**
- **S-Expression DOM**: Convert between Plump DOM trees and S-expressions
- **Bidirectional**: Parse SEXPs to DOM and serialize DOM back to SEXPs
- **Plump Integration**: Works seamlessly with the Plump HTML/XML parser
- **Simple API**: Straightforward conversion functions
- **Programmatic Manipulation**: Easier to work with HTML/XML using Lisp data structures
- **Zlib License**: Permissive licensing

**Best For:** Projects that need to manipulate HTML/XML documents using S-expressions, or generate DOM structures from Lisp code.

**ocicl recipes:** [plump-sexp](https://github.com/ocicl/plump-sexp/blob/master/README.org)

**ocicl registry names:** `plump-sexp`

---


## plump-tex

**System Name:** `plump-tex`

**Purpose:** Rudimentary parser turning TeX-like syntax into a Plump DOM.

**Why Use It:**
- **TeX Syntax**: Parse TeX-like markup into structured DOM
- **Plump Integration**: Produces standard Plump DOM nodes
- **Simple Markup**: Alternative to HTML/XML for document markup
- **Command Support**: Handles TeX-style commands and environments
- **Regex-based**: Uses cl-ppcre for pattern matching
- **Zlib License**: Open source and permissive

**Best For:** Applications that need to parse TeX-like syntax or want a simpler markup alternative that integrates with Plump-based HTML/XML processing.

**ocicl recipes:** [plump-tex](https://github.com/ocicl/plump-tex/blob/master/README.org)

**ocicl registry names:** `plump-tex`

---


## pludeck

**System Name:** `pludeck`

**Purpose:** Practically Lenient and Unimpressive DOM Element Construction Kit.

**Why Use It:**
- **Plump DOM Builder**: Friendly interface for creating a Plump DOM
- **Macro Names**: Exported macros all start with `<`, with element-like names such as `<?xml` and `<!--`
- **Nested Syntax**: Documents are written as nested `<>` forms with attributes and text content
- **Small Dependencies**: Depends only on Plump

**Best For:** Best for building XML or HTML documents as Plump DOM trees in Lisp code.

**Upstream:** [Project source](https://github.com/jorams/pludeck)

**ocicl recipes:** [pludeck](https://github.com/ocicl/pludeck/blob/master/README.org)

**ocicl registry names:** `pludeck`

---
