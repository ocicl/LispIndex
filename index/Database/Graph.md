# Database: Graph

4 libraries

---

## graph-db

**System Name:** `graph-db` (VivaceGraph)

**Purpose:** ACID-compliant object graph database written in pure Common Lisp.

**Why Use It:**
- **Graph Database**: Native Lisp graph database
- **ACID**: ACID-compliant transactions
- **Indexes**: User-defined indexes
- **Map-Reduce**: Map-reduce views
- **Replication**: Master/slave for redundancy and scaling
- **Prolog Queries**: Prolog-like query language
- **Pure Lisp**: No external dependencies
- **SBCL/LispWorks/CCL**: Multiple implementations supported

**Best For:** Graph databases, knowledge graphs, relationship modeling.

**Note:** Author volunteering in Ukraine, seeking maintainers. Breaking changes in recent versions.

**ocicl recipes:** [graph-db](https://github.com/ocicl/graph-db/blob/master/README.org)

**ocicl registry names:** `graph-db`

---


## cl4store

**System Name:** `cl4store`

**Purpose:** Client library for interacting with the 4store RDF server.

**Why Use It:**
- **RDF Triple Store Access**: Connect to 4store RDF databases from Common Lisp
- **HTTP Interface**: Uses 4store's HTTP API for queries and data access
- **SPARQL Support**: Execute SPARQL queries against 4store endpoints

**Best For:** Semantic web applications, RDF data management, and projects using 4store as a triple store backend.

**Note:** License unspecified. Building on Equill's original work. Minimal documentation available.

**ocicl recipes:** [cl4store](https://github.com/ocicl/cl4store/blob/master/README.org)

**ocicl registry names:** `cl4store`

---


## cl-neo4j

**System Name:** `cl-neo4j`

**Purpose:** Common Lisp client for the Neo4j graph database.

**Why Use It:**
- **Thin REST Wrapper**: `cl-neo4j` wraps the Neo4j REST API and returns alists
- **Lispy Wrapper**: `cl-neo4j-wrapper` offers a higher-level interface
- **Test Suite**: Run with `cl-neo4j.tests:run-all-tests`

**Best For:** Talking to a Neo4j graph database from Lisp.

**Note:** Tests may corrupt data, so run them against a fresh database.

**Upstream:** [Project source](https://github.com/kraison/cl-neo4j)

**ocicl recipes:** [cl-neo4j](https://github.com/ocicl/cl-neo4j/blob/master/README.org)

**ocicl registry names:** `cl-neo4j`

---


## cozodb-lisp

**System Name:** `cozodb`

**Purpose:** A lisp wrapper for Cozodb.

**Why Use It:**
- **Cozodb Wrapper**: A Lisp wrapper for embedding the Cozodb database
- **Datalog Queries**: Queries are raw Datalog strings run with `run-query`, or interpolated
- **Cozodb Features**: Cozodb offers graph traversals, vector search, full-text search, time travelling and transactions

**Best For:** Lisp programs that want an embedded Datalog database with graph and vector search.

**Note:** Needs the Cozodb shared library; a Linux build is bundled.

**Upstream:** [Project source](https://github.com/pegesund/cozodb-lisp)

**ocicl recipes:** [cozodb-lisp](https://github.com/ocicl/cozodb-lisp/blob/master/README.org)

---
