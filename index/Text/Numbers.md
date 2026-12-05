# Text: Numbers

6 libraries

---

## parse-number

**System Name:** `parse-number`

**Purpose:** Parse strings into Common Lisp number types without using the reader.

**Why Use It:**
- **Safe Parsing**: Parse numbers without reader security issues
- **Multiple Types**: Parse integers, floats, rationals
- **Radix Support**: Support for different radices
- **Range Specification**: `:start` and `:end` parameters
- **Error Handling**: Signals `invalid-number` condition
- **Simple API**: `parse-number`, `parse-real-number`, etc.

**Best For:** Parsing numbers from untrusted input safely.

**Note:** Standard utility for safe number parsing.

**ocicl recipes:** [parse-number](https://github.com/ocicl/parse-number/blob/master/README.org)

**ocicl registry names:** `parse-number`

---


## parse-float

**System Name:** `parse-float`

**Purpose:** Parse floating-point values from strings with full control.

**Why Use It:**
- **parse-float**: Like parse-integer but for floats
- **Radix Support**: Parse in different bases (2-36)
- **Custom Characters**: Configurable decimal and exponent chars
- **Type Specification**: Control output float type
- **Junk Handling**: Optional junk-allowed parameter
- **Start/End**: Parse substrings

**Best For:** Parsing numeric data, reading configuration files, data import.

**Note:** Mimics parse-integer API. Portable across implementations.

**ocicl recipes:** [parse-float](https://github.com/ocicl/parse-float/blob/master/README.org)

**ocicl registry names:** `parse-float`

---


## arabic-numeral

**System Name:** `arabic-numeral`

**Purpose:** Convert between Arabic numerals and Roman numerals.

**Why Use It:**
- **Bidirectional**: Convert Arabic to Roman and Roman to Arabic
- **Roman Numeral Support**: Parse and generate valid Roman numerals
- **Number Formatting**: Generate Roman numerals for pagination, outlines, dates
- **Validation**: Validate Roman numeral strings

**Best For:** Document formatting, pagination, historical data, educational tools.

**Note:** Simple focused library for Roman numeral conversion.

---


## jp-numeral

**System Name:** `jp-numeral`

**Purpose:** A printer for Japanese numerals.

**Why Use It:**
- **Japanese Numbers**: Convert numbers to Japanese numeral representation
- **Internationalization**: Support for Japanese localization
- **Encoding Support**: Babel integration for character encoding
- **Utility**: Useful for Japanese language applications

**Best For:** Japanese localization, number formatting, internationalization.

**Note:** Licensed under MIT. Author: YOKOTA Yuki. Requires alexandria and babel.

**ocicl recipes:** [jp-numeral](https://github.com/ocicl/jp-numeral/blob/master/README.org)

**ocicl registry names:** `jp-numeral`

---


## quaviver

**System Name:** `quaviver`

**Purpose:** A portable and extensible floating point base conversion and string library.

**Why Use It:**
- **Base Conversion**: Implements algorithms for changing the base (radix) of floating point numbers
- **Number I/O**: Provides parsing, reading and writing of numbers in various formats via the QUAVIVER/STREAM package
- **Style Selection**: Functions take a `:STYLE` keyword to select the overall number format, such as `:BLUB` or `:C89`
- **Binary Encoding**: Includes utilities for encoding floating point numbers into formats like binary32

**Best For:** Code that needs control over how floating point numbers are converted, printed and parsed.

**Upstream:** [Project source](https://github.com/s-expressionists/Quaviver)

**ocicl recipes:** [quaviver](https://github.com/ocicl/quaviver/blob/master/README.org)

**ocicl registry names:** `quaviver`

---


## read-number

**System Name:** `read-number`

**Purpose:** Reading numbers from an input stream without using the Lisp reader.

**Why Use It:**
- **Reader-Free Parsing**: Reads numbers from an input stream without using the Lisp reader
- **Integers And Floats**: `read-integer` and `read-float` read integers and floating-point numbers
- **Read-Like Arguments**: Optional stream, `eof-error-p`, `eof-value` and `recursivep` arguments behave similar to `read`
- **Configurable Syntax**: Keywords control sign conventions, group separators, radix, decimal point and exponent markers

**Best For:** Parsing numbers from streams with controllable syntax, without invoking the Lisp reader.

**Upstream:** [Project source](https://github.com/ralph-schleicher/read-number)

**ocicl recipes:** [read-number](https://github.com/ocicl/read-number/blob/master/README.org)

**ocicl registry names:** `read-number`

---
