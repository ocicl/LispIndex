# Data-Structures: General

6 libraries

---

## cl-containers

**System Name:** `cl-containers`

**Purpose:** Comprehensive data structures library for Common Lisp.

**Why Use It:**
- **Many Containers**: Various container types beyond standard CL
- **Abstract Protocols**: Generic container protocols
- **Efficiency**: Optimized implementations
- **Well-Established**: Long-standing library in CL ecosystem

**Best For:** Projects needing specialized data structures beyond CL standard.

**ocicl recipes:** [cl-containers](https://github.com/ocicl/cl-containers/blob/main/README.org)

**ocicl registry names:** `cl-containers`

---


## cl-data-structures

**System Name:** `cl-data-structures`

**Purpose:** Data structures (mutable and immutable) with stream algorithms.

**Why Use It:**
- **Mutable and Immutable**: Both mutable and persistent data structures
- **Stream Algorithms**: Aggregations, group-by, and more
- **Functional Programming**: Support for functional data manipulation
- **Comprehensive**: Wide variety of data structures

**Best For:** Functional programming and applications requiring persistent data structures.

**ocicl recipes:** [cl-data-structures](https://github.com/ocicl/cl-data-structures/blob/master/README.org)

**ocicl registry names:** `cl-data-structures`

---


## colliflower

**System Name:** `colliflower`

**Purpose:** Generic collection interfaces with iterators, builders, and accessors.

**Why Use It:**
- **Unified Interface**: Common protocol across different collection types
- **Liter Iterators**: Abstract iterator system for sequences
- **Garten Builders**: Generic collection construction (like COLLECTING)
- **Silo Access**: Generic key-based access to data structures
- **Python-Style**: Iterator tools similar to Python's itertools

**Best For:** Generic collection code, library implementors, functional programming, data processing pipelines.

**Note:** Four components: liter, garten, silo, and colliflower main package. Iterate integration included.

**ocicl recipes:** [colliflower](https://github.com/ocicl/colliflower/blob/master/README.org)

**ocicl registry names:** `colliflower`

---


## com.clearly-useful.generic-collection-interface

**System Name:** `com.clearly-useful.generic-collection-interface`

**Purpose:** Generic protocols for collection manipulation inspired by Clojure.

**Why Use It:**
- **Multiple Protocols**: Collection, seqable, seq, associative, countable, indexable
- **Reducers**: Clojure-style reducers and foldable protocol
- **Built-in Support**: Implementations for lists, vectors, hash-tables, arrays
- **Clean Interface**: No symbol clashes with Common Lisp
- **Modular**: Interface packages for each protocol separately

**Best For:** Generic data structure code, swappable collections, library implementors, functional programming.

**Note:** Pre-1.0 APIs may change. Not for end-user utilities, designed for library implementors. CL naming conventions.

**ocicl recipes:** [com.clearly-useful.generic-collection-interface](https://github.com/ocicl/com.clearly-useful.generic-collection-interface/blob/master/README.org)

**ocicl registry names:** `com.clearly-useful.generic-collection-interface`

---


## hyperlattices

**System Name:** `hyperlattices`

**Purpose:** Generalized lattice algebraic datatypes including lattice, hyperlattice, probabilistic variants.

**Why Use It:**
- **Lattice Algebra**: Mathematical lattice structures
- **Hyperlattices**: Generalized lattice datatypes
- **Probabilistic**: Probabilistic-lattice and probabilistic-hyperlattice
- **Generic Interface**: Uniform API across lattice types
- **POSET Support**: Partially ordered sets
- **MOP Integration**: Closer-MOP based implementation

**Best For:** Mathematical computing, algebraic structures, formal methods, category theory.

**Note:** Licensed under MIT. Author: Colin J.E. Lupton (the Phoeron).

**ocicl recipes:** [hyperlattices](https://github.com/ocicl/hyperlattices/blob/master/README.org)

**ocicl registry names:** `hyperlattices`

---


## lisp-interface-library

**System Name:** `lisp-interface-library`

**Purpose:** The long-form ASDF alias for LIL, a library of abstract interfaces and concrete data structures.

**Why Use It:**
- **Interface-Passing Style**: Abstract interfaces and concrete data structures in Common Lisp
- **Two Polymorphisms**: Combines CLOS ad-hoc polymorphism with parametric polymorphism like ML functors
- **Pure And Stateful**: Offers persistent immutable and mutable variants of data structures, with transforms between them
- **Object-Oriented Variants**: Also supports traditional object-oriented style in `POSH` and `CLASSY` packages

**Best For:** Programmers wanting generic data structure interfaces with both pure and stateful variants.

**Note:** No manual or tutorial; start with the tests, docstrings and the ILC 2012 article.

**Upstream:** [Project source](https://github.com/fare/lisp-interface-library)

**ocicl recipes:** [lisp-interface-library](https://github.com/ocicl/lisp-interface-library/blob/master/README.org)

**ocicl registry names:** `lisp-interface-library`

---
