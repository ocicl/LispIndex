# Database: Document-Store

1 libraries

---

## cl-naive-store

**System Name:** `cl-naive-store`

**Purpose:** Log-structured document store with in-memory querying.

**Why Use It:**
- **Persisted Storage**: Write documents to files for durability
- **In-Memory Queries**: Fast lookups and queries with data loaded in memory
- **Lazy Loading**: Load data only when needed
- **Indexing**: Document and key-value indexing with custom indexes
- **Sharding**: Break collections into smaller files based on document data
- **Layered Design**: Choose functionality level via different package combinations
- **Schemas**: Define database structures with schema files

**Best For:** Document databases, application data storage, embedded databases, prototyping.

**Note:** MIT License. Plists for human-readable persistence.

**ocicl recipes:** [cl-naive-store](https://github.com/ocicl/cl-naive-store/blob/master/README.org)

**ocicl registry names:** `cl-naive-store`

---
