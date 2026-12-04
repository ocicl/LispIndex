# Graphics: Color

8 libraries

---

## dufy

**System Name:** `dufy`

**Purpose:** Color library for exact color manipulation and conversion.

**Why Use It:**
- **Many Color Spaces**: RGB, XYZ, CIELAB, CIELUV, HSV, HSL, Munsell, LMS, spectrum
- **Illuminants**: A, B, C, D series, F series, custom
- **RGB Spaces**: sRGB, Adobe RGB, scRGB, custom
- **Color Difference**: ΔE*ab, CIE94, CIEDE2000, CMC l:c
- **Chromatic Adaptation**: Bradford, Von Kries, custom CAT
- **Exact**: Precise color science calculations

**Best For:** Color science, color manipulation, accurate color conversion.

**ocicl recipes:** [dufy](https://github.com/ocicl/dufy/blob/master/README.org)

**ocicl registry names:** `dufy`

---


## cl-colors

**System Name:** `cl-colors`

**Purpose:** Color representation library for RGB, HSV, and other color models.

**Why Use It:**
- **Multiple Models**: RGB, RGBA, HSV color representations
- **Type Safety**: Define colors as first-class objects with validation
- **Conversion**: Convert between RGB and HSV color spaces
- **Hexadecimal**: Parse and generate hex color codes
- **Color Lists**: Built-in support for SVG/X11 color names
- **Math Operations**: Convex combinations and color interpolation
- **Simple API**: Straightforward color manipulation

**Best For:** Graphics applications, UI toolkits, color calculations.

**Note:** Common choice for color handling in Common Lisp graphics.

**ocicl recipes:** [cl-colors](https://github.com/ocicl/cl-colors/blob/master/README.org)

**ocicl registry names:** `cl-colors`

---


## cl-colors2

**System Name:** `cl-colors2`

**Purpose:** Simple color library for Common Lisp with multiple color space support.

**Why Use It:**
- **Multiple formats**: X11, SVG, GDK color names and hex colors
- **Conversions**: Transform between RGB, HSL, HSV color spaces
- **Parsing**: Parse color strings in various standard formats

**Best For:** Graphics applications, UI toolkits, data visualization, and any color manipulation tasks.

**Note:** Boost Software License 1.0. Version 0.5.3. By Tamas K Papp, cage, Artyom Bologov.

**ocicl recipes:** [cl-colors2](https://github.com/ocicl/cl-colors2/blob/master/README.org)

**ocicl registry names:** `cl-colors2`

---


## cl-colors-ng

**System Name:** `cl-colors-ng`

**Purpose:** Simple color library for RGB, HSV, and HSL color spaces.

**Why Use It:**
- **Color Spaces**: RGB(A), HSV, HSL types and conversions
- **Named Colors**: X11 and SVG color name databases
- **Hex Conversion**: Parse and generate hex color codes
- **Color Mixing**: Combine colors in different spaces

**Best For:** Graphics programming, UI design, color manipulation.

**Note:** Fork of cl-colors2 with improved functionality.

**ocicl recipes:** [cl-colors-ng](https://github.com/ocicl/cl-colors-ng/blob/master/README.org)

**ocicl registry names:** `cl-colors-ng`

---


## colored

**System Name:** `colored`

**Purpose:** Color representation, conversion, and operation library.

**Why Use It:**
- **Color Models**: RGB, HSV, HSL, CMYK, and more color spaces
- **Conversions**: Convert between different color representations
- **Operations**: Mix, blend, and manipulate colors
- **Standard API**: Consistent interface across color types
- **Graphics Integration**: Foundation for graphics and UI work

**Best For:** Graphics programming, UI development, image processing, color manipulation, data visualization.

**Note:** Zlib license. Shinmera project. Repository moved to Codeberg in August 2025. Part of Alloy UI toolkit.

**ocicl recipes:** [colored](https://github.com/ocicl/colored/blob/master/README.org)

**Additional ASDF systems:** `chroma`

**ocicl registry names:** `chroma`, `colored`

---


## vivid-colors

**System Name:** `vivid-colors`

**Purpose:** Colored object printer.

**Why Use It:**
- **Colored Output**: Print objects with ANSI colors
- **Pretty Printing**: Enhanced visual output
- **ANSI Terminal**: Terminal color support
- **Customizable**: Control colors and formatting
- **CL-Colors2**: Color object integration
- **MOP Integration**: CLOS object printing
- **MIT License**: Permissive licensing

**Best For:** REPL enhancements, debugging output, or any application wanting colorful terminal output.

**ocicl recipes:** [vivid-colors](https://github.com/ocicl/vivid-colors/blob/master/README.org)

**Additional ASDF systems:** `vivid-colors.shared`, `vivid-colors.queue`, `vivid-colors.content`, `vivid-colors.stream`

**ocicl registry names:** `vivid-colors`, `vivid-colors.content`, `vivid-colors.queue`, `vivid-colors.shared`, `vivid-colors.stream`

---


## rs-colors

**System Name:** `rs-colors`

**Purpose:** A color data type for Common Lisp.

**Upstream:** [Project source](https://github.com/ralph-schleicher/rs-colors)

**ocicl recipes:** [rs-colors](https://github.com/ocicl/rs-colors/blob/master/README.org)

**ocicl registry names:** `rs-colors`

---


## simple-rgb

**System Name:** `simple-rgb`

**Purpose:** A Common Lisp library for manipulating colors in RGB format.

**Upstream:** [Project source](https://github.com/wmannis/simple-rgb)

**ocicl recipes:** [simple-rgb](https://github.com/ocicl/simple-rgb/blob/master/README.org)

**ocicl registry names:** `simple-rgb`

---
