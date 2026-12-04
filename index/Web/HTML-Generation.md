# Web: HTML-Generation

20 libraries

---

## cl-who

**System Name:** `cl-who`

**Purpose:** DSL for generating HTML in Lisp.

**Why Use It:**
- **S-expression HTML**: Write HTML with Lisp syntax
- **Compile-Time**: Efficient compile-time generation
- **Readable**: Clean, readable HTML output
- **Widely Used**: Classic HTML generation library
- **No Dependencies**: Standalone library

**Best For:** Generating HTML with Lisp syntax.

**Note:** Classic library, predates many modern template systems.

**ocicl recipes:** [cl-who](https://github.com/ocicl/cl-who/blob/master/README.org)

**ocicl registry names:** `cl-who`

---


## spinneret

**System Name:** `spinneret`

**Purpose:** Modern HTML5 generation library.

**Why Use It:**
- **HTML5**: Targets HTML5 specifically
- **Pretty Output**: Idiomatic, readable HTML following HTML5 style
- **Composable**: Easy to refactor into functions/macros
- **UTF-8**: Assumes UTF-8 encoding
- **Parenscript Support**: Same semantics in Lisp and Parenscript
- **Validation**: Optional HTML validation
- **Markdown**: Can interpret markdown
- **Modern**: Better than CL-WHO for modern HTML

**Best For:** Modern HTML5 generation with clean output.

**Note:** Aggressive interpretation of HTML syntax.

**ocicl recipes:** [spinneret](https://github.com/ocicl/spinneret/blob/master/README.org)

**ocicl registry names:** `spinneret`

---


## flute

**System Name:** `flute`

**Purpose:** Beautiful, easily composable HTML5 generation library.

**Why Use It:**
- **Simple Syntax**: Minimalistic, intuitive API
- **Composable**: Define reusable components (React-like)
- **Pretty Print**: Debug-friendly HTML output in REPL
- **Modern**: HTML5 focused
- **Flexible Attributes**: Inline, alist, plist, or attrs object
- **Nested Elements**: Natural Lisp syntax
- **No Templates**: Pure Lisp DSL

**Best For:** Web development, HTML generation, server-side rendering.

**Note:** Modern alternative to CL-WHO with composable components.

**ocicl recipes:** [flute](https://github.com/ocicl/flute/blob/master/README.org)

**ocicl registry names:** `flute`

---


## markup

**System Name:** `markup`

**Purpose:** Write HTML directly inside Common Lisp code with familiar HTML syntax.

**Why Use It:**
- **HTML-Like Syntax**: Write `<h1>hello</h1>` directly in Lisp code
- **Copy-Paste Friendly**: Paste HTML snippets from web without transformation
- **Reader Macro**: Integrates via reader macro system
- **Lisp Escaping**: `,()` and `,@()` to embed Lisp expressions
- **Custom Tags**: deftag for reusable HTML components
- **Production Ready**: Used on Screenshotbot and other sites

**Best For:** Web development, template generation, HTML-heavy applications.

**Note:** Alternative to CL-WHO. Similar to JSX/XHP. Focuses on developer productivity.

**ocicl recipes:** [markup](https://github.com/ocicl/markup/blob/master/README.org)

**ocicl registry names:** `markup`

---


## cl-durian

**System Name:** `cl-durian`

**Purpose:** Generate HTML from simple list structures.

**Why Use It:**
- **S-expression HTML**: Write HTML as Lisp lists
- **Attributes**: Easy attribute specification
- **Interpolation**: Use backtick for variable interpolation
- **Raw Output**: Support for unescaped content

**Best For:** Web development, HTML generation, templating.

**Note:** Simple and lightweight HTML generation.

**ocicl recipes:** [cl-durian](https://github.com/ocicl/cl-durian/blob/master/README.org)

**ocicl registry names:** `cl-durian`

---


## cl-jsx

**System Name:** `cl-jsx`

**Purpose:** JSX syntax support for Common Lisp with CL-WHO backend.

**Why Use It:**
- **JSX Syntax**: Write HTML with #<tag></tag> syntax
- **CL-WHO Backend**: Renders using CL-WHO
- **Embedded Lisp**: Use {} for Lisp expressions in JSX
- **Reader Macro**: Enable with jsx:enable-jsx-syntax

**Best For:** Web templating, HTML generation, JSX-style markup in Lisp.

**Note:** MIT licensed. Experimental JSX implementation for Common Lisp.

**ocicl recipes:** [cl-jsx](https://github.com/ocicl/cl-jsx/blob/master/README.org)

**ocicl registry names:** `cl-jsx`

---


## cl-markup

**System Name:** `cl-markup`

**Purpose:** Modern markup generation library for Common Lisp.

**Why Use It:**
- **Fast Code Generation**: Compiles to efficient write-string sequences
- **Multiple Formats**: HTML, XHTML, HTML5, XML with proper DOCTYPE output
- **Safety**: Automatic HTML escaping (configurable)
- **Stream Output**: Direct output to streams for efficiency
- **Reader Macro**: Optional #M reader macro for cleaner syntax
- **Compile-Time Optimization**: Markup expanded at compile time for performance

**Best For:** Web applications, HTML generation, template systems, server-side rendering.

**Note:** Licensed under LLGPL.

**ocicl recipes:** [cl-markup](https://github.com/ocicl/cl-markup/blob/master/README.org)

**ocicl registry names:** `cl-markup`

---


## hiccl

**System Name:** `hiccl`

**Purpose:** HTML generator using S-expressions with JSX-style syntax for class and ID shorthand.

**Why Use It:**
- **Function-Based Rendering**: Simple render function (not macros) for composing HTML from S-expressions
- **XSS Protection**: Automatic string sanitization for security
- **Raw HTML Support**: Symbol literals for embedding unescaped HTML when needed
- **JSX-Style Shortcuts**: :div.class#id.class2 shorthand notation
- **Generic Function Extensibility**: Easy to extend with custom generic methods
- **Stream or String Output**: Render to streams or return strings

**Best For:** HTML generation, server-side rendering, template alternatives, programmatic HTML.

**Note:** Inspired by Spinneret but with function-based approach. MIT license.

**ocicl recipes:** [hiccl](https://github.com/ocicl/hiccl/blob/master/README.org)

**ocicl registry names:** `hiccl`

---


## horse-html

**System Name:** `horse-html`

**Purpose:** ParenScript extension to generate DOM elements (not HTML strings) for client-side JavaScript.

**Why Use It:**
- **DOM Elements Not Strings**: Returns DocumentFragment with real DOM elements instead of HTML strings
- **No innerHTML**: Avoids deprecated innerHTML API
- **Event Listeners**: Attach event handlers directly during element definition (like React/JSX)
- **Closures Preserved**: State and callbacks work naturally without string conversion
- **Modern Approach**: Uses createElement and appendChild for proper DOM manipulation
- **Function Composition**: Elements returned from functions are automatically integrated

**Best For:** ParenScript web apps, client-side DOM generation, React-like component patterns without frameworks.

**Note:** Replacement for WHO-PS-HTML. MIT license.

**ocicl recipes:** [horse-html](https://github.com/ocicl/horse-html/blob/master/README.org)

**ocicl registry names:** `horse-html`

---


## hsx

**System Name:** `hsx`

**Purpose:** Hypertext S-expression - JSX-inspired HTML generation library with components and props.

**Why Use It:**
- **JSX-Like Syntax**: Familiar React-style component model using native Lisp syntax
- **Component System**: Define reusable components with create-element generic function
- **Props and Children**: Consistent API for attributes and nested content
- **Macro Transformation**: hsx macro transforms S-expressions to create-element calls
- **Function Components**: Components are just functions returning HTML structures
- **Modern Approach**: Follows React patterns for server-side rendering

**Best For:** Server-side React-style rendering, component-based HTML, JSX patterns in Common Lisp.

**Note:** Beta software - API may change. See release notes. MIT license.

**ocicl recipes:** [hsx](https://github.com/ocicl/hsx/blob/master/README.org)

**ocicl registry names:** `hsx`, `piccolo`

---


## html-encode

**System Name:** `html-encode`

**Purpose:** Library for encoding text in HTML entity encoding and other web-safe encodings.

**Why Use It:**
- **XSS Prevention**: Encode user input to prevent cross-site scripting attacks
- **HTML Entities**: Convert special characters to HTML entities (&lt; &gt; &amp; etc.)
- **Web-Safe Encoding**: Multiple encoding schemes for different contexts
- **Simple API**: Straightforward encoding functions

**Best For:** Web security, HTML generation, user input sanitization, template engines.

**Note:** MIT license.

**ocicl recipes:** [html-encode](https://github.com/ocicl/html-encode/blob/master/README.org)

**ocicl registry names:** `html-encode`

---


## lsx

**System Name:** `lsx`

**Purpose:** Embeddable HTML templating engine with JSX-like syntax.

**Why Use It:**
- **JSX-Like Syntax**: Familiar syntax for React developers
- **Type-Safe**: Compile-time template validation
- **Embeddable**: Mix HTML templates in Lisp code

**Best For:** Web templating, HTML generation, modern web apps.

**Note:** By Eitaro Fukamachi. BSD 2-Clause license.

**ocicl recipes:** [lsx](https://github.com/ocicl/lsx/blob/master/README.org)

**ocicl registry names:** `lsx`

---


## macro-html

**System Name:** `macro-html`

**Purpose:** Fast HTML generation library using macros.

**Why Use It:**
- **Macro-Based**: Each tag expands to optimized code
- **Fast**: Compile-time generation for performance
- **DSL for Attributes**: Clean syntax for element attributes
- **Cacheable**: Generated code can be cached

**Best For:** High-performance web apps, server-side rendering, HTML generation.

**Note:** By Max Rottenkolber. GNU AGPL license.

**ocicl recipes:** [macro-html](https://github.com/ocicl/macro-html/blob/master/README.org)

**ocicl registry names:** `macro-html`

---


## monkeylib-html

**System Name:** `monkeylib-html`

**Purpose:** HTML generation library with S-expression syntax.

**Why Use It:**
- **HTML Generation**: Generate HTML from S-expressions
- **XML Support**: Also handles XML generation
- **String Escaping**: Proper HTML/XML string escaping
- **Macro Utilities**: Convenient macros for markup generation
- **Testing**: Includes test framework integration

**Best For:** Web applications, HTML templating, dynamic HTML generation.

**Note:** BSD License by Peter Seibel. Part of monkeylib ecosystem.

**ocicl recipes:** [monkeylib-html](https://github.com/ocicl/monkeylib-html/blob/master/README.org)

**ocicl registry names:** `monkeylib-html`

---


## monkeylib-markup-html

**System Name:** `monkeylib-markup-html`

**Purpose:** Library for generating HTML from Markup formatted text.

**Why Use It:**
- **HTML Generation**: Convert Markup to HTML
- **Footnotes**: Automatic footnote handling
- **Tag Extensions**: Handy tag utilities
- **HTML Integration**: Uses monkeylib-html for output
- **Markup Parser**: Built on com.gigamonkeys.markup

**Best For:** Converting Markup-formatted text documents to HTML for web publishing.

**ocicl recipes:** [monkeylib-markup-html](https://github.com/ocicl/monkeylib-markup-html/blob/master/README.org)

**ocicl registry names:** `monkeylib-markup-html`

---


## semantic-spinneret

**System Name:** `semantic-spinneret`

**Purpose:** A set of Semantic UI components for use with Spinneret.

**Why Use It:**
- **Semantic UI**: Pre-built Semantic UI component library
- **Spinneret Integration**: Works with Spinneret HTML generation
- **Component Library**: Ready-to-use UI components
- **HTML Generation**: Programmatic HTML with semantic structure
- **MIT License**: Permissive licensing

**Best For:** Web applications using Spinneret that want to leverage Semantic UI components for consistent, attractive interfaces.

**ocicl recipes:** [semantic-spinneret](https://github.com/ocicl/semantic-spinneret/blob/master/README.org)

**ocicl registry names:** `semantic-spinneret`

---


## print-html

**System Name:** `print-html`

**Purpose:** Utilities for emitting HTML from Common Lisp.

**Why Use It:**
- **HTML As Data**: Transforms symbolic expressions into lists of tag structures so HTML can be stored in variables and passed to or returned from functions
- **Escaped Output**: `print-html` prints its input as properly escaped HTML
- **Extensible Rendering**: The generic function `render` maps objects to printable forms, with `unsafe` for unescaped content
- **Only common-lisp**: The package uses only `common-lisp`

**Best For:** Best for programmatically generating and processing HTML as ordinary Lisp values.

**Upstream:** [Project source](https://github.com/oruppert/print-html)

**ocicl recipes:** [print-html](https://github.com/ocicl/print-html/blob/master/README.org)

**ocicl registry names:** `print-html`

---


## XHTMLambda

**System Name:** `xhtmlambda`

**Purpose:** (X)HTMΛ is yet another (X)HTML library which emphasizes programmability and user-friendliness.

**Upstream:** [Project source](https://gitlab.common-lisp.net/xhtmlambda/XHTMLambda)

**ocicl recipes:** [XHTMLambda](https://github.com/ocicl/XHTMLambda/blob/master/README.org)

**ocicl registry names:** `xhtmlambda`

---


## xhtmlgen

**System Name:** `xhtmlgen`

**Purpose:** XHTML generation macros, derivative of Franz Inc.'s net.htmlgen.

**Upstream:** [Project source](https://github.com/hanshuebner/xhtmlgen)

**ocicl recipes:** [xhtmlgen](https://github.com/ocicl/xhtmlgen/blob/master/README.org)

**ocicl registry names:** `xhtmlgen`

---


## yaclml

**System Name:** `yaclml`

**Purpose:** Yet Another Common Lisp Markup Language, originally by Edward Marco Baringer.

**Upstream:** [Project source](https://github.com/sharplispers/yaclml)

**ocicl recipes:** [yaclml](https://github.com/ocicl/yaclml/blob/master/README.org)

**ocicl registry names:** `yaclml`

---
