# Graphics: Text-Rendering

4 libraries

---

## cl-cffi-pango

**System Name:** `cl-cffi-pango`

**Purpose:** Lisp binding to Pango for internationalized text layout and rendering.

**Why Use It:**
- **Text Rendering**: Comprehensive support for internationalized text layout
- **GTK Integration**: Automatically loaded by cl-cffi-gtk3 and cl-cffi-gtk4
- **Standalone Usage**: Can be used independently from GTK libraries
- **Modern Architecture**: Separated from monolithic cl-cffi-gtk for modularity

**Best For:** Internationalized text rendering, complex text layout, applications requiring BiDi text support, font management, and integration with GTK 3 or GTK 4 applications.

**Note:** Formerly part of cl-cffi-gtk library, now independent. Supports both GTK 3 (cl-cffi-gtk3) and GTK 4 (cl-cffi-gtk4) applications. Essential for text-heavy GUI applications.

**ocicl recipes:** [cl-cffi-pango](https://github.com/ocicl/cl-cffi-pango/blob/master/README.org)

**ocicl registry names:** `cl-cffi-pango`

---


## cl-fond

**System Name:** `cl-fond`

**Purpose:** Bindings to libfond, a simple text rendering engine for OpenGL.

**Why Use It:**
- **OpenGL Text**: Render text in OpenGL applications
- **Font Support**: Handle TrueType and other font formats
- **Simple API**: Easy-to-use wrapper around libfond

**Best For:** Game development, OpenGL applications, graphical user interfaces.

**Note:** zlib license by Yukari Hafner (Shinmera).

**ocicl recipes:** [cl-fond](https://github.com/ocicl/cl-fond/blob/master/README.org)

**ocicl registry names:** `cl-fond`

---


## cl-pango

**System Name:** `cl-pango`

**Purpose:** CFFI bindings to the Pango text layout library.

**Why Use It:**
- **Text Layout**: Advanced text layout and rendering
- **Cairo Integration**: Works with cl-cairo2
- **Font Support**: Complex font handling
- **Internationalization**: Full Unicode and bidirectional text support
- **XML Markup**: Parse and render Pango markup

**Best For:** GUI applications, text rendering, PDF generation, complex typography.

**Note:** MIT License. Requires Pango library installed.

**ocicl recipes:** [cl-pango](https://github.com/ocicl/cl-pango/blob/master/README.org)

**ocicl registry names:** `cl-pango`

---


## pango-markup

**System Name:** `pango-markup`

**Purpose:** Generate Pango-style text markup for GTK/Cairo text rendering.

**Why Use It:**
- **Markup DSL**: Lisp-based Pango markup generation
- **Text Styling**: Bold, italic, underline, strikethrough, font attributes
- **GTK Integration**: Compatible with GTK+ text rendering widgets
- **Programmatic Generation**: Build markup strings from Lisp code

**Best For:** GTK applications, Cairo text rendering, styled text display, GUI labels.

**Note:** Zlib by Yukari Hafner. Version 1.0.0. Depends on documentation-utils.

**ocicl recipes:** [pango-markup](https://github.com/ocicl/pango-markup/blob/master/README.org)

**ocicl registry names:** `pango-markup`

---
