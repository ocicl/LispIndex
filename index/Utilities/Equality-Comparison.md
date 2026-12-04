# Utilities: Equality-Comparison

3 libraries

---

## equals

**System Name:** `equals`

**Purpose:** Implementation of CDR 8: Generic Equality and Comparison.

**Why Use It:**
- **CDR 8**: Implements CDR 8 specification for equality
- **Generic Equality**: Consistent equality comparison across types
- **Standard**: Based on CDR (Common Lisp Document Repository)

**Best For:** Projects needing standardized generic equality operations.

**Note:** See http://cdr.eurolisp.org/document/8/

**ocicl recipes:** [equals](https://github.com/ocicl/equals/blob/master/README.org)

**ocicl registry names:** `equals`

---


## generic-comparability

**System Name:** `generic-comparability`

**Purpose:** CDR-8 implementation providing standard equality and comparison predicates.

**Why Use It:**
- **CDR-8 Standard**: Follows CDR-8 specification
- **EQUALS**: Generic equality predicate
- **COMPARE**: Returns <, >, =, /=
- **Ordering**: LT, LTE, GT, GTE predicates
- **Recursive**: Supports :recursive keyword
- **Extensible**: Define methods for custom types
- **LLGPL Licensed**: Open source

**Best For:** Portable comparison operations, standard interfaces.

**Note:** Implements the CDR-8 standard for equality and comparison.

**ocicl recipes:** [generic-comparability](https://github.com/ocicl/generic-comparability/blob/master/README.org)

**ocicl registry names:** `generic-comparability`

---


## mw-equiv

**System Name:** `mw-equiv`

**Purpose:** Extensible object equivalence protocol.

**Why Use It:**
- **Equivalence Protocol**: Generic object equality testing
- **Extensible**: Define equivalence for custom types
- **Protocol-Based**: Based on Baker's object identity paper
- **Structured Equality**: Beyond simple EQL/EQUAL

**Best For:** Applications needing sophisticated, extensible object comparison beyond Common Lisp's standard equality predicates.

**ocicl recipes:** [code](https://github.com/ocicl/code/blob/master/README.org), [mw-equiv](https://github.com/ocicl/mw-equiv/blob/master/README.org)

**ocicl registry names:** `mw-equiv`

---
