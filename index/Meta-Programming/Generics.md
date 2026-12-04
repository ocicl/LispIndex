# Meta-Programming: Generics

1 libraries

---

## generic-cl

**System Name:** `generic-cl`

**Purpose:** Generic function wrapper over Common Lisp standard functions.

**Why Use It:**
- **Unified Equality**: Single `=` for all types (not `eq`, `equal`, `equalp`, etc.)
- **Extensible**: Add methods for user-defined types
- **Comparison**: Generic `<`, `>`, `<=`, `>=`
- **Copying**: Generic `copy`
- **Iteration**: Generic iteration interface
- **Sequences**: Generic sequence operations
- **Hash Tables**: Hash tables supporting user-defined keys
- **Consistent API**: Standardized interface across types

**Best For:** Projects wanting consistent, extensible standard operations.

**Note:** Makes CL feel more modern and consistent.

**ocicl recipes:** [generic-cl](https://github.com/ocicl/generic-cl/blob/master/README.org)

**Additional ASDF systems:** `generic-cl.container`, `generic-cl.lazy-seq`, `generic-cl.map`, `generic-cl.util`, `generic-cl.comparison`, `generic-cl.sequence`, `generic-cl.math`, `generic-cl.iterator`, `generic-cl.set`, `generic-cl.collector`, `generic-cl.arithmetic`

**ocicl registry names:** `generic-cl`, `generic-cl.arithmetic`, `generic-cl.collector`, `generic-cl.comparison`, `generic-cl.container`, `generic-cl.iterator`, `generic-cl.lazy-seq`, `generic-cl.map`, `generic-cl.math`, `generic-cl.sequence`, `generic-cl.set`, `generic-cl.util`

---
