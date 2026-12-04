# Web: CSS

8 libraries

---

## cl-css

**System Name:** `cl-css`

**Purpose:** Simple inline CSS generator with support for CSS3 features.

**Why Use It:**
- **Programmatic CSS**: Generate CSS from Lisp s-expressions
- **CSS3 support**: Transforms, animations, and transitions
- **Inline generation**: Create CSS dynamically in web applications

**Best For:** Web frameworks, dynamic styling, CSS generation tools, and Lisp-based web development.

**Note:** MIT-style license. Version 0.1. By leo.zovic@gmail.com. Includes 3D transforms.

**ocicl recipes:** [cl-css](https://github.com/ocicl/cl-css/blob/master/README.org)

**ocicl registry names:** `cl-css`

---


## cl-minify-css

**System Name:** `cl-minify-css`

**Purpose:** Minify CSS with Common Lisp.

**Why Use It:**
- **No Dependencies**: Pure Lisp implementation without cl-ppcre
- **License Preservation**: Optional preservation of license comments
- **Size Reduction**: Remove whitespace, comments, and optimize CSS
- **Build Integration**: Integrate CSS minification into Lisp build systems

**Best For:** Web development, asset pipelines, static site generators, CSS optimization.

**Note:** MIT License.

**ocicl recipes:** [cl-minify-css](https://github.com/ocicl/cl-minify-css/blob/master/README.org)

**ocicl registry names:** `cl-minify-css`

---


## css-lite

**System Name:** `css-lite`

**Purpose:** CSS generation library with Parenscript integration.

**Why Use It:**
- **Lispy CSS**: Generate CSS from Lisp s-expressions
- **Parenscript Integration**: Write CSS alongside Parenscript JavaScript
- **Programmatic Stylesheets**: Generate CSS dynamically in code
- **Utility Functions**: Helper functions for common CSS patterns

**Best For:** Web development, dynamic CSS generation, Parenscript projects.

**Note:** Depends on Parenscript. Version 0.01.

**ocicl recipes:** [css-lite](https://github.com/ocicl/css-lite/blob/master/README.org)

**ocicl registry names:** `css-lite`

---


## LASS

**System Name:** `lass`

**Purpose:** Lisp Augmented Style Sheets - compiles LASS to CSS.

**Why Use It:**
- **Lisp Syntax CSS**: Write CSS with Lisp syntax and macros
- **CSS Compilation**: Compile LASS expressions to standard CSS
- **Property Functions**: Helper functions for CSS properties
- **Nesting**: Support for nested CSS rules
- **ASDF Integration**: Compile LASS files as part of build process

**Best For:** Web development, CSS generation, style sheet programming.

**Note:** zlib license. Repository moved to Codeberg.

**ocicl recipes:** [LASS](https://github.com/ocicl/LASS/blob/master/README.org)

**ocicl registry names:** `lass`

---


## lass-flexbox

**System Name:** `lass-flexbox`

**Purpose:** Flexbox for Lass.

**Why Use It:**
- **Flexbox CSS**: Generate flexbox CSS via Lass
- **Type-Safe CSS**: Lisp-based CSS generation
- **Lass Extension**: Extends Lass CSS library
- **Modern Layout**: CSS flexbox support

**Best For:** CSS generation, web development, responsive layouts.

**Note:** Licensed under MIT. Author: Fernando Borretti. Version 0.1.

**ocicl recipes:** [lass-flexbox](https://github.com/ocicl/lass-flexbox/blob/master/README.org)

**ocicl registry names:** `lass-flexbox`

---


## reblocks-lass

**System Name:** `reblocks-lass`

**Purpose:** LASS CSS integration for the Reblocks web framework.

**Why Use It:**
- **LASS CSS**: Defines CSS dependencies for Reblocks in LASS syntax
- **Widget Styling**: Helper for the Reblocks framework, depending on `lass` and `reblocks`

**Best For:** Reblocks widgets styled with LASS instead of plain CSS.

**Upstream:** [Project source](https://github.com/40ants/reblocks-lass)

**ocicl recipes:** [reblocks-lass](https://github.com/ocicl/reblocks-lass/blob/master/README.org)

**ocicl registry names:** `reblocks-lass`

---


## softdrink

**System Name:** `softdrink`

**Purpose:** Common Lisp tools to inline or extract CSS into/from HTML.

**Upstream:** [Project source](https://codeberg.org/shinmera/softdrink)

**ocicl recipes:** [softdrink](https://github.com/ocicl/softdrink/blob/master/README.org)

**ocicl registry names:** `softdrink`

---


## tailwind-merge

**System Name:** `tailwind-merge`

**Purpose:** Utility library to merge Tailwind CSS classes without style conflicts.

**Why Use It:**
- **Tailwind CSS**: Specifically designed for Tailwind CSS class management
- **Conflict Resolution**: Intelligently merges classes avoiding style conflicts
- **Utility-First**: Works with utility-first CSS approach
- **Class Deduplication**: Removes duplicate and conflicting classes
- **40ants Ecosystem**: Part of the 40ants toolkit

**Best For:** Web applications using Tailwind CSS, dynamic class generation, component libraries.

**Note:** Essential for programmatically combining Tailwind classes without conflicts.

**ocicl recipes:** [tailwind-merge](https://github.com/ocicl/tailwind-merge/blob/master/README.org)

**ocicl registry names:** `tailwind-merge`

---
