# Graphics: Vector

12 libraries

---

## 3b-swf

**System Name:** `3b-swf`

**Purpose:** Library for writing SWF (Adobe Flash) files with shapes, sprites, and animations.

**Why Use It:**
- **Flash File Generation**: Programmatically create SWF files for Flash/AIR applications or export assets
- **Vector Graphics**: Create vector graphics with transformations (rotation, scaling, translation, skewing)
- **Color Management**: Support for RGB/RGBA colors and color transformations
- **Animation Control**: Create sprites, frame labels, and control frame sequences
- **Asset Export**: Export symbols and assets with proper metadata
- **ActionScript 3 Support**: Generate AS3-compatible SWF files

**Best For:** Developers who need to generate Flash/SWF files programmatically, particularly for tooling, asset pipelines, or legacy Flash content generation.

**ocicl recipes:** [3b-swf](https://github.com/ocicl/3b-swf/blob/master/README.org)

**ocicl registry names:** `3b-swf`

---


## cl-svg

**System Name:** `cl-svg`

**Purpose:** Produce Scalable Vector Graphics (SVG) files.

**Why Use It:**
- **SVG Generation**: Create SVG files programmatically
- **Simple Things Easy**: Easy API for common SVG tasks
- **Examples**: Includes example code
- **Unit Tests**: Has test suite

**Best For:** Applications generating vector graphics programmatically.

**ocicl recipes:** [cl-svg](https://github.com/ocicl/cl-svg/blob/master/README.org)

**ocicl registry names:** `cl-svg`

---


## cl-vectors

**System Name:** `cl-vectors`

**Purpose:** Vector graphics rasterization library.

**Why Use It:**
- **Paths**: Create and manipulate vector paths
- **Rasterization**: Convert vector paths to raster images
- **Primitives**: Lines, Bézier curves, arcs
- **Anti-aliasing**: High-quality anti-aliased rendering
- **AA Library**: Portable anti-aliasing algorithm
- **ZPB-TTF Integration**: Render TrueType fonts to paths
- **Pure Lisp**: No C dependencies for core functionality

**Best For:** Generating graphics programmatically, font rendering, diagrams.

**Note:** Used by vecto for 2D graphics generation.

**ocicl recipes:** [cl-vectors](https://github.com/ocicl/cl-vectors/blob/master/README.org)

**Additional ASDF systems:** `cl-aa`, `cl-aa-misc`, `cl-paths`, `cl-paths-ttf`

**ocicl registry names:** `cl-aa`, `cl-aa-misc`, `cl-paths`, `cl-paths-ttf`, `cl-vectors`

---


## vecto

**System Name:** `vecto`

**Purpose:** Vector graphics drawing library for creating PNG files with PDF-like API.

**Why Use It:**
- **PDF-like API**: Familiar interface (moveto, lineto, curveto, stroke, fill)
- **PNG Output**: Directly renders to PNG format
- **Anti-aliased**: High-quality anti-aliased rendering
- **Paths**: Rich path construction and manipulation
- **Colors**: RGB and RGBA color support
- **Transformations**: Affine transformations (translate, rotate, scale)
- **Text**: Font rendering using ZPB-TTF
- **Pure Lisp**: Implemented entirely in Common Lisp
- **No Dependencies**: Besides cl-vectors and zpng

**Best For:** Programmatic generation of diagrams, charts, badges, graphics.

**Note:** Draws into PNG files with a PDF-like interface; usable for server-side graphics generation.

**ocicl recipes:** [vecto](https://github.com/ocicl/vecto/blob/master/README.org)

**ocicl registry names:** `vecto`

---


## cl-resvg

**System Name:** `org.shirakumo.fraf.resvg`

**Purpose:** Bindings to resvg Rust library for rendering SVG images to bitmaps.

**Why Use It:**
- **SVG Rendering**: Convert SVG to bitmap images
- **Rust Backend**: Uses high-quality resvg renderer
- **Image Queries**: Check viewbox, size, bounding box
- **Scaling Support**: Render at different scales
- **File/Buffer Input**: Load from files, strings, or memory

**Best For:** SVG display, image conversion, graphics rendering, icon rendering.

**Note:** Requires initialization and cleanup. Use with-image macro for convenience.

**ocicl recipes:** [cl-resvg](https://github.com/ocicl/cl-resvg/blob/master/README.org)

**Additional ASDF systems:** `cl-resvg`

**ocicl registry names:** `cl-resvg`

---


## bodge-nanovg

**System Name:** `bodge-nanovg`

**Purpose:** NanoVG bindings for Common Lisp.

**Why Use It:**
- **NanoVG Wrapper**: Thin wrapper over NanoVG for hardware-accelerated 2D drawing via OpenGL
- **Two Packages**: `%nvg` holds all wrapped functions and `nvg` has minimally lispified wrappers and utilities
- **Runnable Example**: Run the example with `(nanovg.example:run)`

**Best For:** 2D vector drawing on OpenGL from Lisp.

**Note:** Load with `nanovg-blob`; targets x86_64/i686 GNU/Linux, macOS or Windows.

**Upstream:** [Project source](https://github.com/borodust/bodge-nanovg)

**ocicl recipes:** [bodge-nanovg](https://github.com/ocicl/bodge-nanovg/blob/master/README.org)

**ocicl registry names:** `bodge-nanovg`

---


## cl-pixman

**System Name:** `pixman`

**Purpose:** Common Lisp bindings for Pixman using CFFI.

**Why Use It:**
- **Pixman Wrapper**: CFFI wrapper for pixman, a low-level pixel manipulation library
- **SDL2 Alternative**: Written as an alternative to SDL2 blitting
- **Direct Pointers**: Uses CFFI pointers directly

**Best For:** Low-level pixel operations on images.

**Note:** Only part of the `pixman_image_*` API is implemented; needs the pixman shared object at runtime.

**Upstream:** [Project source](https://github.com/ReinUsesLisp/cl-pixman)

**ocicl recipes:** [cl-pixman](https://github.com/ocicl/cl-pixman/blob/master/README.org)

**ocicl registry names:** `pixman`

---


## cl-pslib

**System Name:** `cl-pslib`

**Purpose:** Bindings to pslib for generating PostScript documents.

**Upstream:** [Project source](https://notabug.org/cage/cl-pslib)

**ocicl recipes:** [cl-pslib](https://github.com/ocicl/cl-pslib/blob/master/README.org)

---


## cl-rsvg2

**System Name:** `cl-rsvg2`

**Purpose:** Common Lisp binding to the RSVG Library for rendering SVGs onto Cairo surfaces (fork of cl-rsvg).

**Why Use It:**
- **SVG Rendering**: Renders SVG files and data onto Cairo surfaces
- **High-Level Wrappers**: `draw-svg-file` and `draw-svg-data` are the highest-level wrappers
- **Broad FFI**: FFI declarations for most non-deprecated librsvg functions, only some tested
- **Cairo2 Fork**: Fork of cl-rsvg that uses cl-cairo2 instead of cl-cairo

**Best For:** Drawing SVG images onto Cairo surfaces from Lisp.

**Note:** Requires cffi, cl-cairo2, cl-gtk2, trivial-gray-streams and librsvg; tested against librsvg 2.34.1 with SBCL on Ubuntu.

**Upstream:** [Project source](https://github.com/roerd/cl-rsvg2)

**ocicl recipes:** [cl-rsvg2](https://github.com/ocicl/cl-rsvg2/blob/master/README.org)

---


## gordon

**System Name:** `gordon`

**Purpose:** A common lisp library to create flash files programmatically.

**Why Use It:**
- **Flash Generation**: Generates Flash files programmatically
- **Flash 7**: Supports a large subset of the Flash 7.0 specification
- **Demos**: Examples are in `./demos`, and torta is a larger program using it

**Best For:** Producing Flash 7 files from Lisp code.

**Upstream:** [Project source](https://github.com/sgarciac/gordon)

**ocicl recipes:** [gordon](https://github.com/ocicl/gordon/blob/main/README.org)

---


## nanovg-blob

**System Name:** `nanovg-blob`

**Purpose:** Precompiled NanoVG library binaries.

**Why Use It:**
- **Prebuilt Libraries**: ASDF system containing compiled loadable foreign libraries of nanovg for the `bodge-nanovg` wrapper
- **Platforms**: Includes `x86_64` and `i686` builds for GNU/Linux, macOS and Windows
- **Simple Loading**: Load with `(ql:quickload :nanovg-blob)`

**Best For:** Best for projects using `bodge-nanovg` that need nanovg binaries without compiling them.

**Upstream:** [Project source](https://github.com/borodust/nanovg-blob)

**ocicl recipes:** [nanovg-blob](https://github.com/ocicl/nanovg-blob/blob/master/README.org)

**ocicl registry names:** `nanovg-blob`

---


## trivial-svg

**System Name:** `trivial-svg`

**Purpose:** Pure Lisp SVG renderer.

**Why Use It:**
- **SVG to PNG**: Renders SVG images to PNG using Vecto and zpb-ttf
- **Pure Lisp**: Written purely in Common Lisp with no foreign dependency
- **Single System**: One ASDF system defined in a single source file
- **Fast Rendering**: README reports 168 32px icons parsed, rendered and saved in 0.116 seconds on SBCL

**Best For:** Best for rasterizing SVG icons and images to PNG without foreign libraries.

**Note:** README says the Quicklisp zpb-ttf was stale at the time and must be installed manually.

**Upstream:** [Project source](https://github.com/calsys456/trivial-svg)

**ocicl recipes:** [trivial-svg](https://github.com/ocicl/trivial-svg/blob/main/README.org)

---
