# Database: DBI

1 libraries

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
