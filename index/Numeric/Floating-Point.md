# Numeric: Floating-Point

6 libraries

---

## ieee-floats

**System Name:** `ieee-floats`

**Purpose:** Convert IEEE 754 floating-point values to/from byte arrays.

**Why Use It:**
- **Binary Encoding**: Encode floats to byte sequences
- **Binary Decoding**: Decode byte sequences to floats
- **IEEE 754**: Standard IEEE floating-point format
- **Portable**: Works across implementations
- **Simple API**: `encode-float32`, `decode-float32`, etc.

**Best For:** Binary protocols and file formats requiring IEEE 754 floats.

**ocicl recipes:** [ieee-floats](https://github.com/ocicl/ieee-floats/blob/master/README.org)

**ocicl registry names:** `ieee-floats`

---


## floating-point

**System Name:** `floating-point`

**Purpose:** Floating-point utility functions and contractions.

**Why Use It:**
- **Numerical Stability**: Numerically stable operations
- **Contractions**: Fused multiply-add and similar operations
- **MIT License**: Liberal licensing
- **Testing**: Includes a test suite
- **Portable**: Works across implementations
- **Well-designed**: Professional quality code

**Best For:** Numerical computing, scientific applications, stable arithmetic.

**Note:** Provides numerically stable floating-point operations.

**ocicl recipes:** [floating-point](https://github.com/ocicl/floating-point/blob/master/README.org)

**ocicl registry names:** `floating-point`

---


## floating-point-contractions

**System Name:** `floating-point-contractions`

**Purpose:** Numerically stable contractions of floating-point operations.

**Why Use It:**
- **Numerical Stability**: Stable floating-point computations
- **Contractions**: Fused operations (like FMA)
- **MIT License**: Liberal licensing
- **Precision**: Reduce rounding errors
- **Contracted Operations**: Single contracted versions of common floating-point operations

**Best For:** Numerical computing, scientific applications, stable arithmetic.

**Note:** Provides fused operations for better numerical stability.

**ocicl recipes:** [floating-point-contractions](https://github.com/ocicl/floating-point-contractions/blob/master/README.org)

**ocicl registry names:** `floating-point-contractions`

---


## cl-ieee-floats

**System Name:** `ieee-floats`

**Purpose:** Convert between IEEE 754 binary and Common Lisp floats.

**Why Use It:**
- **Binary Formats**: Read/write IEEE 754 binary representations
- **Interoperability**: Exchange float data with other systems
- **Portable**: Platform-independent float encoding/decoding

**Best For:** Binary file formats, network protocols, data serialization.

**Note:** IEEE 754 floating-point format conversion.

---


## cl-minifloats

**System Name:** `cl-minifloats`

**Purpose:** Minifloats (minifloat < single-float) support for Common Lisp.

**Why Use It:**
- **Minifloat Conversion**: Converts between CL single floats and 8-, 6-, 4-, 3- and 2-bit float formats
- **Experimental**: README describes it as an experiment

**Best For:** Experimenting with sub-16-bit floating point formats.

**Note:** Only conversion is supported and it requires float-features.

**Upstream:** [Project source](https://codeberg.org/aartaka/cl-minifloats)

**ocicl recipes:** [cl-minifloats](https://github.com/ocicl/cl-minifloats/blob/master/README.org)

**ocicl registry names:** `cl-minifloats`

---


## cl-unum

**System Name:** `cl-unum`

**Purpose:** A Common Lisp implementation of universal numbers (unums).

**Why Use It:**
- **Unum Implementation**: Implements John Gustafson's universal numbers from The End of Error
- **Bit-Level Printing**: `print-object` methods show a visual bit-level representation
- **Scratchpad Transfer**: `gbound` and `ubound` convert between host and scratchpad numbers, with `with-scratchpad` measuring transfer

**Best For:** Exploring unum arithmetic and its bit-level corner cases.

**Note:** Only SBCL is supported.

**Upstream:** [Project source](https://github.com/amb007/cl-unum)

**ocicl recipes:** [cl-unum](https://github.com/ocicl/cl-unum/blob/main/README.org)

**ocicl registry names:** `cl-unum`

---
