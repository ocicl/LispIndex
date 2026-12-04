# Utilities: UUID

4 libraries

---

## cl-frugal-uuid

**System Name:** `frugal-uuid`

**Purpose:** UUID library with zero dependencies supporting RFC 9562.

**Why Use It:**
- **Comprehensive**: Supports UUID versions 1-8 including new RFC 9562 versions
- **Minimal**: No external dependencies for basic UUID operations
- **Type Conversions**: Bidirectional conversion with local-time, periods, frugal-uuid types

**Best For:** Generating unique identifiers, distributed systems, database keys.

**Note:** MIT License. Tested on SBCL, CCL, ECL.

**ocicl recipes:** [cl-frugal-uuid](https://github.com/ocicl/cl-frugal-uuid/blob/master/README.org)

**ocicl registry names:** `frugal-uuid`

---


## random-uuid

**System Name:** `random-uuid`

**Purpose:** Provides an efficient implementation of RFC-4122 UUID version 4.

**Upstream:** [Project source](https://github.com/mfiano/random-uuid)

**ocicl recipes:** [random-uuid](https://github.com/ocicl/random-uuid/blob/master/README.org)

**ocicl registry names:** `random-uuid`

---


## unicly

**System Name:** `unicly`

**Purpose:** Common Lisp implementation of RFC 4122 -- not unlike UUID.

**Upstream:** [Project source](https://github.com/mon-key/unicly)

**ocicl recipes:** [unicly](https://github.com/ocicl/unicly/blob/master/README.org)

---


## uuidv7

**System Name:** `uuidv7`

**Purpose:** A Common Lisp implementation for UUIDv7.

**Upstream:** [Project source](https://github.com/pseudomata/uuidv7.lisp)

**ocicl recipes:** [uuidv7](https://github.com/ocicl/uuidv7/blob/master/README.org)

---
