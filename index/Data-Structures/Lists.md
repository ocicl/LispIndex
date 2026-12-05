# Data-Structures: Lists

7 libraries

---

## listopia

**System Name:** `listopia`

**Purpose:** List manipulation library inspired by Haskell's Data.List.

**Why Use It:**
- **Haskell-Style**: Functions like foldl, foldr, scanl, take, drop
- **Infinite Lists**: iterate, repeat, cycle for lazy sequences
- **List Transformations**: map, intersperse, intercalate
- **Predicates**: is-prefix-of, is-suffix-of, is-infix-of
- **Zipping**: zip, zip-with, unzip
- **Searching**: find, filter, partition with predicates
- **Scans**: scanl, scanr for intermediate fold results

**Best For:** Functional programming, Haskell-style list operations.

**Note:** Some functions shadow CL standard (and, or, break, find, last, map). Use selective import.

**ocicl recipes:** [listopia](https://github.com/ocicl/listopia/blob/master/README.org)

**ocicl registry names:** `listopia`

---


## dlist

**System Name:** `dlist`

**Purpose:** Doubly-linked list data structure implementation.

**Why Use It:**
- **Doubly-Linked Lists**: Full doubly-linked list implementation
- **Many Operations**: Rich set of list operations
- **Sequence Protocol**: Works with CL sequence functions (SBCL/ABCL)
- **No Dependencies**: Pure Common Lisp implementation

**Best For:** Data structures, linked lists, sequence operations, algorithms.

**Note:** 3-Clause BSD License. By Krzysztof Drewniak. User-extensible sequences support.

**ocicl recipes:** [dlist](https://github.com/ocicl/dlist/blob/master/README.org)

**ocicl registry names:** `dlist`

---


## doubly-linked-list

**System Name:** `doubly-linked-list`

**Purpose:** Doubly linked list data structure.

**Why Use It:**
- **Doubly-Linked**: Full doubly-linked list implementation
- **Standard Operations**: Insert, delete, traverse operations
- **Simple Implementation**: Simple doubly-linked list code
- **Minimal Dependencies**: No external dependencies

**Best For:** Data structures, linked lists, algorithms, collections.

**Note:** MIT License. By Michael Fiano. Clean doubly-linked list implementation.

**ocicl recipes:** [doubly-linked-list](https://github.com/ocicl/doubly-linked-list/blob/master/README.org)

**ocicl registry names:** `doubly-linked-list`

---


## multival-plist

**System Name:** `multival-plist`

**Purpose:** Property List stores multiple values per one key.

**Why Use It:**
- **Multi-Value PLists**: Store multiple values for each key
- **Annotations**: Uses cl-annot for syntax
- **Type Checking**: Uses trivial-types
- **Utilities**: Built on Alexandria

**Best For:** Applications needing property lists that can store multiple values per key instead of single values.

**ocicl recipes:** [multival-plist](https://github.com/ocicl/multival-plist/blob/master/README.org)

**ocicl registry names:** `multival-plist`

---


## trestrul

**System Name:** `trestrul`

**Purpose:** Tiny utilities for TREe-STRUctured-List.

**Why Use It:**
- **Tree Utilities**: Tree structure manipulation
- **List Processing**: Tree-structured lists
- **Tiny**: Tiny utilities for tree-structured lists
- **Jingoh**: Test framework integration
- **Public Domain**: Maximum freedom

**Best For:** Applications working with tree-structured lists needing simple utility functions for traversal and manipulation.

**ocicl recipes:** [trestrul](https://github.com/ocicl/trestrul/blob/master/README.org)

**ocicl registry names:** `trestrul`

---


## srfi-1

**System Name:** `srfi-1`

**Purpose:** SRFI-1: List Library.

**Upstream:** [Project source](https://github.com/g000001/srfi-1)

**ocicl recipes:** [srfi-1](https://github.com/ocicl/srfi-1/blob/master/README.org)

**ocicl registry names:** `srfi-1`

---


## ucons

**System Name:** `ucons`

**Purpose:** Unique cons cells for Common Lisp.

**Why Use It:**
- **Hash Consing**: Reuses existing cons cells instead of allocating new ones
- **Fast Lookup**: Checking whether a ucons exists is one lookup of its car in the table of its cdr
- **Immutable**: Immutability is enforced by the defstruct definition
- **Safe Lists**: Lists of uconses are neither circular nor improper

**Best For:** Best for applications where even one hash table access per cons is too expensive.

**Note:** Uconses are not real conses and lack integration with the standard library.

**Upstream:** [Project source](https://github.com/marcoheisig/ucons)

**ocicl recipes:** [ucons](https://github.com/ocicl/ucons/blob/master/README.org)

**ocicl registry names:** `ucons`

---
