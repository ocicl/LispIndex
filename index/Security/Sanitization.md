# Security: Sanitization

1 libraries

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

---

