# Utilities: Identifiers

9 libraries

---

## uuid

**System Name:** `uuid`

**Purpose:** UUID generation implementing RFC 4122.

**Why Use It:**
- **RFC 4122**: Standards-compliant UUID generation
- **Multiple Versions**: Support for different UUID versions
- **Ironclad-Based**: Uses Ironclad for random generation
- **Simple**: Easy UUID generation

**Best For:** Generating UUIDs for identifiers.

**Note:** LLGPL licensed.

**ocicl recipes:** [uuid](https://github.com/ocicl/uuid/blob/master/README.org)

**ocicl registry names:** `uuid`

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


## cl-ksuid

**System Name:** `cl-ksuid`

**Purpose:** Generate and parse KSUIDs (K-Sortable Unique IDentifiers).

**Why Use It:**
- **Sortable IDs**: 20-byte IDs sortable by creation time
- **Timestamp-Based**: Includes 32-bit timestamp + 128-bit randomness
- **Short**: 27 character base62 encoding
- **UUID Alternative**: Sortable by creation second via 32-bit timestamp

**Best For:** Distributed systems, unique ID generation, sortable identifiers.

**Note:** Compatible with Segment's KSUID specification.

**ocicl recipes:** [cl-ksuid](https://github.com/ocicl/cl-ksuid/blob/master/README.org)

**ocicl registry names:** `cl-ksuid`

---


## DartsCLUUID

**System Name:** `darts.lib.uuid`

**Purpose:** Simple library to handle UUID values.

**Why Use It:**
- **UUID Generation**: Create universally unique identifiers
- **UUID Parsing**: Parse UUID strings with validation
- **Cryptographic Support**: Uses Ironclad for secure UUID generation
- **Standard Format**: Compliant with UUID standards

**Best For:** Generating and managing UUIDs in applications.

**Note:** Licensed under MIT. Author: Dirk Esser.

**ocicl recipes:** [DartsCLUUID](https://github.com/ocicl/DartsCLUUID/blob/master/README.org)

**ocicl registry names:** `darts.lib.uuid`

---


## identifier-pool

**System Name:** `identifier-pool`

**Purpose:** Generational identification number allocator.

**Why Use It:**
- **ID Generation**: Allocate unique integer IDs
- **ID Recycling**: Reuse freed IDs safely
- **Generational**: Detect use of stale IDs
- **Thread Safe**: Safe for concurrent use
- **Allocation**: Allocation and freeing of identifiers
- **Entity Systems**: Perfect for game entities/ECS

**Best For:** Game development, entity systems, resource management, ID allocation.

**Note:** Licensed under MIT. Author: Michael Fiano.

**ocicl recipes:** [identifier-pool](https://github.com/ocicl/identifier-pool/blob/master/README.org)

**ocicl registry names:** `identifier-pool`

---


## slk

**System Name:** `eclecticse.slk-581`

**Purpose:** Generate Australian Government SLK-581 codes.

**Why Use It:**
- **SLK-581 Generation**: Create Statistical Linkage Keys
- **Australian Government**: Compliance with AU government standards
- **Data Linkage**: Privacy-preserving record linkage
- **CL-PPCRE**: Regular expression support
- **LLGPL License**: Lisp Lesser GPL

**Best For:** Australian government or health sector applications that need to generate SLK-581 codes for statistical linkage.

**ocicl recipes:** [slk-581](https://github.com/ocicl/slk-581/blob/master/README.org)

**ocicl registry names:** `eclecticse.slk-581`

---


## random-uuid

**System Name:** `random-uuid`

**Purpose:** Provides an implementation of RFC-4122 UUID version 4.

**Upstream:** [Project source](https://github.com/mfiano/random-uuid)

**ocicl recipes:** [random-uuid](https://github.com/ocicl/random-uuid/blob/master/README.org)

**ocicl registry names:** `random-uuid`

---


## unicly

**System Name:** `unicly`

**Purpose:** Common Lisp implementation of RFC 4122 -- not unlike UUID.

**Why Use It:**
- **UUID Generation**: Generates UUIDs as described by RFC 4122
- **Known Platforms**: README reports it compiling on SBCL, CLISP and LispWorks

**Best For:** Best for generating RFC 4122 UUIDs in Common Lisp.

**Note:** Compatibility notes in the README date from 2011.

**Upstream:** [Project source](https://github.com/mon-key/unicly)

**ocicl recipes:** [unicly](https://github.com/ocicl/unicly/blob/master/README.org)

---


## uuidv7

**System Name:** `uuidv7`

**Purpose:** A Common Lisp implementation for UUIDv7.

**Upstream:** [Project source](https://github.com/pseudomata/uuidv7.lisp)

**ocicl recipes:** [uuidv7](https://github.com/ocicl/uuidv7/blob/master/README.org)

---
