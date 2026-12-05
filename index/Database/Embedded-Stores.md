# Database: Embedded-Stores

3 libraries

---

## cl-naive-store

**System Name:** `cl-naive-store`

**Purpose:** Log-structured document store with in-memory querying.

**Why Use It:**
- **Persisted Storage**: Write documents to files for durability
- **In-Memory Queries**: Fast lookups and queries with data loaded in memory
- **Lazy Loading**: Load data only when needed
- **Indexing**: Document and key-value indexing with custom indexes
- **Sharding**: Break collections into smaller files based on document data
- **Layered Design**: Choose functionality level via different package combinations
- **Schemas**: Define database structures with schema files

**Best For:** Document databases, application data storage, embedded databases, prototyping.

**Note:** MIT License. Plists for human-readable persistence.

**ocicl recipes:** [cl-naive-store](https://github.com/ocicl/cl-naive-store/blob/master/README.org)

**ocicl registry names:** `cl-naive-store`

---


## LambdaLite

**System Name:** `LambdaLite`

**Purpose:** Functional, relational database in about 250 lines of Common Lisp.

**Why Use It:**
- **Functional Queries**: Use Lisp function closures instead of SQL strings
- **Relational Model**: Data organized into tables with attributes
- **Schemaless**: Flexible attribute definitions without fixed schemas
- **In-Process**: Embedded database, no separate server process
- **Compiled Queries**: Where clauses compile to native code for performance
- **Simple API**: Select, insert, update, delete with Lisp syntax

**Best For:** Embedded databases, functional data access, in-process data storage, rapid prototyping.

**Note:** Pure Lisp, no SQL. About 250 lines of code.

**ocicl recipes:** [LambdaLite](https://github.com/ocicl/LambdaLite/blob/master/README.org)

**ocicl registry names:** `lambdalite`

---


## whirlog

**System Name:** `whirlog`

**Purpose:** A minimal versioned log structured relational DB in Common Lisp.

**Why Use It:**
- **Embedded Database**: Minimal versioned, log-structured relational database in Common Lisp
- **Table Macros**: `let-tables` and `with-db` define tables and open a database directory
- **Record Operations**: `new-record`, `store-record`, `find-record` and `delete-record` manage rows
- **Contexts**: `do-context` groups record changes

**Best For:** Best for small Lisp applications that want a minimal versioned relational store.

**Upstream:** [Project source](https://github.com/codr7/whirlog)

**ocicl recipes:** [whirlog](https://github.com/ocicl/whirlog/blob/master/README.org)

**ocicl registry names:** `whirlog`

---
