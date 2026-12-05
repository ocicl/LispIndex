# Text: Markdown

7 libraries

---

## 3bmd

**System Name:** `3bmd`

**Purpose:** Convert Markdown to HTML using an esrap-based parser.

**Why Use It:**
- **Pure Lisp Solution**: No external dependencies on Markdown processors
- **Extensive Extensions**: Support for code blocks with syntax highlighting (via colorize, Pygments, or Chroma), tables, definition lists, wiki links, math markup, and smart quotes
- **GitHub-Style Fenced Code Blocks**: Use ``` delimiters with language specification for code highlighting
- **Documentation Generation**: Perfect for generating documentation from Markdown in Lisp projects
- **Static Site Generation**: Suitable for building static websites and blogs
- **Customizable**: Smart quotes, wiki links, and other features can be enabled/disabled via dynamic variables

**Best For:** Documentation generation, static site generation, and any Lisp application that needs to process Markdown without external dependencies.

**Note:** This library processes original Markdown, not CommonMark. See the library documentation if CommonMark compatibility is required.

**ocicl recipes:** [3bmd](https://github.com/ocicl/3bmd/blob/master/README.org)

**Additional ASDF systems:** `3bmd-ext-code-blocks`

**ocicl registry names:** `3bmd`, `3bmd-ext-code-blocks`

---


## commondoc-markdown

**System Name:** `commondoc-markdown`

**Purpose:** Markdown parser/renderer using CommonDoc format.

**Why Use It:**
- **Markdown to CommonDoc**: Parse Markdown to CommonDoc
- **CommonDoc to Markdown**: Render CommonDoc as Markdown
- **3BMD Wrapper**: Built on 3BMD parser
- **40ants-doc**: Used in documentation builders
- **Two-Way**: Both parsing and rendering

**Best For:** Projects using CommonDoc that need Markdown support.

**Note:** Not CommonMark compatible yet.

**ocicl recipes:** [commondoc-markdown](https://github.com/ocicl/commondoc-markdown/blob/master/README.org)

**ocicl registry names:** `commondoc-markdown`

---


## cl-markdown

**System Name:** `cl-markdown`

**Purpose:** Markdown parser and renderer for Common Lisp.

**Why Use It:**
- **Markdown Support**: Parse and render Markdown to HTML
- **Extensions**: Support for Markdown extensions
- **Multiple Outputs**: HTML, plain text output
- **Customizable**: Extensible rendering pipeline
- **MIT License**: Permissive licensing
- **Mature**: Well-tested and stable

**Best For:** Converting Markdown to HTML, documentation generation.

**Note:** Good choice for Markdown processing in Lisp applications.

**ocicl recipes:** [cl-markdown](https://github.com/ocicl/cl-markdown/blob/master/README.org)

**ocicl registry names:** `cl-markdown`

---


## markdown.cl

**System Name:** `markdown.cl`

**Purpose:** Markdown parser for Common Lisp that converts markdown to HTML.

**Why Use It:**
- **parse**: Convert markdown strings to HTML
- **parse-file**: Parse markdown files directly
- **GitHub Tables**: Supports GitHub-flavored table syntax
- **Simple Interface**: Two-function API
- **Disable Parsers**: Can disable sub-parsers

**Best For:** Markdown to HTML conversion, documentation generation, content management.

**Note:** Beta quality. May have parsing errors. Simple, no plugins yet.

**ocicl recipes:** [markdown.cl](https://github.com/ocicl/markdown.cl/blob/master/README.org)

**ocicl registry names:** `markdown.cl`

---


## cl-cmark

**System Name:** `cmark`

**Purpose:** Common Lisp bindings to libcmark, the CommonMark reference implementation.

**Why Use It:**
- **Standard Markdown**: Full CommonMark specification support
- **Tree manipulation**: Parse, transform, and traverse Markdown documents
- **Native performance**: Uses fast C library via CFFI

**Best For:** Parsing and generating Markdown content, converting between formats, and manipulating document structure.

**Note:** BSD-2-Clause license. By HiPhish. Requires libcmark library installed.

**ocicl recipes:** [cl-cmark](https://github.com/ocicl/cl-cmark/blob/master/README.org)

**ocicl registry names:** `cmark`

---


## cl-commonmark

**System Name:** `cl-commonmark`

**Purpose:** A CommonMark 0.31.2 parser and HTML renderer for Common Lisp, with an optional GFM tables extension.

**Upstream:** [Project source](https://cave.moxielogic.com/atgreen/cl-commonmark)

**ocicl recipes:** [cl-commonmark](https://github.com/ocicl/cl-commonmark/blob/main/README.org)

**ocicl registry names:** `cl-commonmark`

---


## cl-commonmark-gfm

**System Name:** `cl-commonmark-gfm`

**Purpose:** Common Lisp bindings to cmark-gfm, GitHub's Markdown parser. Renders Markdown to HTML, an HTML tree or plain text, and parses it to an AST.

**Why Use It:**
- **cmark-gfm Binding**: Binds cmark-gfm, GitHub's Markdown parser, for SBCL, CCL and ECL
- **Output Forms**: Renders to HTML, an HTML tree or plain text
- **AST**: Parses Markdown into an AST you can read and walk
- **Safe by Default**: Raw HTML becomes a comment, dangerous URLs are blanked, and size limits guard against crash-inducing documents

**Best For:** Rendering or parsing GitHub Flavored Markdown in Lisp.

**Note:** Needs exactly cmark-gfm 0.29.0.gfm.13.

**Upstream:** [Project source](https://github.com/Kiyomi-Computation-Systems/cl-commonmark-gfm/archive/refs/tags/v0.1.0.tar.gz)

**ocicl recipes:** [cl-commonmark-gfm](https://github.com/ocicl/cl-commonmark-gfm/blob/main/README.org)

**ocicl registry names:** `cl-commonmark-gfm`

---
