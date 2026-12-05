# Database: Embedded-SQL

2 libraries

---

## cl-sqlite

**System Name:** `sqlite` (system name)

**Purpose:** Interface to SQLite embedded relational database engine.

**Why Use It:**
- **SQLite Binding**: Access SQLite from Common Lisp
- **CFFI-based**: Uses CFFI for C bindings
- **Public Domain**: No license restrictions
- **Embedded Database**: No separate server process
- **SQL Support**: Full SQL query support
- **Iterate Integration**: Uses iterate library
- **SQLite**: Interface to SQLite databases

**Best For:** Embedded database applications, local data storage.

**Note:** Direct SQLite binding; use cl-dbi for database abstraction.

**ocicl recipes:** [cl-sqlite](https://github.com/ocicl/cl-sqlite/blob/main/README.org)

**ocicl registry names:** `sqlite`

---


## cl-duckdb

**System Name:** `duckdb`

**Purpose:** CFFI wrapper around DuckDB analytical database C API.

**Why Use It:**
- **In-Process Analytics**: Embedded analytical database with SQL support for data processing
- **Type Support**: Support for UUID, interval, struct, list types with CL integration
- **Interactive Features**: Direct REPL querying, spark plots, and Parquet/remote data access

**Best For:** Data analysis, embedded analytics, querying large datasets, OLAP workloads.

**Note:** MIT License. Supports SBCL, CCL, ECL on Linux/macOS/Windows.

**ocicl recipes:** [cl-duckdb](https://github.com/ocicl/cl-duckdb/blob/master/README.org)

**ocicl registry names:** `duckdb`

---
