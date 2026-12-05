# Data-Formats: MIME

6 libraries

---

## trivial-mimes

**System Name:** `trivial-mimes`

**Purpose:** MIME type detection from file extensions.

**Why Use It:**
- **MIME Detection**: Determine MIME types from filenames
- **Simple**: Straightforward API
- **By Shinmera**: Quality Shirakumo library

**Best For:** Getting MIME types for files.

**Note:** Repository moved to Codeberg.

**ocicl recipes:** [trivial-mimes](https://github.com/ocicl/trivial-mimes/blob/master/README.org)

**ocicl registry names:** `trivial-mimes`

---


## cl-mime

**System Name:** `cl-mime`

**Purpose:** Library for reading and printing MIME content with encoding conversion.

**Why Use It:**
- **MIME Operations**: Read and print MIME content with automatic encoding handling
- **Encoding Conversion**: Automatic conversion between 7bit, quoted-printable and base64 encodings
- **Base64/QP Support**: Built-in support via cl-base64 and cl-qprint libraries
- **Content Handling**: Parse and generate MIME messages programmatically

**Best For:** Email processing, MIME message parsing, content encoding/decoding operations.

**Note:** Original repository no longer maintained; maintained fork available at github.com/40ants/cl-mime. MIT License.

**ocicl recipes:** [cl-mime](https://github.com/ocicl/cl-mime/blob/master/README.org)

**ocicl registry names:** `cl-mime`

---


## cl-mime-from-string

**System Name:** `cl-mime-from-string`

**Purpose:** Single-function library to determine MIME type from file extension.

**Why Use It:**
- **Simple API**: One function to get MIME type from filename
- **Extension Mapping**: Maps file extensions to proper MIME types
- **Default Handling**: Configurable default return value for unknown extensions
- **Single Purpose**: Single function returning the mime-type for a string's extension

**Best For:** Web servers, file upload handlers, content-type detection in HTTP applications.

**Note:** MIT License.

**ocicl recipes:** [cl-mime-from-string](https://github.com/ocicl/cl-mime-from-string/blob/master/README.org)

**ocicl registry names:** `cl-mime-from-string`

---


## cl-mimeparse

**System Name:** `cl-mimeparse`

**Purpose:** Library for parsing MIME types with Common Lisp flavor.

**Why Use It:**
- **MIME Type Parsing**: Parse and analyze MIME type strings
- **Content Negotiation**: Useful for HTTP content negotiation
- **Standard Compliance**: Inspired by mimeparse specification
- **Quality Values**: Handle quality values and parameters in MIME types

**Best For:** HTTP servers, REST APIs, content negotiation implementations.

**Note:** MIT License.

**ocicl recipes:** [cl-mimeparse](https://github.com/ocicl/cl-mimeparse/blob/master/README.org)

**ocicl registry names:** `cl-mimeparse`

---


## media-types

**System Name:** `media-types`

**Purpose:** Library for querying and comparing media types (MIME types).

**Why Use It:**
- **File Extension Mapping**: Convert between file extensions and media types
- **Sophisticated Comparison**: Understands media type hierarchies and structured syntax suffixes
- **Parameter Support**: Handles media type parameters correctly
- **Wildcard Matching**: Supports `*/*` and `text/*` patterns
- **HTTP Integration**: Handles `q` parameter for content negotiation
- **Apache Database**: Uses mime.types from Apache sources

**Best For:** Web applications, HTTP servers, content negotiation, file type detection.

**ocicl recipes:** [media-types](https://github.com/ocicl/media-types/blob/master/README.org)

**ocicl registry names:** `media-types`

---


## rfc2388-binary

**System Name:** `rfc2388-binary`

**Purpose:** Parses RFC 2388 multipart form data with binary input.

**Upstream:** [Project source](https://gitlab.common-lisp.net/ucw/rfc2388-binary)

**ocicl recipes:** [rfc2388-binary](https://github.com/ocicl/rfc2388-binary/blob/master/README.org)

**ocicl registry names:** `rfc2388-binary`

---
