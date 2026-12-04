# Web: URI

8 libraries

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


## cl-match-patterns

**System Name:** `cl-match-patterns`

**Purpose:** Parses and matches browser extension URL match patterns.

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


## ningle-actions

**System Name:** `ningle-actions`

**Purpose:** Ningle-actions is a ningle extension for hypermedia-driven apps that keeps page URLs and partial-update URLs in separate namespaces.

**Upstream:** [Project source](https://github.com/skyizwhite/ningle-actions)

**ocicl recipes:** [ningle-actions](https://github.com/ocicl/ningle-actions/blob/main/README.org)

**ocicl registry names:** `ningle-actions`

---


## percent-encoding

**System Name:** `percent-encoding`

**Purpose:** RFC 3986 percent-encoding library.

**Upstream:** [Project source](https://github.com/llibra/percent-encoding)

**ocicl recipes:** [percent-encoding](https://github.com/ocicl/percent-encoding/blob/master/README.org)

**ocicl registry names:** `percent-encoding`

---


## purl

**System Name:** `purl`

**Purpose:** Provides a parser and defines a type for URLs as specified in RFC1738.

**Upstream:** [Project source](https://github.com/eugeneia/purl)

**ocicl recipes:** [purl](https://github.com/ocicl/purl/blob/master/README.org)

**ocicl registry names:** `purl`

---


## raven

**System Names:** `foo.lisp.raven`, `foo.lisp.lack-middleware-raven`

**Purpose:** URL router for Clack applications.

**Upstream:** [Project source](https://github.com/lisplizards/raven)

**ocicl recipes:** [raven](https://github.com/ocicl/raven/blob/master/README.org)

---
