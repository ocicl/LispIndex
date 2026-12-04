# Parsing: S-Expressions

4 libraries

---

## read-as-string

**System Name:** `read-as-string`

**Purpose:** Reading S-Expression string from stream.

**Why Use It:**
- **String Reading**: Read S-expressions as strings without evaluation
- **Named Readtables**: Clean integration via named-readtables
- **Core Reader**: Built on core-reader utilities
- **Safe Reading**: Get raw string representation of forms
- **Macro Development**: Useful for macro and reader macro development
- **MIT License**: Permissive licensing

**Best For:** Developing reader macros, code analysis tools, or applications that need to capture S-expressions as strings.

**ocicl recipes:** [read-as-string](https://github.com/ocicl/read-as-string/blob/master/README.org)

**ocicl registry names:** `read-as-string`

---


## cl-spath

**System Name:** `spath`

**Purpose:** A Common Lisp library for running search queries against s-expressions.

**Upstream:** [Project source](https://github.com/svetlyak40wt/cl-spath)

**ocicl recipes:** [cl-spath](https://github.com/ocicl/cl-spath/blob/master/README.org)

---


## polisher

**System Name:** `polisher`

**Purpose:** Infix notation to S-expression (Polish notation) translator for Common Lisp.

**Upstream:** [Project source](https://github.com/mrcdr/polisher)

**ocicl recipes:** [polisher](https://github.com/ocicl/polisher/blob/master/README.org)

**ocicl registry names:** `polisher`

---


## safe-read

**System Name:** `safe-read`

**Purpose:** A variant of READ secure against internbombing, excessive input and macro characters.

**Upstream:** [Project source](https://github.com/phoe/safe-read)

**ocicl recipes:** [safe-read](https://github.com/ocicl/safe-read/blob/master/README.org)

**ocicl registry names:** `safe-read`

---
