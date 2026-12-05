# Text: Unicode

7 libraries

---

## uax-15

**System Name:** `uax-15`

**Purpose:** Unicode normalization using NFC, NFD, NFKC, NFKD per Unicode Standard Annex #15.

**Why Use It:**
- **Unicode 15 Support**: Updated for Unicode 15
- **Four Normalization Methods**: :nfc, :nfd, :nfkc, :nfkd
- **Portable**: Tested on SBCL, CCL, ECL, CLISP, ABCL, Allegro, CMUCL
- **Simple API**: (normalize string method)
- **Standards Compliance**: Validated against Unicode NormalizationTest.txt

**Best For:** Unicode text normalization, internationalization, text comparison, standards compliance.

**Note:** Fork of Takeru Ohta's 2010 work. Future RFC 8264/7564 support planned.

**ocicl recipes:** [uax-15](https://github.com/ocicl/uax-15/blob/master/README.org)

**ocicl registry names:** `uax-15`

---


## cl-emoji

**System Name:** `cl-emoji`

**Purpose:** Provides Unicode emoji characters with multiple access methods.

**Why Use It:**
- **Emoji 5.0 Support**: Unicode 10.0 emoji including newer additions
- **Multiple Access**: By codepoint, name, annotation, or Slack-style alpha codes
- **Searchable**: Query by group, subgroup, or annotation with apropos functions

**Best For:** Chat applications, social media tools, text processing with emoji.

**Note:** MIT License (src), Unicode License (data).

**ocicl recipes:** [cl-emoji](https://github.com/ocicl/cl-emoji/blob/master/README.org)

**ocicl registry names:** `cl-emoji`

---


## cl-unac

**System Name:** `cl-unac`

**Purpose:** CFFI bindings to libunac for Unicode character decomposition and accent removal.

**Why Use It:**
- **Accent Removal**: Convert accented characters to ASCII equivalents
- **Unicode Normalization**: Decompose Unicode characters
- **Native Performance**: Uses C library libunac
- **Simple API**: Easy-to-use interface

**Best For:** Text search normalization, accent-insensitive comparison, data cleanup.

**Note:** Unlicense. Requires libunac system library installed.

**ocicl recipes:** [cl-unac](https://github.com/ocicl/cl-unac/blob/master/README.org)

**ocicl registry names:** `cl-unac`

---


## cl-unicode

**System Name:** `cl-unicode`

**Purpose:** Portable Unicode library providing character properties and case mapping.

**Why Use It:**
- **Complete Unicode Support**: Full Unicode character database
- **Character Properties**: Access to all Unicode properties
- **Case Mapping**: Proper Unicode-aware case conversion
- **Portable**: Works across CL implementations

**Best For:** Unicode text processing, internationalization, character analysis.

**Note:** BSD license by Edi Weitz. Comprehensive Unicode utilities.

**ocicl recipes:** [cl-unicode](https://github.com/ocicl/cl-unicode/blob/main/README.org)

**ocicl registry names:** `cl-unicode`

---


## uax-14

**System Name:** `uax-14`

**Purpose:** Implementation of the Unicode Standards Annex #14's line breaking algorithm.

**Why Use It:**
- **Line Breaking**: Unicode-compliant line breaking
- **Text Layout**: Proper text wrapping and breaking
- **Unicode Standard**: Follows UAX #14 specification
- **Internationalization**: Correct line breaking for all languages
- **Documentation**: Comprehensive documentation support
- **zlib License**: Permissive licensing

**Best For:** Text rendering systems, terminal emulators, or any application requiring proper Unicode line breaking.

**ocicl recipes:** [uax-14](https://github.com/ocicl/uax-14/blob/master/README.org)

**ocicl registry names:** `uax-14`

---


## reckless-utf8

**System Name:** `reckless-utf8`

**Purpose:** Reckless-utf8 is about the only way to encode/decode UTF-8 (strictly according to RFC-3629) without memory allocation (or calling into babel's internals).

**Why Use It:**
- **No Allocation**: Encodes and decodes UTF-8 without memory allocation, filling buffers you already hold
- **In-Place Validation**: Validation of octets is done in place with no new heap storage
- **Named Conditions**: Bound errors and ill-formed sequences are signalled by their own named conditions
- **RFC 3629 Conformance**: Written because the author found no alternative conforming to RFC 3629 without fresh-string decoding

**Best For:** Code that decodes UTF-8 repeatedly and wants to avoid garbage collector pressure.

**Upstream:** [Project source](https://github.com/hckiang/reckless-utf8)

**ocicl recipes:** [reckless-utf8](https://github.com/ocicl/reckless-utf8/blob/main/README.org)

**ocicl registry names:** `reckless-utf8`

---


## uax-9

**System Name:** `uax-9`

**Purpose:** Implementation of the Unicode Standards Annex #9's bidirectional text algorithm.

**Upstream:** [Project source](https://codeberg.org/shinmera/uax-9)

**ocicl recipes:** [uax-9](https://github.com/ocicl/uax-9/blob/master/README.org)

**ocicl registry names:** `uax-9`

---
