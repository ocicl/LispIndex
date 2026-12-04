# Web: Encoding

2 libraries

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


## html-encode

**System Name:** `html-encode`

**Purpose:** Library for encoding text in HTML entity encoding and other web-safe encodings.

**Why Use It:**
- **XSS Prevention**: Encode user input to prevent cross-site scripting attacks
- **HTML Entities**: Convert special characters to HTML entities (&lt; &gt; &amp; etc.)
- **Web-Safe Encoding**: Multiple encoding schemes for different contexts
- **Simple API**: Straightforward encoding functions

**Best For:** Web security, HTML generation, user input sanitization, template engines.

**Note:** MIT license.

**ocicl recipes:** [html-encode](https://github.com/ocicl/html-encode/blob/master/README.org)

**ocicl registry names:** `html-encode`

---
