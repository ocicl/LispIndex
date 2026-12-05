# Web: URI

7 libraries

---

## quri

**System Name:** `quri`

**Purpose:** URI library implementing RFC 3986.

**Why Use It:**
- **Fast**: Much faster than PURI
- **RFC 3986**: Standards-compliant
- **No Implicit Encoding**: Explicit control over encoding/decoding
- **UTF-8**: Unicode character support
- **IPv6**: IPv6 hostname support
- **Userinfo**: Supports userinfo (e.g., `git@github.com`)
- **Byte Vectors**: Accepts byte vectors as input
- **URL Encoding Utilities**: `url-encode`, `url-decode`, etc.

**Best For:** URI/URL parsing and manipulation.

**Note:** Intended to replace PURI.

**ocicl recipes:** [quri](https://github.com/ocicl/quri/blob/master/README.org)

**ocicl registry names:** `quri`

---


## puri

**System Name:** `puri`

**Purpose:** Portable Universal Resource Identifier library (RFC 2396).

**Why Use It:**
- **RFC 2396**: Implements URI specification
- **Classic**: Long-standing URI library
- **Portable**: Works across many CL implementations
- **Franz-Based**: Based on Franz Inc's URI package
- **LLGPL**: Liberal license

**Best For:** URI parsing when you don't need QURI's modern features.

**Note:** QURI is more modern, but PURI is still widely used.

**ocicl recipes:** [puri](https://github.com/ocicl/puri/blob/main/README.org)

**ocicl registry names:** `puri`

---


## do-urlencode

**System Name:** `do-urlencode`

**Purpose:** Percent encoding (URL encoding) library.

**Why Use It:**
- **URL Encoding**: RFC-compliant percent encoding
- **URL Decoding**: Decode percent-encoded strings
- **UTF-8 Support**: Proper Unicode handling via Babel
- **Simple API**: Easy encode/decode functions

**Best For:** URL handling, HTTP clients, web applications, URI processing.

**Note:** By Daniel Rebelo de Oliveira. Percent encoding per RFC specifications.

**ocicl recipes:** [do-urlencode](https://github.com/ocicl/do-urlencode/blob/main/README.org)

**ocicl registry names:** `do-urlencode`

---


## cl-match-patterns

**System Name:** `cl-match-patterns`

**Purpose:** Parses and matches browser extension URL match patterns.

**Why Use It:**
- **Match Patterns**: Parses browser extension match patterns such as `*://*/*`
- **URL Matching**: `match` checks a URL against a parsed pattern
- **Error Reporting**: Signals `malformed-pattern` with an explanation
- **Web Engine Interop**: README suggests lightweight URL matching or interop with engines like WebKit

**Best For:** Matching URLs against WebExtensions-style patterns.

**Upstream:** [Project source](https://codeberg.org/aartaka/cl-match-patterns)

**ocicl recipes:** [cl-match-patterns](https://github.com/ocicl/cl-match-patterns/blob/master/README.org)

**ocicl registry names:** `cl-match-patterns`

---


## hu.dwim.uri

**System Name:** `hu.dwim.uri`

**Purpose:** URI handling library for Common Lisp.

**Upstream:** [Project source](https://github.com/hu-dwim/hu.dwim.uri)

**ocicl recipes:** [hu.dwim.uri](https://github.com/ocicl/hu.dwim.uri/blob/master/README.org)

**ocicl registry names:** `hu.dwim.uri`

---


## percent-encoding

**System Name:** `percent-encoding`

**Purpose:** RFC 3986 percent-encoding library.

**Why Use It:**
- **RFC 3986 Encoding**: Handles percent-encoding as defined in RFC 3986 and its varieties
- **Custom Test**: `encode` takes a `test` function that decides which octets need encoding, defaulting to `unreservedp`
- **Form Encoding**: The `www-form` option supports application/x-www-form-urlencoded style
- **Encoding Option**: Takes an `encoding` keyword for the character encoding

**Best For:** Best for encoding and decoding URL components in Common Lisp.

**Note:** Requires Anaphora and Babel.

**Upstream:** [Project source](https://github.com/llibra/percent-encoding)

**ocicl recipes:** [percent-encoding](https://github.com/ocicl/percent-encoding/blob/master/README.org)

**ocicl registry names:** `percent-encoding`

---


## purl

**System Name:** `purl`

**Purpose:** Provides a parser and defines a type for URLs as specified in RFC1738.

**Why Use It:**
- **URL Parser**: Parser for URLs as specified in RFC1738
- **URL Type**: Defines a type for URLs
- **Documented API**: Has separate API documentation

**Best For:** Best for parsing RFC1738 URLs into structured objects.

**Note:** Depends on maxpc and percent-encoding.

**Upstream:** [Project source](https://github.com/eugeneia/purl)

**ocicl recipes:** [purl](https://github.com/ocicl/purl/blob/master/README.org)

**ocicl registry names:** `purl`

---
