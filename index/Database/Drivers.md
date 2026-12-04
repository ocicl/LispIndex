# Database: Drivers

8 libraries

---

## cl-postgres-datetime

**System Name:** `cl-postgres-datetime`

**Purpose:** Date/time integration for cl-postgres.

**Why Use It:**
- **Proper Types**: local-time for timestamptz, simple-date for timestamp/date/time
- **PostgreSQL**: Better PostgreSQL date/time handling
- **Type Safety**: Use appropriate types for timezone vs non-timezone types
- **Integration**: Updates cl-postgres SQL readtable

**Best For:** PostgreSQL applications needing proper date/time handling.

**ocicl recipes:** [cl-postgres-datetime](https://github.com/ocicl/cl-postgres-datetime/blob/master/README.org)

**ocicl registry names:** `cl-postgres-datetime`

---


## cl-postgres-plus-uuid

**System Name:** `cl-postgres-plus-uuid`

**Purpose:** PostgreSQL UUID type reader for cl-postgres.

**Why Use It:**
- **UUID Support**: Read PostgreSQL UUID types as CL UUID objects
- **Simple Integration**: Easy SQL reader setup
- **Type Safety**: Proper UUID type handling

**Best For:** PostgreSQL applications using UUIDs.

**ocicl recipes:** [cl-postgres-plus-uuid](https://github.com/ocicl/cl-postgres-plus-uuid/blob/master/README.org)

**ocicl registry names:** `cl-postgres-plus-uuid`

---


## cl-mssql

**System Name:** `mssql`

**Purpose:** Library for interacting with MS SQL Server databases.

**Why Use It:**
- **SQL Server Access**: Connect to and query Microsoft SQL Server
- **FreeTDS Backend**: Uses FreeTDS for database communication
- **CFFI Interface**: Native foreign function interface to SQL Server
- **Result Processing**: Parse and handle SQL Server result sets
- **Cross-Platform**: Works via FreeTDS on Linux and other platforms

**Best For:** Enterprise applications, Microsoft SQL Server integration, data migration tools.

**Note:** LLGPL License. Requires FreeTDS.

**ocicl recipes:** [cl-mssql](https://github.com/ocicl/cl-mssql/blob/master/README.org)

**ocicl registry names:** `mssql`

---


## cl-mysql

**System Name:** `cl-mysql`

**Purpose:** Common Lisp MySQL library bindings.

**Why Use It:**
- **MySQL Access**: Native MySQL database connectivity via CFFI
- **Connection Pooling**: Built-in connection pool management
- **Prepared Statements**: Support for prepared SQL statements
- **Thread Support**: Thread-safe database operations
- **Direct Bindings**: CFFI bindings to MySQL client library

**Best For:** Database applications, web backends, MySQL integration.

**Note:** MIT License.

**ocicl recipes:** [cl-mysql](https://github.com/ocicl/cl-mysql/blob/master/README.org)

**ocicl registry names:** `cl-mysql`

---


## cl-fbclient

**System Name:** `cl-fbclient`

**Purpose:** Common Lisp library for working with firebird databases.

**Upstream:** [Project source](https://github.com/klimenko-serj/cl-fbclient)

**ocicl recipes:** [cl-fbclient](https://github.com/ocicl/cl-fbclient/blob/master/README.org)

---


## frostlake

**System Name:** `frostlake`

**Purpose:** A dependency-free Common Lisp database driver for the Frostlake HTTP protocol.

**Upstream:** [Project source](https://github.com/Frostlake-DB/frostlake-lisp)

**ocicl recipes:** [frostlake](https://github.com/ocicl/frostlake/blob/main/README.org)

**ocicl registry names:** `frostlake`

---


## qmynd

**System Name:** `qmynd`

**Purpose:** QITAB MySQL Native Driver for Common Lisp.

**Upstream:** [Project source](https://github.com/qitab/qmynd)

**ocicl recipes:** [qmynd](https://github.com/ocicl/qmynd/blob/master/README.org)

**ocicl registry names:** `qmynd`

---


## whirlog

**System Name:** `whirlog`

**Purpose:** A minimal versioned log structured relational DB in Common Lisp.

**Upstream:** [Project source](https://github.com/codr7/whirlog)

**ocicl recipes:** [whirlog](https://github.com/ocicl/whirlog/blob/master/README.org)

**ocicl registry names:** `whirlog`

---
