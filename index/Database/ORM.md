# Database: ORM

11 libraries

---

## clsql-helper

**System Name:** `clsql-helper`

**Purpose:** Utilities to make working with CLSQL easier.

**Why Use It:**
- **Date Handling**: Simplified date/datetime conversion
- **SQL Expressions**: Easier WHERE clause construction with clsql-or, clsql-and
- **MOP Help**: Find primary keys, test equality
- **SQL Pretty Printer**: Better query logging
- **Web Thread Safety**: Dynamic connection binding for multi-threaded web apps
- **Auto PK Filling**: Automatic primary key filling (MSSQL/PostgreSQL)

**Best For:** Projects using CLSQL that want easier date handling and query building.

**ocicl recipes:** [clsql-helper](https://github.com/ocicl/clsql-helper/blob/master/README.org)

**ocicl registry names:** `clsql-helper`

---


## clsql-local-time

**System Name:** `clsql-local-time`

**Purpose:** Use local-time:timestamp objects in CLSQL models and queries.

**Why Use It:**
- **LOCAL-TIME Integration**: Use timestamp objects directly in CLSQL
- **Simple Setup**: Just load the library, no configuration needed
- **View Classes**: Use timestamps in def-view-class
- **Queries**: Query by timestamp fields

**Best For:** CLSQL projects using local-time for date/time handling.

**ocicl recipes:** [clsql-local-time](https://github.com/ocicl/clsql-local-time/blob/master/README.org)

**ocicl registry names:** `clsql-local-time`

---


## clsql-orm

**System Name:** `clsql-orm`

**Purpose:** Generate CLSQL view-class definitions from database schema.

**Why Use It:**
- **Schema Introspection**: Auto-generate classes from database
- **Multiple Databases**: PostgreSQL, MSSQL (via freetds), MySQL
- **information_schema**: Uses standard information_schema
- **Kickstart Projects**: Quickly scaffold ORM classes
- **Customizable**: Configure inheritance and table selection

**Best For:** Bootstrapping CLSQL projects from existing databases.

**Note:** Originally clsql-postgres-introspect.

**ocicl recipes:** [clsql-orm](https://github.com/ocicl/clsql-orm/blob/master/README.org)

**ocicl registry names:** `clsql-orm`

---


## crane

**System Name:** `crane`

**Purpose:** ORM for Common Lisp with automatic migrations.

**Why Use It:**
- **Simple ORM**: Bridge between CLOS and relational databases
- **Auto-Migrations**: Automatic schema migration computation
- **Foreign Keys**: Full foreign key support with cascade options
- **Easy Definition**: Simple deftable macro
- **ALTER TABLE**: Automatic ALTER TABLE generation

**Best For:** Projects needing simple ORM with automatic migrations.

**ocicl recipes:** [crane](https://github.com/ocicl/crane/blob/master/README.org)

**ocicl registry names:** `crane`

---


## mito

**System Name:** `mito`

**Purpose:** Object relational mapper (ORM), successor to Integral.

**Why Use It:**
- **ActiveRecord-Style**: `id`, `created_at`, `updated_at` by default
- **Migrations**: Database migration support
- **Schema Versioning**: Track DB schema versions
- **Multiple DBs**: MySQL, PostgreSQL, SQLite3
- **deftable**: Simple table definition
- **Foreign Keys**: Full foreign key support
- **DBI-Based**: Built on CL-DBI

**Best For:** Rails-style ORM for Common Lisp web apps.

**Note:** ALPHA quality. Aims to replace Integral.

**ocicl recipes:** [mito](https://github.com/ocicl/mito/blob/master/README.org)

**ocicl registry names:** `mito`

---


## mito-auth

**System Name:** `mito-auth`

**Purpose:** User authorization for Mito ORM classes.

**Why Use It:**
- **Password Hashing**: Secure password storage with Ironclad
- **Mito Integration**: Seamless integration with Mito models
- **Simple API**: Easy-to-use authentication helpers
- **Encoding Support**: Babel for character encoding

**Best For:** Web application authentication, user management.

**ocicl recipes:** [mito-auth](https://github.com/ocicl/mito-auth/blob/master/README.org)

**ocicl registry names:** `mito-auth`

---


## mito-attachment

**System Name:** `mito-attachment`

**Purpose:** Mito mixin class for file attachment management.

**Why Use It:**
- **File Uploads**: Handle file attachments on Mito models
- **Multiple Storage**: Local disk and Amazon S3 storage backends
- **S3 Integration**: AWS S3 via zs3 and aws-sign4
- **MIME Type Detection**: Automatic media type detection
- **UUID Generation**: Unique file identifiers
- **Lack Component**: Web framework integration

**Best For:** Web applications with file uploads, user-generated content, cloud storage.

**ocicl recipes:** [mito-attachment](https://github.com/ocicl/mito-attachment/blob/master/README.org)

**ocicl registry names:** `mito-attachment`

---


## oook

**System Name:** `oook`

**Purpose:** Magic ORM layer built on CLSQL with automatic HTML/JSON serialization.

**Why Use It:**
- **CLSQL Extension**: ORM features on top of CLSQL SQL backend
- **JSON Serialization**: Automatic JSON export via jonathan
- **Semantic UI HTML**: HTML generation with semantic-spinneret
- **Pluralization**: Automatic table name pluralization via cl-inflector
- **MOP Integration**: Uses closer-mop for object introspection

**Best For:** Web applications with databases, REST APIs, rapid CRUD interfaces, admin dashboards.

**Note:** MIT by Ric da Silva. Version 0.2.0. Depends on clsql, jonathan, semantic-spinneret, spinneret.

**ocicl recipes:** [oook](https://github.com/ocicl/oook/blob/master/README.org)

**ocicl registry names:** `oook`

---


## integral

**System Name:** `integral`

**Purpose:** Object Relational Mapper (ORM) for Common Lisp.

**Why Use It:**
- **ORM**: Map database tables to CLOS objects
- **Multiple Databases**: MySQL, PostgreSQL, SQLite3
- **Migrations**: Database schema migrations
- **Query Builder**: SxQL integration
- **CRUD Operations**: Simple database operations
- **Fixtures**: Test data management
- **Column Mapping**: Automatic column type mapping
- **Relationships**: (via additional code)

**Best For:** Database applications, web backends, data persistence.

**Note:** Licensed under BSD 3-Clause. Author: Eitaro Fukamachi. Modern ORM for CL.

**ocicl recipes:** [integral](https://github.com/ocicl/integral/blob/master/README.org)

**ocicl registry names:** `integral`

---


## orizuru-orm

**System Name:** `orizuru-orm`

**Purpose:** An ORM for Common Lisp and PostgreSQL.

**Why Use It:**
- **PostgreSQL ORM**: Object-relational mapping for PostgreSQL
- **CLOS Integration**: Map CLOS objects to database tables
- **SXQL**: Uses SXQL for SQL generation
- **DBI**: Database connectivity via DBI
- **Migrations**: Database migration support
- **Fixtures**: Test data fixtures with clos-fixtures
- **Query Sets**: Django-style query set API
- **Transactions**: Transaction support
- **Timestamps**: local-time for timestamp fields

**Best For:** PostgreSQL-backed Common Lisp applications requiring object-relational mapping and database abstraction.

**ocicl recipes:** [orizuru-orm](https://github.com/ocicl/orizuru-orm/blob/master/README.org)

**ocicl registry names:** `orizuru-orm`

---


## orm-utils

**System Name:** `orm-utils`

**Purpose:** Utilities for personal work by Orm Finnendahl.

**Why Use It:**
- **File Utilities**: cl-fad for file operations
- **Pattern Matching**: cl-ppcre for regex
- **MOP Utilities**: closer-mop for metaobject protocol
- **Universal Copy**: Universal copy functionality
- **Collection Utilities**: org.tfeb.hax.collecting for collections
- **Personal Tools**: Curated set of utilities

**Best For:** General Lisp development with file operations, pattern matching, and MOP-based programming.

**ocicl recipes:** [orm-utils](https://github.com/ocicl/orm-utils/blob/master/README.org)

**ocicl registry names:** `orm-utils`

---
