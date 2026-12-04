# Text: Encodings

6 libraries

---

## babel

**System Name:** `babel`

**Purpose:** Character encoding/decoding library (charset conversion).

**Why Use It:**
- **Encoding Conversion**: Convert between character encodings (UTF-8, Latin-1, etc.)
- **Pure Lisp**: No external dependencies like libiconv
- **Performance**: Optimized for good performance
- **Reusable**: Interface for conversions between different data types
- **String/Octets**: Built-in converters for strings and byte vectors
- **Extensible**: Easy to add converters for other data types

**Best For:** Any application dealing with text encoding/decoding, especially internationalization.

**Note:** One of the fundamental libraries in the CL ecosystem for encoding handling.

**ocicl recipes:** [babel](https://github.com/ocicl/babel/blob/main/README.org)

**Additional ASDF systems:** `babel-streams`

**ocicl registry names:** `babel`, `babel-streams`

---


## trivial-utf-8

**System Name:** `trivial-utf-8`

**Purpose:** Minimal UTF-8 encoding and decoding library.

**Why Use It:**
- **UTF-8 Encoding**: String to UTF-8 bytes
- **UTF-8 Decoding**: UTF-8 bytes to string
- **Lightweight**: Minimal implementation
- **Portable**: Pure Common Lisp
- **Simple API**: `string-to-utf-8-bytes`, `utf-8-bytes-to-string`

**Best For:** Simple UTF-8 encoding/decoding needs.

**Note:** For when you don't need Babel's full power.

**ocicl recipes:** [trivial-utf-8](https://github.com/ocicl/trivial-utf-8/blob/master/README.org)

**ocicl registry names:** `trivial-utf-8`

---


## cl-iconv

**System Name:** `cl-iconv`

**Purpose:** Common Lisp bindings for iconv character encoding conversion.

**Why Use It:**
- **Encoding Conversion**: Convert between character encodings
- **Many Formats**: Support for hundreds of encodings
- **System Integration**: Use system iconv library

**Best For:** Text processing, encoding conversion, legacy data handling.

**Note:** CFFI bindings to libiconv.

**ocicl recipes:** [cl-iconv](https://github.com/ocicl/cl-iconv/blob/master/README.org)

**Additional ASDF systems:** `iconv`

**ocicl registry names:** `iconv`

---


## cl-scsu

**System Name:** `cl-scsu`

**Purpose:** Standard Compression Scheme for Unicode implementation.

**Why Use It:**
- **Unicode Compression**: Efficient compression of Unicode text
- **SCSU Standard**: Implements Unicode Technical Report #6
- **Bidirectional**: Both encoding and decoding support
- **Japanese Support**: Optimized for CJK character compression
- **Streaming API**: Process data incrementally with state objects

**Best For:** Unicode text compression, multilingual data storage, bandwidth optimization.

**Note:** MIT License. Effective for texts with repeated Unicode ranges.

**ocicl recipes:** [cl-scsu](https://github.com/ocicl/cl-scsu/blob/master/README.org)

**ocicl registry names:** `cl-scsu`

---


## cl-rfc2047

**System Name:** `cl-rfc2047`

**Purpose:** Email header encoding method implementation per RFC 2047.

**Why Use It:**
- **Email Headers**: Encode/decode email header values
- **RFC 2047 Compliance**: Standard email header encoding
- **International Text**: Handle non-ASCII in email headers

**Best For:** Email processing, MIME handling, email clients, mail servers.

**Note:** Originally by Christian Haselbach. API documentation available.

**ocicl recipes:** [cl-rfc2047](https://github.com/ocicl/cl-rfc2047/blob/master/README.org)

**ocicl registry names:** `cl-rfc2047`

---


## inquisitor

**System Name:** `inquisitor`

**Purpose:** Encoding/end-of-line detection and external-format abstraction for Common Lisp.

**Why Use It:**
- **Encoding Detection**: Automatically detect file encoding
- **EOL Detection**: Detect line ending style
- **External Format**: Abstract external-format across implementations
- **Charset Detection**: UTF-8, Shift-JIS, EUC-JP, ISO-8859-1, etc.
- **Portable**: Works across CL implementations
- **File Reading**: Smart file opening with correct encoding

**Best For:** Text file processing, internationalization, encoding conversion, portable text I/O.

**Note:** Licensed under MIT. Author: Shinichi Tanaka. DFA-based encoding detection.

**ocicl recipes:** [inquisitor](https://github.com/ocicl/inquisitor/blob/master/README.org)

**ocicl registry names:** `inquisitor`

---
