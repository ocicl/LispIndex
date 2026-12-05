# Database: NoSQL-Client

13 libraries

---

## chillax

**System Name:** `chillax`

**Purpose:** CouchDB client library for Common Lisp.

**Why Use It:**
- **CouchDB Access**: Complete CouchDB client
- **Document Operations**: Create, read, update, delete documents
- **Database Management**: Create and manage databases
- **JSON Integration**: Works with Yason for JSON handling
- **RESTful**: Clean interface to CouchDB's REST API

**Best For:** Applications using CouchDB as a database.

**ocicl recipes:** [chillax](https://github.com/ocicl/chillax/blob/master/README.org)

**ocicl registry names:** `chillax`

---


## cl-rethinkdb

**System Name:** `cl-rethinkdb`

**Purpose:** Async RethinkDB driver for Common Lisp.

**Why Use It:**
- **RethinkDB**: Full RethinkDB driver
- **Async**: Built on cl-async with promises
- **Query DSL**: Follows RethinkDB query language spec
- **v2.0.x Protocol**: Up to date with RethinkDB 2.0.x
- **Multiple Transports**: TCP, named pipes, custom streams

**Best For:** Applications using RethinkDB database.

**Note:** Requires cl-async and libuv.

**ocicl recipes:** [cl-rethinkdb](https://github.com/ocicl/cl-rethinkdb/blob/master/README.org)

**ocicl registry names:** `cl-rethinkdb`

---


## cl-redis

**System Name:** `cl-redis`

**Purpose:** Fast and robust Redis client for Common Lisp.

**Why Use It:**
- **Redis**: Full-featured Redis client
- **Fast**: High-performance implementation
- **Robust**: Tested with Redis 3.0.0+
- **Simple API**: Easy connect/disconnect with command support
- **Two Packages**: REDIS (prefixed) and RED (unprefixed) packages
- **with-connection**: Convenient connection management macro

**Best For:** Applications using Redis for caching, pub/sub, or data structures.

**ocicl recipes:** [cl-redis](https://github.com/ocicl/cl-redis/blob/master/README.org)

**ocicl registry names:** `cl-redis`

---


## cl-ssdb

**System Name:** `cl-ssdb`

**Purpose:** Client for SSDB (high-performance NoSQL database, alternative to Redis).

**Why Use It:**
- **SSDB Support**: Access SSDB NoSQL database
- **Data Structures**: Multiple data structure support
- **Redis Alternative**: High-performance alternative to Redis
- **Simple API**: Easy connect and command interface
- **Fast**: Designed for performance

**Best For:** Applications using SSDB for NoSQL storage.

**ocicl recipes:** [cl-ssdb](https://github.com/ocicl/cl-ssdb/blob/master/README.org)

**ocicl registry names:** `cl-ssdb`

---


## cl-fluiddb

**System Name:** `cl-fluiddb`

**Purpose:** Library to access the Fluidinfo database and storage platform.

**Why Use It:**
- **FluidDB API**: Complete client for Fluidinfo/FluidDB service
- **Tag-Based**: Work with tag-based information storage
- **HTTP Client**: Built on Drakma for HTTP communication

**Best For:** Accessing FluidDB cloud database, tag-based data storage, semantic web applications.

**Note:** BSD 2-clause license.

**ocicl recipes:** [cl-fluiddb](https://github.com/ocicl/cl-fluiddb/blob/master/README.org)

**ocicl registry names:** `cl-fluiddb`

---


## cl-mango

**System Name:** `cl-mango`

**Purpose:** Client library for CouchDB 2.x using Mango query language.

**Why Use It:**
- **CouchDB 2.x**: Modern CouchDB client implementation
- **ORM-Like Interface**: defmango macro generates CRUD operations
- **Mango Queries**: Full Mango query language support
- **JSON Serialization**: Automatic JSON encoding/decoding with json-mop
- **Views and Indices**: Support for views and Mango indices
- **Flexible Queries**: Selectors, filters, sorting, pagination

**Best For:** Applications using CouchDB, NoSQL document storage, JSON-based data persistence.

**ocicl recipes:** [cl-mango](https://github.com/ocicl/cl-mango/blob/master/README.org)

**ocicl registry names:** `cl-mango`

---


## cl-marklogic

**System Name:** `cl-marklogic`, `ml-optimizer`, `ml-test`

**Purpose:** System for optimizing MarkLogic database clusters.

**Why Use It:**
- **Cluster Optimization**: Tools for MarkLogic cluster performance tuning
- **Web Interface**: Browser-based optimizer interface (port 9001)
- **Configuration Analysis**: Analyze cluster configurations
- **Testing Tools**: Unit tests for MarkLogic connectivity

**Best For:** MarkLogic database administration, cluster optimization, performance tuning.

**Note:** Tested with MarkLogic 8, SBCL and ABCL.

**ocicl recipes:** [cl-marklogic](https://github.com/ocicl/cl-marklogic/blob/master/README.org)

**ocicl registry names:** `cl-marklogic`

---


## cl-mongo-id

**System Name:** `cl-mongo-id`

**Purpose:** Create and handle MongoDB ObjectIDs in Common Lisp.

**Why Use It:**
- **ObjectID Generation**: Create MongoDB-compatible ObjectIDs per specification
- **String Conversion**: Convert between byte arrays and string representations
- **Thread-Safe**: Safe concurrent ID generation with unique inc values
- **Cross-Platform**: Works across implementations and platforms
- **Helper Functions**: Extract timestamp, PID, hostname, and inc values from IDs
- **cl-mongo Integration**: Works with cl-mongo library

**Best For:** MongoDB applications, distributed systems requiring unique IDs, NoSQL databases.

**Note:** MIT License.

**ocicl recipes:** [cl-mongo-id](https://github.com/ocicl/cl-mongo-id/blob/master/README.org)

**ocicl registry names:** `cl-mongo-id`

---


## cqlcl

**System Name:** `cqlcl`

**Purpose:** CQL version 2 binary protocol implementation for Cassandra database access.

**Why Use It:**
- **Cassandra Access**: Connect to Apache Cassandra databases from Common Lisp
- **Binary Protocol**: Efficient CQLv2 protocol implementation
- **Connection Pooling**: Built-in connection pool support via pooler
- **Parallel Queries**: lparallel integration for concurrent operations
- **UUID Support**: Native UUID handling for Cassandra

**Best For:** Cassandra database applications, NoSQL data storage, distributed database access.

**Note:** BSD licensed. Supports CQL version 2 binary protocol.

**ocicl recipes:** [cqlcl](https://github.com/ocicl/cqlcl/blob/master/README.org)

**ocicl registry names:** `cqlcl`

---


## lredis

**System Name:** `lredis`

**Purpose:** Lisp Redis bindings.

**Why Use It:**
- **Redis Client**: Connect to Redis key-value store from Lisp
- **Simple API**: Straightforward interface to Redis commands
- **Network Support**: Built on usocket for reliable connections
- **UTF-8 Support**: Proper string encoding with babel

**Best For:** Caching, session storage, Redis integration, key-value data structures.

**Note:** BSD license.

**ocicl recipes:** [lredis](https://github.com/ocicl/lredis/blob/master/README.org)

**ocicl registry names:** `lredis`

---


## cl-ohm

**System Name:** `cl-ohm`

**Purpose:** Object-hash mapping for Redis in Common Lisp.

**Why Use It:**
- **Redis ORM**: Object-oriented interface to Redis database
- **CLOS Integration**: Map CLOS objects to Redis structures
- **Collections Support**: Handle sets, lists, and sorted sets
- **Counters**: Built-in counter support
- **Indexing**: Automatic indexing and querying capabilities

**Best For:** Using Redis as an object store with CLOS objects.

**Note:** Licensed under MIT. Author: Sebastian Christ.

**ocicl recipes:** [cl-ohm](https://github.com/ocicl/cl-ohm/blob/master/README.org)

**ocicl registry names:** `cl-ohm`

---


## cl-fluidinfo

**System Name:** `cl-fluidinfo`

**Purpose:** Common Lisp client for the FluidDB/Fluidinfo database.

**Why Use It:**
- **Fluidinfo Client**: Accesses the Fluidinfo FluidDB service from Common Lisp
- **Dependencies**: Builds on Drakma, cl-json, flexi-streams, bordeaux-threads and split-sequence
- **Test Suite**: Includes the beginnings of tests written with Lift

**Best For:** Developers experimenting with the Fluidinfo service from SBCL.

**Note:** Work in progress, expect breaking changes, and only SBCL is supported.

**Upstream:** [Project source](https://github.com/hdurer/cl-fluiddb)

**ocicl recipes:** [cl-fluidinfo](https://github.com/ocicl/cl-fluidinfo/blob/master/README.org)

**ocicl registry names:** `cl-fluidinfo`

---


## cl-mongo

**System Name:** `cl-mongo`

**Purpose:** Lisp interface to mongo db.

**Why Use It:**
- **Document Operations**: Insert, update and delete documents
- **Querying**: Indexing and searching using regexes
- **Map-Reduce**: Supports JavaScript in the REPL for MongoDB map-reduce
- **Threaded Queries**: `do-query` uses multithreading to process batch results during a query

**Best For:** Working with MongoDB documents from the Lisp REPL.

**Note:** Not a full driver yet; GridFS is not implemented.

**Upstream:** [Project source](https://github.com/fons/cl-mongo)

**ocicl recipes:** [cl-mongo](https://github.com/ocicl/cl-mongo/blob/master/README.org)

---
