# Serialization: Persistence

4 libraries

---

## cl-store

**System Name:** `cl-store`

**Purpose:** Portable serialization of Common Lisp data types to streams.

**Why Use It:**
- **store/restore**: Simple API for saving/loading Lisp objects
- **Stream Support**: Serialize to files or streams
- **Setfable restore**: (incf (restore place)) for serialized counters
- **Multiple Backends**: Pluggable backend system (*default-backend*)
- **Circularity Tracking**: Handles circular structures (configurable)
- **Performance Tuning**: *store-hash-size*, *restore-hash-size*, *check-for-circs* for optimization
- **Error Handling**: store-error and restore-error conditions

**Best For:** Object persistence, saving application state, data serialization, caching.

**Note:** Version 0.8.11. cl-store-xml backend deprecated. Manual in docs/cl-store.texi.

**ocicl recipes:** [cl-store](https://github.com/ocicl/cl-store/blob/master/README.org)

**ocicl registry names:** `cl-store`

---


## planks

**System Name:** `planks`

**Purpose:** Persistence utilities for Common Lisp.

**Upstream:** [Project source](https://github.com/drewc/planks)

**ocicl recipes:** [planks](https://github.com/ocicl/planks/blob/master/README.org)

**ocicl registry names:** `planks`

---


## pvars

**System Name:** `pvars`

**Purpose:** Pvars is a small library to easily define persistent variables. Use them as normal variables, but they are actually persistent.

**Upstream:** [Project source](https://gitlab.com/ralt/pvars)

**ocicl recipes:** [pvars](https://github.com/ocicl/pvars/blob/master/README.org)

**ocicl registry names:** `pvars`

---


## rucksack

**System Name:** `rucksack`

**Purpose:** Rucksack: a flexible, light weight, open source persistence library.

**Upstream:** [Project source](https://gitlab.common-lisp.net/rucksack/rucksack)

**ocicl recipes:** [rucksack](https://github.com/ocicl/rucksack/blob/master/README.org)

**ocicl registry names:** `rucksack`

---
