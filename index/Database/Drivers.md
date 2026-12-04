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
