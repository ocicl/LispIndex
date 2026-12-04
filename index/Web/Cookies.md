# Web: Cookies

2 libraries

---

## cl-cookie

**System Name:** `cl-cookie`

**Purpose:** HTTP cookie manager for Common Lisp.

**Why Use It:**
- **Cookie Management**: Parse, create, and manage HTTP cookies
- **Cookie Jar**: Container for multiple cookies
- **Set-Cookie Parsing**: Parse Set-Cookie headers
- **Serialization**: Write cookie headers
- **Attribute Support**: All cookie attributes (secure, httponly, samesite, etc.)
- **Sanity Checking**: Validates cookie attributes
- **Comparison**: `cookie=` and `cookie-equal` functions

**Best For:** HTTP clients, web frameworks, cookie handling.

**Note:** Used by Dexador and other HTTP libraries for cookie management.

**ocicl recipes:** [cl-cookie](https://github.com/ocicl/cl-cookie/blob/master/README.org)

**ocicl registry names:** `cl-cookie`

---


## rfc2109

**System Name:** `rfc2109`

**Purpose:** Implements HTTP cookie handling for RFC 2109.

**Upstream:** [Project source](https://gitlab.common-lisp.net/rfc2109/rfc2109)

**ocicl recipes:** [rfc2109](https://github.com/ocicl/rfc2109/blob/master/README.org)

**ocicl registry names:** `rfc2109`

---
