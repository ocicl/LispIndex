# Web: HTML

4 libraries

---

## markup

**System Name:** `markup`

**Purpose:** Write HTML directly inside Common Lisp code with familiar HTML syntax.

**Why Use It:**
- **HTML-Like Syntax**: Write `<h1>hello</h1>` directly in Lisp code
- **Copy-Paste Friendly**: Paste HTML snippets from web without transformation
- **Reader Macro**: Integrates via reader macro system
- **Lisp Escaping**: `,()` and `,@()` to embed Lisp expressions
- **Custom Tags**: deftag for reusable HTML components
- **Production Ready**: Used on Screenshotbot and other sites

**Best For:** Web development, template generation, HTML-heavy applications.

**Note:** Alternative to CL-WHO. Similar to JSX/XHP. Focuses on developer productivity.

**ocicl recipes:** [markup](https://github.com/ocicl/markup/blob/master/README.org)

**ocicl registry names:** `markup`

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


## whofields

**System Name:** `whofields`

**Purpose:** HTML field rendering and input validation utilities written in Common Lisp.

**Upstream:** [Project source](https://github.com/michaeljforster/whofields)

**ocicl recipes:** [whofields](https://github.com/ocicl/whofields/blob/master/README.org)

**ocicl registry names:** `whofields`

---


## XHTMLambda

**System Name:** `xhtmlambda`

**Purpose:** (X)HTMΛ is yet another (X)HTML library which emphasizes programmability and user-friendliness.

**Upstream:** [Project source](https://gitlab.common-lisp.net/xhtmlambda/XHTMLambda)

**ocicl recipes:** [XHTMLambda](https://github.com/ocicl/XHTMLambda/blob/master/README.org)

**ocicl registry names:** `xhtmlambda`

---
