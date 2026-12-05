# Security: Sanitization

3 libraries

---

## cl-sanitize

**System Name:** `sanitize`

**Purpose:** Whitelist-based Common Lisp HTML sanitizer.

**Why Use It:**
- **Whitelist Sanitizing**: Removes all HTML not in a list of acceptable elements and attributes
- **Port of Sanitize**: Common Lisp port of the Ruby Sanitize library

**Best For:** Cleaning HTML strings from untrusted sources against an allowlist.

**Note:** Requires cl-libxml2.

**Upstream:** [Project source](https://github.com/archimag/cl-sanitize)

**ocicl recipes:** [cl-sanitize](https://github.com/ocicl/cl-sanitize/blob/master/README.org)

**ocicl registry names:** `sanitize`

---


## cl-sanitize-html

**System Name:** `sanitize-html`

**Purpose:** OWASP-style HTML sanitization for safely rendering untrusted HTML content.

**Why Use It:**
- **Whitelist-Based**: Only explicitly allowed tags and attributes pass through
- **XSS Prevention**: Blocks script tags, event handlers, javascript: URLs, and other attack vectors
- **Multiple Policies**: Default, Strict, and Email policies included out of the box
- **CSS Sanitization**: Optional CSS property filtering for email content
- **Safe Defaults**: Automatically adds `rel="noopener noreferrer"` and `target="_blank"` to links
- **Custom Policies**: Create your own policies with `make-policy`
- **Well-Tested**: Comprehensive test suite covering OWASP attack vectors

**Best For:** Web applications rendering user-generated HTML, email HTML viewers, CMS/wiki/notes apps, any system that accepts untrusted HTML input.

**Note:** Built on Plump HTML parser. Comparable to bleach (Python), ammonia (Rust), bluemonday (Go). See also: Web/HTML.

**ocicl recipes:** [cl-sanitize-html](https://github.com/ocicl/cl-sanitize-html/blob/master/README.org)

**ocicl registry names:** `sanitize-html`

---


## trivial-sanitize

**System Name:** `trivial-sanitize`

**Purpose:** Clean html strings: "<a>foo</a>" → "foo".

**Upstream:** [Project source](https://notabug.org/cage/trivial-sanitize)

**ocicl recipes:** [trivial-sanitize](https://github.com/ocicl/trivial-sanitize/blob/master/README.org)

**ocicl registry names:** `trivial-sanitize`

---
