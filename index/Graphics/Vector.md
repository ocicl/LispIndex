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

**Note:** Popular choice for server-side graphics generation.

**ocicl recipes:** [vecto](https://github.com/ocicl/vecto/blob/master/README.org)

**ocicl registry names:** `vecto`

---


## inkwell

**System Name:** `inkwell`

**Purpose:** Ink rendering library (moved to Codeberg).

**Why Use It:**
- **Ink Rendering**: Vector ink/drawing system
- **Shinmera Library**: By Shinmera
- **Moved to Codeberg**: No longer on GitHub

**Best For:** Vector drawing, ink effects.

**Note:** Repository moved to Codeberg in August 2025. Check Shinmera's projects page.

**ocicl recipes:** [inkwell](https://github.com/ocicl/inkwell/blob/master/README.org)

**ocicl registry names:** `inkwell`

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

**Upstream:** [Project source](https://github.com/borodust/bodge-nanovg)

**ocicl recipes:** [bodge-nanovg](https://github.com/ocicl/bodge-nanovg/blob/master/README.org)

**ocicl registry names:** `bodge-nanovg`

---


## cl-pixman

**System Name:** `pixman`

**Purpose:** Common Lisp bindings for Pixman using CFFI.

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

**Upstream:** [Project source](https://github.com/roerd/cl-rsvg2)

**ocicl recipes:** [cl-rsvg2](https://github.com/ocicl/cl-rsvg2/blob/master/README.org)

---


## nanovg-blob

**System Name:** `nanovg-blob`

**Purpose:** Precompiled NanoVG library binaries.

**Upstream:** [Project source](https://github.com/borodust/nanovg-blob)

**ocicl recipes:** [nanovg-blob](https://github.com/ocicl/nanovg-blob/blob/master/README.org)

**ocicl registry names:** `nanovg-blob`

---


## trivial-svg

**System Name:** `trivial-svg`

**Purpose:** Pure Lisp SVG renderer.

**Upstream:** [Project source](https://github.com/calsys456/trivial-svg)

**ocicl recipes:** [trivial-svg](https://github.com/ocicl/trivial-svg/blob/main/README.org)

---
