# Database: Query-Builder

7 libraries

---

## cl-opensearch-query-builder

**System Name:** `cl-opensearch-query-builder`

**Purpose:** Builder for the OpenSearch query DSL.

**Why Use It:**
- **OpenSearch**: Build OpenSearch/Elasticsearch queries
- **Query DSL**: Programmatic query construction
- **Documentation**: See docs directory

**Best For:** Applications using OpenSearch or Elasticsearch.

**ocicl recipes:** [cl-opensearch-query-builder](https://github.com/ocicl/cl-opensearch-query-builder/blob/master/README.org)

**ocicl registry names:** `cl-opensearch-query-builder`

---


## cl-yesql

**System Name:** `cl-yesql`

**Purpose:** Use SQL by writing SQL (inspired by Clojure's Yesql).

**Why Use It:**
- **SQL in SQL Files**: Write actual SQL, not DSLs
- **Editor Support**: Use SQL editor features
- **Function Import**: SQL statements become Lisp functions
- **Multiple Backends**: Postgres (via postmodern) and SQLite
- **Vernacular-Based**: Built on Vernacular language framework
- **SQL Tools**: Use any SQL tools with your queries

**Best For:** Projects preferring SQL over query DSLs.

**ocicl recipes:** [cl-yesql](https://github.com/ocicl/cl-yesql/blob/main/README.org)

**ocicl registry names:** `cl-yesql`

---


## sxql

**System Name:** `sxql`

**Purpose:** SQL generator with DSL syntax for Common Lisp.

**Why Use It:**
- **Lispy SQL**: Write SQL using s-expressions
- **Type Safety**: Compile-time SQL validation
- **Composable**: Build queries incrementally with threading macro
- **Immutable Composition**: Functional query building (v2 composer)
- **Multiple Statements**: Support for complex queries
- **Readable**: More Lisp-like than raw SQL strings
- **Integration**: Works well with cl-dbi
- **Well-Tested**: Comprehensive test suite

**Best For:** Programmatic SQL generation, query builders, type-safe SQL.

**Note:** Popular SQL DSL for Common Lisp database applications.

**ocicl recipes:** [sxql](https://github.com/ocicl/sxql/blob/master/README.org)

**ocicl registry names:** `sxql`

---


## cl-batis

**System Name:** `cl-batis`

**Purpose:** SQL mapping framework for Common Lisp inspired by MyBatis.

**Why Use It:**
- **Dynamic SQL**: Build SQL with conditional fragments using sql-cond, sql-where, sql-set
- **Annotation Syntax**: Define SQL mappings with @select and @update annotations
- **Multiple Databases**: Works with SQLite3, PostgreSQL, and MySQL via CL-DBI
- **Connection Pooling**: Supports cl-dbi-connection-pool for connection management
- **Transaction Support**: Built-in transaction macros with automatic commit/rollback
- **Clean SQL**: Automatically strips leading AND/OR and trailing commas in dynamic SQL

**Best For:** Database-heavy applications, ORM alternatives, projects needing SQL control with dynamic query building.

**Note:** MIT license. Inspired by Java's MyBatis. Depends on CL-DBI. CI workflow badges available. Includes comprehensive examples and tests.

**ocicl recipes:** [cl-batis](https://github.com/ocicl/cl-batis/blob/master/README.org)

**ocicl registry names:** `cl-batis`

---


## cl-sparql

**System Name:** `cl-sparql`

**Purpose:** SPARQL query builder for Common Lisp.

**Why Use It:**
- **SPARQL DSL**: Embedded domain-specific language for SPARQL
- **URI Syntax**: Special #u<prefix:name> reader macro for URIs
- **Query Building**: Construct SPARQL queries using Lisp syntax
- **Subquery Support**: Nested queries and complex patterns
- **Prefix Management**: Define and reuse URI prefixes
- **Parser Combinators**: Uses parser-combinators to parse Lisp lists

**Best For:** Semantic web, RDF queries, knowledge graphs, linked data.

**Note:** MIT License. Clever use of parser-combinators on Lisp lists.

**ocicl recipes:** [cl-sparql](https://github.com/ocicl/cl-sparql/blob/master/README.org)

**ocicl registry names:** `cl-sparql`

---


## datafly

**System Name:** `datafly`

**Purpose:** Lightweight database library.

**Why Use It:**
- **Lightweight ORM**: Simple object-relational mapping without heavy overhead
- **DBI Backend**: Works with multiple databases via DBI
- **Model System**: Define database models as CLOS classes
- **SxQL Integration**: Type-safe SQL generation
- **JSON Support**: Automatic JSON serialization via Jonathan
- **Caching**: Built-in query result caching
- **Inflation**: Automatic type conversion for database values

**Best For:** Lightweight database access with ORM features for web applications.

**Note:** Licensed under BSD 3-Clause. Author: Eitaro Fukamachi.

**ocicl recipes:** [datafly](https://github.com/ocicl/datafly/blob/master/README.org)

**ocicl registry names:** `datafly`

---


## sxql-composer

**System Name:** `sxql-composer`

**Purpose:** Build and compose SXQL queries dynamically.

**Why Use It:**
- **Dynamic Queries**: Build and compose SXQL queries dynamically with functions instead of macros
- **Modify Queries**: Modify already existing queries, for example with `order-by=`

**Best For:** Building SXQL queries at runtime where the clauses depend on conditions.

**Upstream:** [Project source](https://github.com/mmontone/sxql-composer)

**ocicl recipes:** [sxql-composer](https://github.com/ocicl/sxql-composer/blob/master/README.org)

**ocicl registry names:** `sxql-composer`

---
