# Data-Formats: Binary-to-Text

10 libraries

---

## base64

**System Name:** `base64`

**Purpose:** Simple Base64 encoding and decoding implementation.

**Why Use It:**
- **Base64 Support**: Encode and decode Base64 data
- **Simple API**: Straightforward `base64-encode` and `base64-decode` functions
- **String-Based**: Works with strings
- **Lightweight**: Minimal, focused implementation

**Best For:** Applications needing simple Base64 encoding/decoding, particularly for text data.

**ocicl recipes:** [base64](https://github.com/ocicl/base64/blob/master/README.org)

**ocicl registry names:** `base64`

---


## cl-qprint

**System Name:** `cl-qprint`

**Purpose:** Quoted-printable encoding (RFC 2045).

**Why Use It:**
- **RFC 2045**: Standards-compliant quoted-printable encoding
- **Email**: Essential for MIME email encoding
- **Maintained**: Actively maintained version with bug fixes
- **API Documentation**: Good API docs available

**Best For:** Email applications and MIME encoding.

**ocicl recipes:** [cl-qprint](https://github.com/ocicl/cl-qprint/blob/master/README.org)

**ocicl registry names:** `cl-qprint`

---


## cl-base64

**System Name:** `cl-base64`

**Purpose:** Base64 encoding and decoding with URI support.

**Why Use It:**
- **Base64**: Standard Base64 encoding/decoding
- **URI Support**: Handles URI-safe Base64
- **Fast**: Efficient implementation
- **Portable**: Works across implementations
- **BSD License**: Permissive licensing

**Best For:** Base64 encoding/decoding.

**Note:** Essential for binary-to-text encoding.

**ocicl recipes:** [cl-base64](https://github.com/ocicl/cl-base64/blob/main/README.org)

**ocicl registry names:** `cl-base64`

---


## binascii

**System Name:** `binascii`

**Purpose:** Library of ASCII encoding schemes for converting binary data to ASCII text formats.

**Why Use It:**
- **Multiple Encodings**: Supports base64, base32, base32hex, base16, base85 (Adobe PDF/PostScript), and ascii85 (git)
- **RFC 4648 Compliance**: Implements encodings as specified in RFC 4648 standard
- **Fast Implementation**: Designed for performance with documented, well-tested implementations
- **Email/HTTP Support**: Essential for email attachments, HTTP data encoding, and XML binary data embedding
- **Comprehensive Testing**: Includes extensive test suite with test vectors for each encoding format

**Best For:** Email protocol implementation (MIME encoding), HTTP binary data transfer, XML/JSON binary data embedding, encoding binary patches for version control, and any application requiring binary-to-text conversion.

**Note:** BSD-style License. Author: Nathan Froyd. No external dependencies. Version 1.0. Each encoding has corresponding encode/decode functions. Suitable for both streaming and one-shot conversions.

**ocicl recipes:** [binascii](https://github.com/ocicl/binascii/blob/master/README.org)

**ocicl registry names:** `binascii`

---


## cl-base32

**System Name:** `cl-base32`

**Purpose:** Library for encoding and decoding bytes to/from base32 strings per RFC 4648.

**Why Use It:**
- **URL-Safe Encoding**: Base32 alphabet requires no URL encoding for use in URLs
- **RFC 4648 Standard**: Standards-compliant implementation
- **Portable**: Designed for maximum portability across implementations and platforms
- **Simple API**: Straightforward encode/decode functions

**Best For:** Generating URL-safe identifiers, encoding binary data for URLs, and applications needing case-insensitive encoding.

**Note:** License unspecified. Known to work on CCL and SBCL on Mac OS X. Home page at haphazardhouse.net. Report portability issues to maintainer.

**ocicl recipes:** [cl-base32](https://github.com/ocicl/cl-base32/blob/master/README.org)

**ocicl registry names:** `cl-base32`

---


## cl-base58

**System Name:** `cl-base58`

**Purpose:** Implementation of base58 encoding algorithm used by Bitcoin and cryptocurrencies.

**Why Use It:**
- **Reduced Alphabet**: Excludes similar-looking characters (0, O, I, l) to prevent confusion
- **Bitcoin Compatible**: Uses same encoding as Bitcoin addresses
- **Encode and Decode**: Bidirectional conversion between strings and base58
- **Tested**: Encoded strings verified against Gavin Andresen's Python implementation

**Best For:** Cryptocurrency applications, Bitcoin address handling, encoding identifiers that humans will manually type or read.

**Note:** MIT license. Carbon copy of Gavin Andresen's Python implementation. Simple API with encode/decode functions. Tests use proven correct reference data.

**ocicl recipes:** [cl-base58](https://github.com/ocicl/cl-base58/blob/main/README.org)

**ocicl registry names:** `cl-base58`

---


## qbase64

**System Name:** `qbase64`

**Purpose:** Fast and flexible base64 encoder and decoder.

**Why Use It:**
- **Performance**: Optimized for speed
- **Streaming**: Gray streams support for efficient large data handling
- **Flexible**: Multiple encoding/decoding options
- **URL-Safe**: Support for URL-safe base64 variants
- **Line Breaking**: Configurable line breaking for MIME compatibility
- **No C Dependencies**: Pure Lisp implementation
- **BSD License**: 3-Clause BSD license

**Best For:** Web applications, email systems, data encoding/decoding, or any project requiring fast base64 operations.

**ocicl recipes:** [qbase64](https://github.com/ocicl/qbase64/blob/master/README.org)

**ocicl registry names:** `qbase64`

---


## s-base64

**System Name:** `s-base64`

**Purpose:** Common Lisp Base64 encoding and decoding implementation.

**Why Use It:**
- **Base64 Support**: Encode and decode Base64 data
- **Standard Compliance**: Implements standard Base64 encoding
- **Simple API**: Straightforward encoding/decoding functions
- **LLGPL License**: Lisp Lesser General Public License
- **Mature Library**: Part of the S-* family of libraries

**Best For:** Applications requiring Base64 encoding/decoding for data transmission, storage, or API communication.

**ocicl recipes:** [s-base64](https://github.com/ocicl/s-base64/blob/master/README.org)

**ocicl registry names:** `s-base64`

---


## cl-morse

**System Name:** `cl-morse`

**Purpose:** Encodes and decodes Morse code.

**Why Use It:**
- **Two-Way Translation**: Translates text to Morse code and back, ignoring case
- **Slash Separators**: Letters end with `/`, a space is `/` and a full stop is `//`
- **Error Restart**: Signals an error on unknown characters and provides a restart to continue with the next one

**Best For:** Simple text to Morse code conversion.

**Note:** Version 0.1.0 supports only letters, spaces and a full stop.

**Upstream:** [Project source](https://github.com/em7/cl-morse)

**ocicl recipes:** [cl-morse](https://github.com/ocicl/cl-morse/blob/master/README.org)

**ocicl registry names:** `cl-morse`

---


## trivial-yenc

**System Name:** `trivial-yenc`

**Purpose:** Common lisp tools for decoding yenc messages.

**Why Use It:**
- **yEnc Decoding**: Decodes yEnc-encoded files and message parts
- **Single Entry Point**: `decode-part` takes a binary input stream and an output directory
- **Header Parsing**: Skips message headers and parses `=ybegin` and `=ypart` lines
- **Multipart Support**: Decodes multipart binaries such as the bundled joystick.jpg example

**Best For:** Best for decoding yEnc binaries, such as articles fetched from Usenet.

**Upstream:** [Project source](https://github.com/stacksmith/trivial-yenc)

**ocicl recipes:** [trivial-yenc](https://github.com/ocicl/trivial-yenc/blob/master/README.org)

**ocicl registry names:** `trivial-yenc`

---
