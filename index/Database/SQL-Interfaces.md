# Database: SQL-Interfaces

5 libraries

---

## cl-dbi

**System Name:** `cl-dbi`

**Purpose:** Database-independent interface for Common Lisp (like Perl's DBI).

**Why Use It:**
- **Database Agnostic**: Unified API for multiple databases
- **Drivers**: MySQL, PostgreSQL, SQLite3, and more
- **Prepared Statements**: Parameterized queries for safety
- **Convenience Functions**: `fetch`, `fetch-all`, `do-sql`
- **Connection Pooling**: Available via cl-dbi-connection-pool
- **Modern Design**: Clean, well-documented API
- **Active Development**: Maintained and updated

**Best For:** Database access abstraction, portable database code.

**Note:** De facto standard for database-agnostic access in CL.

**ocicl recipes:** [cl-dbi](https://github.com/ocicl/cl-dbi/blob/master/README.org)

**Additional ASDF systems:** `dbi`, `dbd-mysql`, `dbd-postgres`, `dbd-sqlite3`

**ocicl registry names:** `cl-dbi`, `dbd-mysql`, `dbd-posgres`, `dbd-postgres`, `dbd-sqlite3`, `dbi`

---


## clsql

**System Name:** `clsql`

**Purpose:** SQL database interface library (based on CommonSQL).

**Why Use It:**
- **Multiple Backends**: PostgreSQL, MySQL, SQLite, Oracle, ODBC, and more
- **Three Interfaces**: Low-level, functional, and object-oriented (ORM)
- **Object Mapping**: Full ORM with view classes
- **Connection Pooling**: Built-in connection pool support
- **Transactions**: Full transaction support
- **LLGPL License**: Lisp-friendly LGPL
- **Mature**: Long history and stable API
- **Comprehensive**: Feature-rich database access

**Best For:** Full-featured ORM, legacy database systems, complex SQL needs.

**Note:** More feature-complete than cl-dbi but heavier; predates cl-dbi.

**ocicl recipes:** [clsql](https://github.com/ocicl/clsql/blob/master/README.org)

**ocicl registry names:** `clsql`

---


## cl-dbi-connection-pool

**System Name:** `cl-dbi-connection-pool`

**Purpose:** Connection pooling for CL-DBI database connections.

**Why Use It:**
- **Performance**: Reuse database connections efficiently
- **Resource management**: Control connection lifecycle automatically
- **DBI compatibility**: Works with any CL-DBI driver

**Best For:** Web applications, high-throughput database access, and services requiring connection management.

**Note:** LLGPL license. Version 0.1. By tamura shingo. Wrapper for dbi-cp.

**ocicl recipes:** [cl-dbi-connection-pool](https://github.com/ocicl/cl-dbi-connection-pool/blob/master/README.org)

**ocicl registry names:** `cl-dbi-connection-pool`

---


## clsql-fluid

**System Name:** `clsql-fluid`

**Purpose:** Fluid backend for CLSQL database interface with connection pooling.

**Why Use It:**
- **Connection Pooling**: Efficient database connection management
- **CLSQL Backend**: Extends CLSQL with pooling capabilities
- **Performance**: Reduces connection overhead in multi-threaded apps
- **Error Handling**: Includes error-on-print-object-p option

**Best For:** Web applications, multi-threaded database access, high-performance CLSQL apps.

**Note:** Snapshot branch separate from main CLSQL. MIT License.

**ocicl recipes:** [clsql-fluid](https://github.com/ocicl/clsql-fluid/blob/master/README.org)

**ocicl registry names:** `clsql-fluid`

---


## trivial-pooled-database

**System Name:** `trivial-pooled-database`

**Purpose:** A Common Lisp library that provides a multi-threaded DB connection pool.

**Why Use It:**
- **Connection Pool**: Provides a multi-threaded database connection pool
- **Hidden Connections**: Once initialized, SQL commands run without handling connections directly
- **Select Helper**: `select` takes table, columns, where clause, `:order-by` and `:limit`

**Best For:** Best for multi-threaded applications that run SQL through a shared pool of connections.

**Note:** The README says it needs bordeaux-threads features not yet in Quicklisp, so a manual clone is required.

**Upstream:** [Project source](https://gitlab.com/ediethelm/trivial-pooled-database)

**ocicl recipes:** [trivial-pooled-database](https://github.com/ocicl/trivial-pooled-database/blob/master/README.org)

**ocicl registry names:** `trivial-pooled-database`

---
