# Database: Key-Value

12 libraries

---

## cl-getx

**System Name:** `cl-getx`

**Purpose:** Naive persisted in-memory lazy-loading data store.

**Why Use It:**
- **Simple Storage**: Easy key-value storage
- **Lazy Loading**: Load data on demand
- **Persistence**: Save and restore data automatically

**Best For:** Small databases, caching, configuration storage, prototyping.

**Note:** MIT License by Phil Marneweck.

**ocicl recipes:** [cl-getx](https://github.com/ocicl/cl-getx/blob/master/README.org)

**ocicl registry names:** `cl-getx`

---


## cl-mdb

**System Name:** `cl-mdb`

**Purpose:** Simple in-memory key-value database.

**Why Use It:**
- **In-Memory Storage**: Fast key-value storage in memory
- **MurmurHash**: Uses MurmurHash3 for key hashing
- **Snowflake IDs**: Built-in Snowflake ID generation
- **Lightweight**: Minimal dependencies (only CFFI)

**Best For:** Caching, session storage, temporary data storage, prototyping.

**Note:** Licensed under MulanPubL-2.0.

**ocicl recipes:** [cl-mdb](https://github.com/ocicl/cl-mdb/blob/master/README.org)

**ocicl registry names:** `cl-mdb`

---


## cl-memcached

**System Name:** `cl-memcached`

**Purpose:** Simple, fast, thread-safe interface to memcached object caching system.

**Why Use It:**
- **High Performance**: About 3x faster with connection pooling on SBCL
- **Thread-Safe**: Safe for concurrent access
- **Connection Pooling**: Built-in connection pool for efficiency
- **Full Protocol**: Complete memcached TEXT protocol implementation
- **CAS Support**: Check-and-set operations for race condition handling
- **Stats API**: Access memcached statistics

**Best For:** Web application caching, session storage, database query caching, distributed caching.

**Note:** Tested on SBCL, CCL, CMUCL.

**ocicl recipes:** [cl-memcached](https://github.com/ocicl/cl-memcached/blob/master/README.org)

**ocicl registry names:** `cl-memcached`

---


## cl-rocksdb

**System Name:** `cl-rocksdb`

**Purpose:** RocksDB binding for Common Lisp providing embedded key-value storage.

**Why Use It:**
- **Embedded Database**: High-performance key-value store
- **Iteration**: Full iterator support for scanning
- **Read-only Mode**: Open databases without write access
- **Background Work**: Cancel operations before closing
- **String/Binary**: Both string and binary key-value operations

**Best For:** Embedded databases, persistent storage, caching, local data storage.

**Note:** Bindings to Facebook's RocksDB. Examples for both read-write and read-only usage.

**ocicl recipes:** [cl-rocksdb](https://github.com/ocicl/cl-rocksdb/blob/master/README.org)

**ocicl registry names:** `cl-rocksdb`

---


## liblmdb

**System Name:** `liblmdb`

**Purpose:** Low-level CFFI bindings to LMDB (Lightning Memory-Mapped Database).

**Why Use It:**
- **Pure CFFI**: Direct bindings to LMDB C library
- **High Performance**: Memory-mapped database with ACID properties
- **No Wrappers**: Raw access to LMDB API for maximum control
- **Foundation Library**: Build higher-level interfaces on top

**Best For:** Building LMDB interfaces, high-performance key-value storage, embedded databases.

**Note:** MIT license. For higher-level interface see cl-lmdb.

**ocicl recipes:** [liblmdb](https://github.com/ocicl/liblmdb/blob/master/README.org)

**ocicl registry names:** `liblmdb`

---


## lmdb

**System Name:** `lmdb`

**Purpose:** Bindings to LMDB, the Lightning Memory-mapped Database.

**Why Use It:**
- **Embedded Database**: Fast, memory-mapped key-value store
- **ACID Transactions**: Full ACID compliance with MVCC
- **High Performance**: Extremely fast reads, efficient writes
- **Zero-copy**: Memory-mapped architecture for maximum speed

**Best For:** Embedded databases, key-value stores, high-performance storage, data persistence.

**Note:** MIT license.

**ocicl recipes:** [lmdb](https://github.com/ocicl/lmdb/blob/master/README.org)

**ocicl registry names:** `lmdb`

---


## cl-kyoto-cabinet

**System Name:** `cl-kyoto-cabinet`

**Purpose:** CFFI interface to Kyoto Cabinet.

**Why Use It:**
- **Key-Value Access**: `dbm-put`, `dbm-get` and `dbm-remove` store, fetch and delete records
- **Iteration**: `iter-open`, `iter-first` and `iter-next` walk over records
- **Key Types**: Keys can be strings or integers, and values can be octet vectors
- **Put Modes**: `dbm-put` takes a `:mode` such as `:keep` or `:replace`

**Best For:** Using Kyoto Cabinet database files from Common Lisp.

**Note:** Tests need Kyoto Cabinet, SBCL and Quicklisp; README advises running tests in their own process.

**Upstream:** [Project source](https://github.com/kraison/cl-kyoto-cabinet)

**ocicl recipes:** [cl-kyoto-cabinet](https://github.com/ocicl/cl-kyoto-cabinet/blob/master/README.org)

---


## cl-sophia

**System Name:** `cl-sophia`

**Purpose:** Common Lisp high-level API for Sophia key-value storage.

**Why Use It:**
- **Key-Value Access**: `($ key)` reads and `(setf ($ key) value)` writes entries inside `with-database`
- **Delete by Nil**: Setting a key to `nil` deletes it
- **Transactions**: `with-transaction` groups writes and rolls back on error
- **Nested Transactions**: Transactions can be nested
- **Comparators**: Databases can use options such as `:comparator :u32`

**Best For:** Using the Sophia key-value store from Lisp with a high-level API.

**Note:** libsophia must be built and installed first.

**Upstream:** [Project source](https://github.com/multimethod/cl-sophia)

**ocicl recipes:** [cl-sophia](https://github.com/ocicl/cl-sophia/blob/master/README.org)

---


## cl-tokyo-cabinet

**System Name:** `cl-tokyo-cabinet`

**Purpose:** Common Lisp interface to Tokyo Cabinet via CFFI.

**Upstream:** [Project source](https://github.com/keithj/cl-tokyo-cabinet)

**ocicl recipes:** [cl-tokyo-cabinet](https://github.com/ocicl/cl-tokyo-cabinet/blob/master/README.org)

---


## conskivi

**System Names:** `conskivi-core`, `conskivi-fileonly`, `conskivi-inmemory`

**Purpose:** A Redis-like key-value database in Common Lisp with multiple storage backends.

**Why Use It:**
- **Redis-Like Store**: A key-value database with strings, lists, sets, hashes and sorted sets
- **Pluggable Backends**: A generic core interface with file-based (B+tree) and in-memory backends
- **Redis-Style Operations**: Functions such as `conskivi-put`, `conskivi-sadd`, `conskivi-hset` and `conskivi-zadd`

**Best For:** Lisp programs wanting an embedded Redis-style key-value database with file or in-memory storage.

**Upstream:** [Project source](https://github.com/turtle-bazon/conskivi)

**ocicl recipes:** [conskivi](https://github.com/ocicl/conskivi/blob/main/README.org)

**ocicl registry names:** `conskivi-core`, `conskivi-fileonly`, `conskivi-inmemory`

---


## leveldb

**System Name:** `leveldb`

**Purpose:** LevelDB bindings for Common Lisp.

**Why Use It:**
- **LevelDB Bindings**: Bindings to LevelDB for Common Lisp
- **Dependencies**: Depends on CFFI, Babel and Trivial-Garbage

**Best For:** Using LevelDB as a key-value store from Common Lisp.

**Upstream:** [Project source](https://github.com/death/leveldb)

**ocicl recipes:** [leveldb](https://github.com/ocicl/leveldb/blob/master/README.org)

---


## treedb

**System Name:** `treedb`

**Purpose:** A hierarchical key-value-database for common lisp.

**Why Use It:**
- **Hierarchical Keys**: In-memory database whose keys are paths like a file system or registry
- **Tree Inspection**: Includes tree inspection
- **Export**: Exports to alists and JSON
- **Alist Backed**: Implemented in alists

**Best For:** Holding configuration-like values under hierarchical keys in memory.

**Note:** Persistence, serialization and tree queries are only planned.

**Upstream:** [Project source](https://github.com/chfin/treedb)

**ocicl recipes:** [treedb](https://github.com/ocicl/treedb/blob/master/README.org)

**ocicl registry names:** `treedb`

---
