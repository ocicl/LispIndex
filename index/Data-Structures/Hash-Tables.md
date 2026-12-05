# Data-Structures: Hash-Tables

10 libraries

---

## cl-custom-hash-table

**System Name:** `cl-custom-hash-table`

**Purpose:** Custom hash tables with arbitrary test/hash functions.

**Why Use It:**
- **Custom Hash Functions**: Use any test/hash function pair
- **Compatibility Layer**: Unifies custom hash tables across implementations
- **Fallback Implementation**: Works even on implementations without native support
- **Standard Functions**: Supports all standard hash table functions
- **Lexical Wrapper**: Use with `with-custom-hash-table` macro

**Best For:** Hash tables requiring custom equality tests beyond EQ/EQL/EQUAL/EQUALP.

**Note:** LOOP hash-table iteration not supported in fallback implementation.

**ocicl recipes:** [cl-custom-hash-table](https://github.com/ocicl/cl-custom-hash-table/blob/master/README.org)

**ocicl registry names:** `cl-custom-hash-table`

---


## cl-hash-table-destructuring

**System Name:** `cl-hash-table-destructuring`

**Purpose:** Hash table destructuring utilities (similar to with-slots).

**Why Use It:**
- **Convenient Syntax**: `with-slots`-style syntax for hash tables
- **Multiple Access**: Access multiple hash table values at once
- **Key Transformation**: Optional key transformation functions
- **Destructuring**: Bind hash table values to variables, similar to with-slots
- **Simple**: Focused, single-purpose utility

**Best For:** Code frequently accessing multiple hash table values.

**ocicl recipes:** [cl-hash-table-destructuring](https://github.com/ocicl/cl-hash-table-destructuring/blob/master/README.org)

**ocicl registry names:** `cl-hash-table-destructuring`

---


## cl-hash-util

**System Name:** `cl-hash-util`

**Purpose:** Basic utilities for working with hash tables more conveniently.

**Why Use It:**
- **Nested Access**: `hash-get` for accessing nested hash values
- **List/Array Support**: Access elements in nested lists and arrays
- **Builder Syntax**: Easy hash table construction
- **JSON-Friendly**: For working with JSON data
- **Readable**: Avoid inside-out nested gethash calls

**Best For:** Working with nested data structures, especially JSON APIs.

**ocicl recipes:** [cl-hash-util](https://github.com/ocicl/cl-hash-util/blob/master/README.org)

**ocicl registry names:** `cl-hash-util`

---


## genhash

**System Name:** `net.hexapodia.hashtables`

**Purpose:** Generic hash table implementation with custom equality and hash functions.

**Why Use It:**
- **Custom Tests**: Register custom test/hash function pairs
- **Generic Functions**: hashref, (setf hashref), map-generic-hash, hashrem
- **Extensible**: Use any equality predicate and hash function
- **Compatible**: Falls back to built-in hash tables for standard tests
- **Public Domain**: No licensing restrictions
- **Portable**: Works with standard Common Lisp

**Best For:** Custom data types needing specialized hash tables.

**Note:** Written by Ingvar Mattsson. Public domain.

**ocicl recipes:** [genhash](https://github.com/ocicl/genhash/blob/master/README.org)

**Additional ASDF systems:** `genhash`

**ocicl registry names:** `genhash`

---


## make-hash

**System Name:** `make-hash`

**Purpose:** Flexible hash table constructor with concise initialization and reader macros.

**Why Use It:**
- **Concise Init**: Initialize hash tables functionally, not imperatively
- **Many Formats**: :flat, :pairs, :lists, :keys, :keychain, :keybag, :function
- **Hash Factories**: define-hash-factory for reusable constructors
- **Reader Macros**: #{} syntax for literal hash tables
- **Transformers**: Transform data during initialization
- **Extensible**: Easy to add custom formats
- **Backwards Compatible**: Drop-in replacement for make-hash-table

**Best For:** Hash table construction, reducing boilerplate, functional style.

**Note:** Much more concise than repeated setf (gethash ...). Supports reader macros.

**ocicl recipes:** [make-hash](https://github.com/ocicl/make-hash/blob/master/README.org)

**ocicl registry names:** `make-hash`

---


## hash-table-ext

**System Name:** `hash-table-ext`

**Purpose:** Tiny extensions for Common Lisp hash tables providing iteration, binding, and set operations.

**Why Use It:**
- **Enhanced Iteration**: Convenient looping constructs over hash table keys and values
- **Binding Forms**: Destructuring-bind-like syntax for hash table access
- **Set Operations**: Union, intersection, difference operations on hash tables
- **Focused Extensions**: Minimal focused extensions
- **Portable**: Tested on SBCL, CCL, CLISP, ECL, Allegro, CMUCL, ABCL

**Best For:** Hash table manipulation, functional hash table operations, convenient iteration patterns.

**Note:** MIT license.

**ocicl recipes:** [hash-table-ext](https://github.com/ocicl/hash-table-ext/blob/master/README.org)

**ocicl registry names:** `hash-table-ext`

---


## mnas-hash-table

**System Name:** `mnas-hash-table`

**Purpose:** Utility functions for working with hash tables.

**Why Use It:**
- **Hash Table Utilities**: Helper functions for common hash table operations
- **Functional Interface**: Functional programming style operations
- **Minimal Dependencies**: Minimal dependencies

**Best For:** Projects using hash tables extensively, functional programming.

**ocicl recipes:** [mnas-hash-table](https://github.com/ocicl/mnas-hash-table/blob/master/README.org)

**ocicl registry names:** `mnas-hash-table`

---


## ia-hash-table

**System Name:** `ia-hash-table`

**Purpose:** Hash tables where strings and symbols are interchangeable as keys.

**Why Use It:**
- **Symbol/String Keys**: Use symbols or strings interchangeably
- **No Intern Leaks**: Parse HTTP headers/JSON without intern problems
- **Reader Syntax**: Nil-safe dot notation for access
- **HTTP Headers**: Perfect for header parsing
- **JSON APIs**: No string/symbol conversion needed
- **Safe Parsing**: Avoid package pollution from external data

**Best For:** HTTP parsing, JSON APIs, web services, external data handling.

**Note:** Licensed under MIT. Author: Ilya Khaprov. Tested on SBCL, expected to work on Allegro, CCL, LW.

**ocicl recipes:** [ia-hash-table](https://github.com/ocicl/ia-hash-table/blob/master/README.org)

**ocicl registry names:** `ia-hash-table`

---


## lp-hash-table

**System Names:** `lp-hash-table`, `lp-hash-table/benchmark`

**Purpose:** Lp-hash-table provides pretty fast insertion-ordered linear-probing hash tables and sets.

**Why Use It:**
- **Linear Probing**: Insertion-ordered linear-probing hash tables and sets
- **Large Tables**: Aims at high throughput when keys or values are Lisp objects and the table is much larger than the last level cache
- **Benchmarked**: README reports 1.4x-1.8x faster than a stock `equal` hash table on 4-element fixnum list keys with a custom hash function

**Best For:** Very large hash tables where insertion order and throughput matter and you can supply a good hash function.

**Upstream:** [Project source](https://github.com/kchanqvq/lp-hash-table)

**ocicl recipes:** [lp-hash-table](https://github.com/ocicl/lp-hash-table/blob/main/README.org)

**ocicl registry names:** `lp-hash-table`, `lp-hash-table/benchmark`

---


## persistent-tables

**System Name:** `persistent-tables`

**Purpose:** Persistent, functional hash tables for Common Lisp.

**Why Use It:**
- **Functional Hash Tables**: Persistent hash tables where `ptbl-set` returns a new table and leaves the previous one unmodified
- **SRFI-101 Basis**: Built on a port of persistent random-access lists from SRFI-101
- **Quick Construction**: `{}` creates a new table or derives an updated one from an existing table

**Best For:** Best for code that needs immutable key-value tables with functional updates.

**Upstream:** [Project source](https://github.com/VincentToups/persistent-tables)

**ocicl recipes:** [persistent-tables](https://github.com/ocicl/persistent-tables/blob/master/README.org)

**ocicl registry names:** `persistent-tables`

---
