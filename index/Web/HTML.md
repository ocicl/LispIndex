# Web: HTML

2 libraries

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

---

## cl-sanitize-html

**System Name:** `sanitize-html`

**Purpose:** OWASP-style HTML sanitization for safely rendering untrusted HTML content.

**Why Use It:**
- **Whitelist-Based**: Only explicitly allowed tags and attributes pass through
- **XSS Prevention**: Blocks script tags, event handlers, javascript: URLs, and other attack vectors
- **Multiple Policies**: Default, Strict, and Email policies included
- **CSS Sanitization**: Optional CSS property filtering for email content
- **Safe Defaults**: Auto-adds `rel="noopener noreferrer"` to links
- **Custom Policies**: Create your own with `make-policy`

**Best For:** Web applications rendering user-generated HTML, email viewers, CMS/wiki/notes apps.

**Note:** Built on Plump. See also: Security/Sanitization.

---


