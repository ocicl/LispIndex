# Database: PostgreSQL

11 libraries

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


## postmodern

**System Name:** `postmodern`

**Purpose:** Common Lisp PostgreSQL programming interface.

**Why Use It:**
- **PostgreSQL Focused**: Embraces PostgreSQL-specific features
- **No Foreign Libraries**: Efficient communication without FFI
- **S-SQL**: Lispy SQL syntax DSL
- **Prepared Statements**: Convenient prepared statement support
- **DAO Classes**: Metaclass for database objects
- **UTF-8 Support**: Unicode-aware on supporting implementations
- **Active Development**: Well-maintained and documented
- **Components**: Includes Postmodern, S-SQL, Simple-date, CL-postgres

**Best For:** PostgreSQL database applications in Common Lisp.

**Note:** Not portable across SQL implementations (PostgreSQL only).

**ocicl recipes:** [postmodern](https://github.com/ocicl/postmodern/blob/master/README.org)

**Additional ASDF systems:** `cl-postgres`, `s-sql`, `simple-date`

**ocicl registry names:** `cl-postgres`, `postmodern`, `s-sql`, `simple-date`

---


## cl-postgres-client

**System Name:** `cl-postgres-client`

**Purpose:** A high-level PostgreSQL client for Common Lisp offering named parameters, row mapping, transactions, and result streaming, built on cl-postgres.

**Why Use It:**
- **Named Parameters**: Shaped after Spring Framework's `JdbcClient`, with named parameters and row mapping
- **Transactions**: Transactions with savepoints
- **Streaming and COPY**: Supports result streaming, COPY and LISTEN/NOTIFY
- **Two Styles**: Use one-line functions or a fluent statement builder
- **Single Dependency**: cl-postgres is the only runtime dependency

**Best For:** PostgreSQL access from Lisp with a high-level, JDBC-client-like API.

**Note:** Supported on SBCL, Clozure CL and ECL; pending inclusion in Quicklisp, so load via Ultralisp.

**Upstream:** [Project source](https://github.com/making/cl-postgres-client)

**ocicl recipes:** [cl-postgres-client](https://github.com/ocicl/cl-postgres-client/blob/main/README.org)

**ocicl registry names:** `cl-postgres-client`

---


## pg

**System Name:** `pg`

**Purpose:** Socket level interface to the PostgreSQL RDBMS for Common Lisp.

**Upstream:** [Project source](https://gitlab.common-lisp.net/pg/pg)

**ocicl recipes:** [pg](https://github.com/ocicl/pg/blob/master/README.org)

**ocicl registry names:** `pg`

---


## pgloader

**System Name:** `pgloader`

**Purpose:** Migrate to PostgreSQL in a single command!

**Why Use It:**
- **PostgreSQL Loading**: Data loading tool for PostgreSQL using the `COPY` command
- **Rejected Data Handling**: Keeps a separate file of rejected rows and continues copying good data, instead of aborting on one bad line
- **Data Reformatting**: Transforms data on load, such as MySQL `0000-00-00` datestamps to PostgreSQL `NULL`
- **Migration Sources**: Examples migrate from SQLite and MySQL, including schema definition

**Best For:** Best for loading or migrating data into PostgreSQL where some input rows may be bad.

**Note:** Version 4 is a Clojure/JVM rewrite requiring Java 21; the Common Lisp implementation is v3.

**Upstream:** [Project source](https://github.com/dimitri/pgloader/archive/refs/tags/v3.6.9.tar.gz)

**ocicl recipes:** [pgloader](https://github.com/ocicl/pgloader/blob/master/README.org)

**ocicl registry names:** `pgloader`

---


## postmodern-localtime

**System Name:** `postmodern-localtime`

**Purpose:** Add local-time handlers for postmodern.

**Upstream:** [Project source](https://github.com/radisb/postmodern-localtime)

**ocicl recipes:** [postmodern-localtime](https://github.com/ocicl/postmodern-localtime/blob/master/README.org)

**ocicl registry names:** `postmodern-localtime`

---


## postmodern-passenger-pigeon

**System Name:** `postmodern-passenger-pigeon`

**Purpose:** Migrations for postmodern.

**Why Use It:**
- **Migration Manager**: Migration manager for postmodern, similar to alembic for sqlalchemy
- **Project Config**: A `pigeon.toml` file sets `migration-directory` and optionally `database-url`
- **Environment Fallback**: Falls back to the `DATABASE_URL` environment variable when no URL is configured
- **Revision Tracking**: Tracks the current migration in a `pigeon_revision` table

**Best For:** Best for managing database schema migrations in postmodern-based projects.

**Upstream:** [Project source](https://github.com/fisxoj/postmodern-passenger-pigeon)

**ocicl recipes:** [postmodern-passenger-pigeon](https://github.com/ocicl/postmodern-passenger-pigeon/blob/master/README.org)

**ocicl registry names:** `postmodern-passenger-pigeon`

---


## postmodernity

**System Name:** `postmodernity`

**Purpose:** Utility library for the Common Lisp Postmodern library.

**Why Use It:**
- **Struct Row Readers**: `defpgstruct` defines a Lisp structure and a matching Postmodern row reader
- **Result Styles**: Registers keyword result formats usable with `postmodern:query`, `prepare`, `defprepared` and `defprepared-with-names`
- **Alternative To Lists**: Intended as an alternative to list and alist row readers, not to Postmodern's data access objects

**Best For:** Best for Postmodern users who want query rows returned as structures.

**Note:** Accesses unexported symbols of the POSTMODERN package and depends on Postmodern and Alexandria.

**Upstream:** [Project source](https://github.com/michaeljforster/postmodernity)

**ocicl recipes:** [postmodernity](https://github.com/ocicl/postmodernity/blob/master/README.org)

**ocicl registry names:** `postmodernity`

---


## submarine

**System Name:** `submarine`

**Purpose:** Submarine is a Common Lisp library that's somewhere between a PostgreSQL library an an object persistency system.

**Upstream:** [Project source](https://gitlab.common-lisp.net/submarine/submarine)

**ocicl recipes:** [submarine](https://github.com/ocicl/submarine/blob/master/README.org)

---


## vellum-postmodern

**System Name:** `vellum-postmodern`

**Purpose:** Postmodern integration for Vellum tables.

**Why Use It:**
- **Postgres Tables**: Builds Vellum tables from PostgreSQL queries
- **S-SQL**: Queries can be written in S-SQL syntax
- **Prepared Statements**: Supports prepared statements with `:prepared t` and `:parameters`

**Best For:** Best for loading PostgreSQL query results into Vellum data frames.

**Upstream:** [Project source](https://github.com/sirherrbatka/vellum-postmodern)

**ocicl recipes:** [vellum-postmodern](https://github.com/ocicl/vellum-postmodern/blob/master/README.org)

**ocicl registry names:** `vellum-postmodern`

---
