# Data-Structures: Functional

17 libraries

---

## algebraic-data-library

**System Name:** `algebraic-data-library`

**Purpose:** Library of common algebraic data types (Maybe, Either, Unit).

**Why Use It:**
- **Algebraic Types**: Provides Maybe, Either, and Unit types
- **Functional Programming**: Enable functional programming patterns in Common Lisp
- **Type Safety**: More explicit error handling with Maybe and Either
- **Composable**: Algebraic types compose well for complex data transformations
- **cl-algebraic-data-type Integration**: Uses the algebraic data type system

**Best For:** Functional programming in Common Lisp, especially for explicit error handling without exceptions.

**ocicl recipes:** [algebraic-data-library](https://github.com/ocicl/algebraic-data-library/blob/master/README.org)

**ocicl registry names:** `algebraic-data-library`

---


## cl-algebraic-data-type

**System Name:** `cl-algebraic-data-type`, nickname `adt`

**Purpose:** Algebraic data types (ADTs) in Common Lisp.

**Why Use It:**
- **ADTs**: Define sum types like Haskell's data types
- **Pattern Matching**: Match and destructure ADT values
- **Constructors**: Named constructors for type variants
- **Printable**: ADTs print with `#.` for readable syntax
- **Functional Style**: Enable functional programming patterns
- **Foundation Library**: Used by other FP libraries

**Best For:** Functional programming in Common Lisp with type safety and pattern matching.

**Note:** For complete static typing solution, consider Coalton instead.

**ocicl recipes:** [cl-algebraic-data-type](https://github.com/ocicl/cl-algebraic-data-type/blob/master/README.org)

**ocicl registry names:** `cl-algebraic-data-type`

---


## fset

**System Name:** `fset`

**Purpose:** Functional set-theoretic collections library.

**Why Use It:**
- **Functional**: All updates return new collections (immutable)
- **Set-Theoretic**: Collections nest arbitrarily (sets in sets, etc.)
- **Immutable Data Structures**: Immutable data structures
- **Collection Operations**: Collection operations over immutable data structures
- **Tutorial**: Good documentation and tutorial

**Best For:** Functional programming with immutable data structures.

**Note:** Functional collections for programming in CL.

**ocicl recipes:** [fset](https://github.com/ocicl/fset/blob/master/README.org)

**ocicl registry names:** `fset`

---


## folio

**System Name:** `folio`

**Purpose:** Functional idioms and data structures (predecessor to folio2).

**Why Use It:**
- **Functional Collections**: Pure functional data structures
- **Type Conversions**: General conversion utilities
- **Boxes**: Mutable containers for functional collections
- **Bard Runtime**: Part of Bard language runtime
- **Foundational**: Basis for folio2

**Best For:** Functional programming, data structures.

**Note:** Consider using folio2 (successor with expanded API).

**ocicl recipes:** [folio](https://github.com/ocicl/folio/blob/master/README.org)

**ocicl registry names:** `folio`

---


## folio2

**System Name:** `folio2`

**Purpose:** Collection of libraries for functional idioms and data structures.

**Why Use It:**
- **Functional Programming**: Series, maps, sequences
- **Extended CL Functions**: Generic versions of CL functions
- **Multiple Backends**: Integrates SERIES and FSet libraries
- **Type Conversion**: Extensible conversion utility
- **Boxes & Pairs**: Functional data structure support
- **Tested**: SBCL, CCL 1.10, Lispworks 6.1
- **Well-Designed**: Expanded successor to folio

**Best For:** Functional programming, pure data structures, series processing.

**Note:** Load full library or individual components as needed.

**ocicl recipes:** [folio2](https://github.com/ocicl/folio2/blob/master/README.org)

**ocicl registry names:** `folio2`

---


## functional-trees

**System Name:** `functional-trees`

**Purpose:** Functional tree walking, rewriting, and transformation with FSet integration.

**Why Use It:**
- **Functional**: Immutable tree transformations
- **FSet Integration**: Uses FSet for functional collections
- **AST Manipulation**: Perfect for compiler/DSL work
- **MOP-Based**: Uses MOP for extensibility
- **Sequence Functions**: Implements reduce, find, count, position, etc.
- **Node Tracking**: Serial numbers for node identity
- **Convert**: Round-trip to/from lists

**Best For:** AST transformations, compiler passes, program analysis, code rewriting.

**Note:** Applicative rather than purely functional (serial numbers).

**ocicl recipes:** [functional-trees](https://github.com/ocicl/functional-trees/blob/master/README.org)

**ocicl registry names:** `functional-trees`

---


## funds

**System Name:** `funds`

**Purpose:** Functional data structures including trees (AVL, binary), heaps, queues, hash tables.

**Why Use It:**
- **Functional**: Immutable data structures
- **Trees**: AVL trees, binary trees, stitch trees
- **Heaps**: Priority queues
- **Hash**: Functional hash tables and hash sets
- **Queues**: Functional queue implementation
- **Vectors**: Functional vector operations
- **Apache Licensed**: Open source

**Best For:** Functional programming, immutable collections, algorithm implementation.

**Note:** Created by Andrew Baine. Alternative to FSet.

**ocicl recipes:** [funds](https://github.com/ocicl/funds/blob/master/README.org)

**ocicl registry names:** `funds`

---


## hashtrie

**System Name:** `hashtrie`

**Purpose:** Fast persistent hash trie (immutable hash map) based on Clojure's implementation.

**Why Use It:**
- **Persistent**: Immutable by default
- **Thread-Safe**: Immutable structure designed for thread safety
- **Transients**: Mutable building of sets, significantly faster
- **Functional**: Pure functional data structure
- **Clojure-Based**: Based on Clojure's implementation
- **Performance**: Competitive with Clojure's implementation
- **Simple API**: make-hashtrie, add, remove, value, map, reduce

**Best For:** Concurrent programming, functional programming, immutable data.

**Note:** Uses sxhash and equal. Local nicknames recommended.

**ocicl recipes:** [hashtrie](https://github.com/ocicl/hashtrie/blob/master/README.org)

**ocicl registry names:** `hashtrie`

---


## cl-hamt

**System Name:** `cl-hamt`

**Purpose:** Hash Array Mapped Trie (HAMT) persistent data structure.

**Why Use It:**
- **Persistent Maps**: Immutable hash maps with structure sharing
- **Lookup and Update**: Hash array-mapped trie lookup and update operations
- **Functional**: Ideal for functional programming patterns

**Best For:** Functional programming, immutable data structures, concurrent applications.

**Note:** Implementation of HAMT data structure.

**ocicl recipes:** [cl-hamt](https://github.com/ocicl/cl-hamt/blob/master/README.org)

**ocicl registry names:** `cl-hamt`

---


## cl-zipper

**System Name:** `cl-zipper`

**Purpose:** Zipper data structure for tree navigation and editing.

**Why Use It:**
- **Functional Navigation**: Navigate and edit trees functionally
- **Huet Paper**: Based on classic zipper paper by Gérard Huet
- **Clojure-Inspired**: API similar to Clojure's zipper implementation
- **Head/Tail Operations**: List-like navigation through trees
- **Immutable Updates**: Non-destructive tree modifications

**Best For:** Tree manipulation, functional programming, AST traversal, data structure navigation.

**Note:** MIT License. Implements classic zipper data structure for tree operations.

**ocicl recipes:** [cl-zipper](https://github.com/ocicl/cl-zipper/blob/master/README.org)

**ocicl registry names:** `cl-zipper`

---


## lil

**System Name:** `lil`

**Purpose:** LIL: Lisp Interface Library - Collection of pure and stateful data structures in Interface Passing Style.

**Why Use It:**
- **Interface Passing Style**: Novel abstraction approach
- **Pure Data Structures**: Functional data structures
- **Stateful Variants**: Mutable alternatives
- **Transformations**: Data structure transformations
- **Package Inferred**: Package-inferred system design

**Best For:** Functional programming, data structure abstraction, advanced Lisp patterns.

**Note:** Licensed under MIT. Author: Francois-Rene Rideau. Requires ASDF 3.1+.

**ocicl recipes:** [lil](https://github.com/ocicl/lil/blob/master/README.org)

**ocicl registry names:** `lil`

---


## immutable-struct

**System Name:** `immutable-struct`

**Purpose:** Library encouraging functional programming with immutable structures and pattern matching.

**Why Use It:**
- **Immutable Data**: Define immutable struct-like objects
- **Pattern Matching**: Integration with Trivia
- **Functional Style**: Encourage functional programming
- **Copy-on-Modify**: Functional update operations
- **Type Safety**: Compile-time structure guarantees

**Best For:** Functional programming, immutable data structures, pattern matching.

**Note:** Licensed under LLGPL. Author: Masataro Asai. Depends on Trivia, Alexandria, Closer-MOP.

**ocicl recipes:** [immutable-struct](https://github.com/ocicl/immutable-struct/blob/master/README.org)

**ocicl registry names:** `immutable-struct`

---


## modf-fset

**System Name:** `modf-fset`

**Purpose:** FSet extensions for MODF.

**Why Use It:**
- **Functional Data Structures**: MODF support for FSet collections
- **Immutable Updates**: Modify FSet structures with MODF syntax
- **Integration**: MODF and FSet integration

**Best For:** Projects using both MODF and FSet that need convenient modification syntax for functional data structures.

**ocicl recipes:** [modf-fset](https://github.com/ocicl/modf-fset/blob/master/README.org)

**ocicl registry names:** `modf-fset`

---


## champ-lite

**System Name:** `champ-lite`

**Purpose:** An implementation of CHAMP (Compressed Hash-Array Mapped Prefix-tree).

**Upstream:** [Project source](https://gitlab.common-lisp.net/sburson/champ-lite)

**ocicl recipes:** [champ-lite](https://github.com/ocicl/champ-lite/blob/master/README.org)

---


## cl-heresy

**System Name:** `heresy`

**Purpose:** Haskellesque lazy-list and functional tools with a Common Lisp slant.

**Upstream:** [Project source](https://github.com/atgreen/heresy)

**ocicl recipes:** [cl-heresy](https://github.com/ocicl/cl-heresy/blob/master/README.org)

---


## random-access-lists

**System Name:** `random-access-lists`

**Purpose:** SRFI-101 For Common Lisp: pure, random access lists.

**Why Use It:**
- **SRFI-101 Port**: Implementation of purely functional random-access pairs and lists as described in SRFI-101
- **Functional Lists**: Based on David Van Horn's design of purely functional random access lists

**Best For:** Code that wants SRFI-101 style functional random-access lists in Common Lisp.

**Upstream:** [Project source](https://github.com/VincentToups/random-access-lists)

**ocicl recipes:** [random-access-lists](https://github.com/ocicl/random-access-lists/blob/master/README.org)

**ocicl registry names:** `random-access-lists`

---


## sycamore

**System Name:** `sycamore`

**Purpose:** A fast, purely functional data structure library in Common Lisp.

**Why Use It:**
- **Functional Structures**: Purely functional data structures in Common Lisp
- **HAMT**: Hash Array Mapped Tries needing hash and test functions rather than a total ordering
- **Weight-Balanced Trees**: Purely functional WB-trees with simple-vector leaf nodes
- **Sets And Maps**: Interfaces for tree sets and maps (dictionaries)
- **Ropes**: Includes ropes

**Best For:** Programs that need persistent sets, maps and ropes with purely functional updates.

**Upstream:** [Project source](https://github.com/ndantam/sycamore)

**ocicl recipes:** [sycamore](https://github.com/ocicl/sycamore/blob/master/README.org)

**ocicl registry names:** `sycamore`

---
