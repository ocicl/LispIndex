# Text: Templating

18 libraries

---

## cl-emb

**System Name:** `cl-emb` (Embedded Common Lisp)

**Purpose:** Template system mixing eRuby and HTML::Template features.

**Why Use It:**
- **Templates**: Embedded Lisp in text files
- **Not Just HTML**: Works with any text format
- **File or String**: Templates from files or strings
- **Environment Passing**: Pass data to templates via plist
- **Registration**: Register templates by name for reuse
- **LSP-style**: LispServer Pages functionality

**Best For:** Web templating and text generation from Lisp.

**ocicl recipes:** [cl-emb](https://github.com/ocicl/cl-emb/blob/master/README.org)

**ocicl registry names:** `cl-emb`

---


## cl-template

**System Name:** `cl-template`

**Purpose:** Simple general-purpose template engine.

**Why Use It:**
- **Output Agnostic**: Generate any text format (HTML, JSON, CSV, Markdown, etc.)
- **Just Lisp**: Uses Lisp syntax, no special directives
- **ERb-Inspired**: Inspired by Ruby's ERb
- **Inferred Parentheses**: Can infer outermost parentheses
- **No Dependencies**: Standalone library

**Best For:** Template-based text generation for any format.

**ocicl recipes:** [cl-template](https://github.com/ocicl/cl-template/blob/master/README.org)

**ocicl registry names:** `cl-template`

---


## djula

**System Name:** `djula`

**Purpose:** Port of Python's Django template engine to Common Lisp.

**Why Use It:**
- **Django-style Templates**: Familiar syntax for Django users
- **Template Inheritance**: `{% extends %}` and `{% block %}` support
- **Loops and Conditionals**: Full control structures
- **Filters**: Django-style filters
- **Separation**: Clean separation of logic and presentation
- **Well-Documented**: Comprehensive documentation

**Best For:** Web applications needing a full-featured template engine.

**Note:** Popular CL template engine.

**ocicl recipes:** [djula](https://github.com/ocicl/djula/blob/master/README.org)

**ocicl registry names:** `djula`

---


## eco

**System Name:** `eco`

**Purpose:** Fast, flexible, designer-friendly template system.

**Why Use It:**
- **Simple**: Just string concatenation with embedded CL code
- **Pure Common Lisp**: Every tag is pure CL code
- **Designer-Friendly**: ERb-style syntax, no S-expressions required
- **Performance**: Templates compile to efficient CL machine code
- **Typed Arguments**: Templates are functions with typed argument lists
- **Not Just HTML**: Can generate any text format
- **Flexible**: Full Common Lisp in templates

**Best For:** Template-based code generation when you want pure CL in templates.

**Note:** Great for teams with non-Lisp designers.

**ocicl recipes:** [eco](https://github.com/ocicl/eco/blob/master/README.org)

**ocicl registry names:** `eco`

---


## html-template

**System Name:** `html-template`

**Purpose:** Fill HTML templates with values at runtime.

**Why Use It:**
- **Template System**: Separate logic from presentation
- **Perl HTML::Template**: Modeled after Perl's HTML::Template
- **Compiled Templates**: Templates compile to efficient closures
- **Intelligent Cache**: Auto-reload templates when changed
- **Reusable**: Cache and reuse compiled templates
- **Not Just HTML**: Works for any text format
- **Well-Documented**: Comprehensive documentation

**Best For:** Web applications using template-based HTML generation.

**Note:** Very mature, widely-used template system.

**ocicl recipes:** [html-template](https://github.com/ocicl/html-template/blob/master/README.org)

**ocicl registry names:** `html-template`

---


## cl-mustache

**System Name:** `cl-mustache`

**Purpose:** Mustache template renderer (logic-free templates).

**Why Use It:**
- **Logic-free**: No logic in templates (separation of concerns)
- **Mustache v1.1.2+λ**: Standard Mustache with lambda support
- **Simple API**: `render*`, `compile-template` functions
- **Context Data**: Uses alists for template data
- **Framework-agnostic**: Works with any web framework
- **MIT/Expat License**: Permissive licensing
- **Semantically Versioned**: Stable API guarantees

**Best For:** Logic-free templating, web views, email templates.

**Note:** Popular choice for Mustache templating in Common Lisp.

**ocicl recipes:** [cl-mustache](https://github.com/ocicl/cl-mustache/blob/master/README.org)

**ocicl registry names:** `cl-mustache`

---


## cl-closure-template

**System Name:** `closure-template`

**Purpose:** Common Lisp implementation of Google Closure Templates for HTML/JS generation.

**Why Use It:**
- **Multi-backend**: Compile to Common Lisp, JavaScript, or Python
- **Template syntax**: Clean separation of logic and presentation
- **Type-safe**: Built-in expression parsing and validation

**Best For:** Web applications requiring server-side and client-side template rendering with shared template definitions.

**Note:** Lisp-LGPL license. By Moskvitin Andrey. Includes escape handling and standard templates.

**ocicl recipes:** [cl-closure-template](https://github.com/ocicl/cl-closure-template/blob/master/README.org)

**ocicl registry names:** `closure-template`

---


## cl-djula-svg

**System Name:** `cl-djula-svg`

**Purpose:** Process SVG files for use in Djula templates.

**Why Use It:**
- **SVG Processing**: Add/update SVG attributes automatically
- **Djula Integration**: Prepare SVGs for Djula templates
- **Attribute Management**: Set height, width, fill, class attributes
- **File Operations**: Copy and process files between directories

**Best For:** Caveman web apps, Djula templating, SVG asset management.

**Note:** MIT license. Designed for Caveman framework.

**ocicl recipes:** [cl-djula-svg](https://github.com/ocicl/cl-djula-svg/blob/master/README.org)

**ocicl registry names:** `cl-djula-svg`

---


## cl-djula-tailwind

**System Name:** `cl-djula-tailwind`

**Purpose:** Use TailwindCSS in Djula templates without Node.js tooling.

**Why Use It:**
- **TailwindCSS**: Generate Tailwind stylesheets from templates
- **No Node.js**: Pure Lisp implementation
- **Djula Integration**: Automatic stylesheet generation
- **Simple Workflow**: No JavaScript build tools needed

**Best For:** Caveman web apps, rapid prototyping, utility-first CSS.

**Note:** MIT license. Eliminates JavaScript tooling for Tailwind.

**ocicl recipes:** [cl-djula-tailwind](https://github.com/ocicl/cl-djula-tailwind/blob/master/README.org)

**ocicl registry names:** `cl-djula-tailwind`

---


## cl-haml

**System Name:** `cl-haml`

**Purpose:** Haml-like XHTML generator for Common Lisp.

**Why Use It:**
- **Concise Syntax**: Haml-style template syntax
- **XHTML Generation**: Clean HTML output
- **CL-WHO Integration**: Built on cl-who
- **UTF-8 Support**: Proper encoding support

**Best For:** Web development, template generation, HTML creation.

**Note:** MIT license. Version 1.0.2. Haml-style indentation-based markup.

**ocicl recipes:** [cl-haml](https://github.com/ocicl/cl-haml/blob/master/README.org)

**ocicl registry names:** `cl-haml`

---


## cl-m4

**System Name:** `cl-m4`

**Purpose:** Complete Common Lisp re-implementation of GNU M4 macro processor.

**Why Use It:**
- **GNU M4 Compatibility**: Targets GNU M4 compatibility
- **Pure Lisp**: No external dependencies on M4 binary
- **Macro Processing**: Full macro expansion and text processing
- **Template System**: Can be used as sophisticated template engine

**Best For:** Build systems, code generation, template processing, autoconf alternatives.

**Note:** Licensed under GPLv3+.

**ocicl recipes:** [cl-m4](https://github.com/ocicl/cl-m4/blob/master/README.org)

**ocicl registry names:** `cl-m4`

---


## lisp-preprocessor

**System Name:** `lisp-preprocessor`

**Purpose:** Common Lisp embedded template engine.

**Why Use It:**
- **Template Engine**: Embed Lisp code in text templates
- **Stream-based**: Built on trivial-gray-streams for flexibility
- **Pattern Matching**: Uses Trivia for powerful matching capabilities
- **Lightweight**: Simple and focused template system

**Best For:** Code generation, text templating, web templates, document generation.

**Note:** MIT license.

**ocicl recipes:** [lisp-preprocessor](https://github.com/ocicl/lisp-preprocessor/blob/master/README.org)

**ocicl registry names:** `lisp-preprocessor`

---


## linewise-template

**System Name:** `linewise-template`

**Purpose:** Linewise file/stream processor for code generation etc.

**Why Use It:**
- **Template Processing**: Line-by-line template processing
- **Code Generation**: Generate code from templates
- **Stream Processing**: File and stream support
- **Pattern Matching**: Cl-ppcre integration

**Best For:** Code generation, template processing, text transformation.

**Note:** Licensed under BSD-3-Clause. Author: Boris Smilga. Uses cl-ppcre and cl-fad.

**ocicl recipes:** [linewise-template](https://github.com/ocicl/linewise-template/blob/master/README.org)

**ocicl registry names:** `linewise-template`

---


## Caramel

**System Name:** `caramel`

**Purpose:** Enlive-like CSS selector-based template system for Common Lisp.

**Why Use It:**
- **CSS Selectors**: `select` finds nodes in a DOM by CSS selector
- **HTML Resources**: `html-resource` builds a DOM from an HTML file
- **Translators**: Functions such as `set-attr`, `add-class`, `content`, `wrap` and `unwrap` transform nodes
- **Cascading**: `do->` chains several transformations onto one node

**Best For:** Developers who want Enlive-style HTML templating by selecting and transforming DOM nodes.

**Upstream:** [Project source](https://github.com/pocket7878/Caramel)

**ocicl recipes:** [Caramel](https://github.com/ocicl/Caramel/blob/main/README.org)

---


## cl-json-template

**System Name:** `json-template`

**Purpose:** A Common Lisp implementation of the JSON Template language.

**Upstream:** [Project source](https://git.benkard.de/mulk/cl-json-template)

**ocicl recipes:** [cl-json-template](https://github.com/ocicl/cl-json-template/blob/master/README.org)

---


## talcl

**System Name:** `talcl`

**Purpose:** A common lisp library that implements the tal template language (a significant branch of arnesi/ucw tal).

**Why Use It:**
- **TAL Templates**: Implements the TAL template language for Common Lisp, branched from the arnesi / ucw version
- **Designer Friendly**: Aims to make XML/HTML templates simple for designers and non-lispers to work on
- **Single Environment**: Templates run in the Common Lisp environment, using runtime binding via progv
- **Better Errors**: Aims for easier debugging and more helpful error messages than the original TAL

**Best For:** Teams where designers edit HTML or XML templates used by Lisp code.

**Upstream:** [Project source](https://github.com/AccelerationNet/talcl)

**ocicl recipes:** [talcl](https://github.com/ocicl/talcl/blob/master/README.org)

**ocicl registry names:** `talcl`

---


## ten

**System Name:** `ten`

**Purpose:** The completeness of Djula meets the usability of Eco.

**Why Use It:**
- **Template System**: Template system that compiles templates to Lisp code, forked from ECO
- **Two Tag Types**: Only control and output tags
- **Inheritance**: Supports template inheritance
- **Dot Syntax**: Dot syntax for accessing template data
- **Filters**: Convenient syntax for applying filters

**Best For:** Writing templates in full Lisp with inheritance and filters.

**Note:** Configurable syntax delimiters are planned but not done.

**Upstream:** [Project source](https://github.com/mmontone/ten)

**ocicl recipes:** [ten](https://github.com/ocicl/ten/blob/master/README.org)

**ocicl registry names:** `ten`

---


## zenekindarl

**System Name:** `zenekindarl`

**Purpose:** A fast template engine for Common Lisp.

**Why Use It:**
- **Template Engine**: Template engine with syntax such as `{{var name}}`
- **Compiled Templates**: `compile-template-string` returns a renderer function
- **Design Goals**: Described as expected to be fast, flexible, extensible, low memory, async and concurrent

**Best For:** Best for rendering text and HTML from templates in Common Lisp.

**Upstream:** [Project source](https://github.com/KeenS/zenekindarl)

**ocicl recipes:** [zenekindarl](https://github.com/ocicl/zenekindarl/blob/master/README.org)

**ocicl registry names:** `zenekindarl`

---
