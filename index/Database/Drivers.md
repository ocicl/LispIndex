# Database: Drivers

5 libraries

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

**Why Use It:**
- **Firebird Access**: Classes and methods for working with Firebird databases
- **Core Classes**: `fb-database`, `fb-transaction`, `fb-statement` and `fb-error`
- **Auto Transactions**: Query helpers create, start and commit transactions automatically
- **SQL Types**: Supports float, double, integer, decimal, varchar, timestamp and BLOB

**Best For:** Querying Firebird databases from Common Lisp.

**Upstream:** [Project source](https://github.com/klimenko-serj/cl-fbclient)

**ocicl recipes:** [cl-fbclient](https://github.com/ocicl/cl-fbclient/blob/master/README.org)

---


## frostlake

**System Name:** `frostlake`

**Purpose:** A dependency-free Common Lisp database driver for the Frostlake HTTP protocol.

**Why Use It:**
- **No Dependencies**: `frostlake.asd` names no dependencies; no Quicklisp packages, foreign library or build needed
- **HTTP Protocol**: Speaks the Frostlake engine's HTTP protocol against a running `DatabaseHttpServer`
- **Portable Core**: JSON reader, DSN parser, SQL scanner and HTTP client are portable ANSI Common Lisp, with sockets and locks isolated in one file
- **Connection Macro**: `with-connection` opens a connection from a `frostlake://` DSN

**Best For:** Lisp programs that need to query a Frostlake database without extra dependencies.

**Note:** Requires Frostlake engine 0.2.0 or newer; not in Quicklisp yet.

**Upstream:** [Project source](https://github.com/Frostlake-DB/frostlake-lisp)

**ocicl recipes:** [frostlake](https://github.com/ocicl/frostlake/blob/main/README.org)

**ocicl registry names:** `frostlake`

---


## qmynd

**System Name:** `qmynd`

**Purpose:** QITAB MySQL Native Driver for Common Lisp.

**Why Use It:**
- **Native Protocol**: MySQL client that uses the native network protocol to talk to the server
- **Queries And Statements**: Supports simple queries with `mysql-query` and prepared statements
- **Local Sockets**: `mysql-local-connect` supports local sockets on CCL, ECL and SBCL

**Best For:** Best for connecting to MySQL from Common Lisp without a C client library.

**Note:** The README says it is rather undocumented; use the source and tests to learn it.

**Upstream:** [Project source](https://github.com/qitab/qmynd)

**ocicl recipes:** [qmynd](https://github.com/ocicl/qmynd/blob/master/README.org)

**ocicl registry names:** `qmynd`

---
