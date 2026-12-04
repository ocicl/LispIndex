# System: Resource-Management

6 libraries

---

## anypool

**System Name:** `anypool`

**Purpose:** General-purpose connection pooling library.

**Why Use It:**
- **Connection Pooling**: Generic connection pool for any resource type
- **Configurable Limits**: Set max open and idle connection counts
- **Health Checking**: Ping function to verify connection health
- **Database Pools**: Commonly used for database connection pooling
- **Resource Management**: Pool any expensive-to-create resources

**Best For:** Applications needing connection pools, especially database connection pooling.

**Note:** Alpha quality - API likely to change.

**ocicl recipes:** [anypool](https://github.com/ocicl/anypool/blob/master/README.org)

**ocicl registry names:** `anypool`

---


## garbage-pools

**System Name:** `garbage-pools`

**Purpose:** APR Pools-style resource management for automatic cleanup of resources.

**Why Use It:**
- **Resource Management**: Automatic cleanup on scope exit
- **CFFI Integration**: Perfect for foreign memory management
- **Pool-Based**: Hierarchical resource allocation
- **Generic**: Works with streams, files, foreign pointers
- **Cleanup Registration**: Register cleanup functions per object
- **defcleanup**: Bind cleanup functions to object types

**Best For:** Managing foreign resources, file handles, network connections.

**Note:** Inspired by Apache Portable Runtime pools.

**ocicl recipes:** [garbage-pools](https://github.com/ocicl/garbage-pools/blob/master/README.org)

**ocicl registry names:** `garbage-pools`

---


## disposable

**System Name:** `disposable`

**Purpose:** Generic dispose pattern with with-disposable macro.

**Why Use It:**
- **Resource Cleanup**: Automatic resource disposal
- **Generic Dispose**: Generic dispose method for custom types
- **Unwind-Protect**: Ensures cleanup with unwind-protect
- **Common Pattern**: Standardized disposable pattern

**Best For:** Resource management, RAII pattern, cleanup, file handles.

**Note:** Common disposable pattern extracted to reusable library.

**ocicl recipes:** [disposable](https://github.com/ocicl/disposable/blob/master/README.org)

**ocicl registry names:** `disposable`

---


## asdf-finalizers

**System Name:** `asdf-finalizers`

**Purpose:** Enforced calling of finalizers for Lisp code.

**Why Use It:**
- **Cleanup Guarantee**: Ensure cleanup code runs even with non-local exits
- **ASDF Integration**: Seamless integration with ASDF build system
- **Resource Management**: Proper handling of resources like files and connections
- **Initialization Support**: Complementary initialization facilities

**Best For:** Reliable resource management and cleanup in ASDF systems.

**Note:** Licensed under MIT. Author: Francois-Rene Rideau.

**ocicl recipes:** [asdf-finalizers](https://github.com/ocicl/asdf-finalizers/blob/master/README.org)

**Additional ASDF systems:** `list-of`

**ocicl registry names:** `asdf-finalizers`, `list-of`

---


## pooler

**System Name:** `pooler`

**Purpose:** Generic thread-safe pooling facility for your library.

**Why Use It:**
- **Connection Pools**: Perfect for database connection pooling
- **Thread-Safe**: Concurrent access via bordeaux-threads or sb-concurrency
- **Automatic Creation**: Pool items created on-demand when fetched
- **Idle Timeout**: Automatic cleanup and refresh of stale pool items
- **Threshold Management**: Maintains optimal number of pooled items
- **Generic**: Works with any type of resource, not just connections
- **Fast**: Minimal overhead for pooling operations
- **MIT License**: Permissive licensing

**Best For:** Applications requiring connection pooling, worker thread pools, or managing any expensive-to-create reusable resources.

**ocicl recipes:** [pooler](https://github.com/ocicl/pooler/blob/master/README.org)

**ocicl registry names:** `pooler`

---


## trivial-deprecate

**System Name:** `trivial-deprecate`

**Purpose:** A library implementing a simple deprecation mechanism.

**Upstream:** [Project source](https://github.com/Shinmera/trivial-deprecate)

**ocicl recipes:** [trivial-deprecate](https://github.com/ocicl/trivial-deprecate/blob/master/README.org)

**ocicl registry names:** `trivial-deprecate`

---
