# Graphics: Barcodes-QR

4 libraries

---

## cl-qrencode

**System Name:** `cl-qrencode`

**Purpose:** QR Code 2005 encoder in Common Lisp.

**Why Use It:**
- **QR Code Generation**: Generate QR codes
- **PNG Export**: Direct PNG file output
- **Customizable**: Control version, error correction level, size, margin
- **Pure Lisp**: No external dependencies for encoding
- **Test Suite**: Includes lisp-unit tests

**Best For:** Applications generating QR codes.

**ocicl recipes:** [cl-qrencode](https://github.com/ocicl/cl-qrencode/blob/master/README.org)

**ocicl registry names:** `cl-qrencode`

---


## LispQR

**System Name:** `lispqr`

**Purpose:** QR code encoding library.

**Why Use It:**
- **QR Code Generation**: Create QR codes from text and data
- **PNG Output**: Generate PNG images using zpng
- **Multiple Formats**: Support for various QR code versions and error correction
- **Galois Field Math**: Complete implementation of QR code mathematics

**Best For:** Generating QR codes for applications and data encoding.

**Note:** Licensed under MIT. Author: mare5x.dev@gmail.com.

**ocicl recipes:** [LispQR](https://github.com/ocicl/LispQR/blob/master/README.org)

**ocicl registry names:** `lispqr`

---


## cl-pslib-barcode

**System Name:** `cl-pslib-barcode`

**Purpose:** Barcode rendering for cl-pslib.

**Upstream:** [Project source](https://notabug.org/cage/cl-pslib-barcode)

**ocicl recipes:** [cl-pslib-barcode](https://github.com/ocicl/cl-pslib-barcode/blob/master/README.org)

---


## clqr

**System Names:** `clqr`, `clqr/cli`

**Purpose:** Pure Common Lisp, ISO/IEC 18004 conformant QR code encoder.

**Why Use It:**
- **Pure Lisp Encoder**: Computes the whole QR symbol, including Reed-Solomon error correction and masking, in portable Common Lisp
- **Wide Coverage**: Supports Model 2 and Micro QR, versions 1-40 and error correction levels L, M, Q and H
- **Mixed Modes**: Numeric, Alphanumeric, Byte and Kanji modes with optimal mixed-mode segmentation, plus ECI
- **Model and Display**: Separates the abstract QR symbol from renderers and ships a command line driver

**Best For:** Generating QR codes from Lisp or the command line without external dependencies in the core.

**Upstream:** [Project source](https://github.com/lispnik/clqr)

**ocicl recipes:** [clqr](https://github.com/ocicl/clqr/blob/main/README.org)

**ocicl registry names:** `clqr`, `clqr/cli`

---
