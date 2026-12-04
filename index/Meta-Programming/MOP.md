# Meta-Programming: MOP

4 libraries

---

## closer-mop

**System Name:** `closer-mop`

**Purpose:** Compatibility layer for CLOS MOP (Metaobject Protocol) across implementations.

**Why Use It:**
- **MOP Compatibility**: Rectifies missing/incorrect MOP features
- **Broad Support**: Works on ACL, ABCL, CLisp, CCL, ECL, LispWorks, SBCL
- **Standard Interface**: Unified MOP interface across implementations
- **Essential for Libraries**: Many libraries depend on this
- **Well-Maintained**: Long-standing, actively maintained

**Best For:** Any code using the CLOS Metaobject Protocol portably.

**Note:** One of the most fundamental portability libraries in CL.

**ocicl recipes:** [closer-mop](https://github.com/ocicl/closer-mop/blob/main/README.org)

**ocicl registry names:** `closer-mop`

---


## moptilities

**System Name:** `moptilities`

**Purpose:** Common Lisp MOP (MetaObject Protocol) utilities providing cross-implementation abstraction.

**Why Use It:**
- **MOP Abstraction**: Common interface across different Lisp implementations
- **Easier MOP**: Simplifies working with the MetaObject Protocol
- **Introspection**: Enhanced introspection capabilities
- **Portability**: Write portable MOP code
- **Function Arguments**: Get function argument lists portably (uses sb-introspect on SBCL)

**Best For:** Metaprogramming, CLOS introspection, portable MOP code, framework development.

**Note:** MIT License by Gary Warren King. Depends on closer-mop for cross-implementation compatibility.

**ocicl recipes:** [moptilities](https://github.com/ocicl/moptilities/blob/master/README.org)

**ocicl registry names:** `moptilities`

---


## slot-extra-options

**System Name:** `slot-extra-options`

**Purpose:** Extra options for slots using MOP.

**Upstream:** [Project source](https://github.com/some-mthfka/slot-extra-options)

**ocicl recipes:** [slot-extra-options](https://github.com/ocicl/slot-extra-options/blob/master/README.org)

**ocicl registry names:** `slot-extra-options`

---


## trainable-object

**System Name:** `trainable-object`

**Purpose:** Provides an metaclass and APIs for the trainable funcallable instances. (WIP).

**Upstream:** [Project source](https://github.com/guicho271828/trainable-object)

**ocicl recipes:** [trainable-object](https://github.com/ocicl/trainable-object/blob/master/README.org)

**ocicl registry names:** `trainable-object`

---
