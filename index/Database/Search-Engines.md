# Database: Search-Engines

4 libraries

---

## montezuma

**System Name:** `montezuma`

**Purpose:** Full-text search engine library (Lucene/Ferret port to Common Lisp).

**Why Use It:**
- **Full-Text Search**: Lucene-based indexing and search
- **Indexing**: Create searchable indexes from text
- **Query Support**: Query language
- **Portable**: Tested on SBCL and CCL
- **Based on Ferret/Lucene**: Port of Ferret/Lucene search technology

**Best For:** Text search, document indexing, search applications.

**Note:** Port from Ruby's Ferret and Java's Lucene. Tutorial available.

**ocicl recipes:** [montezuma](https://github.com/ocicl/montezuma/blob/master/README.org)

**ocicl registry names:** `montezuma`

---


## cl-elasticsearch

**System Name:** `cl-elastic`

**Purpose:** Simple interface for Elasticsearch without additional DSL abstraction.

**Why Use It:**
- **Direct Mapping**: Translate Elasticsearch docs directly to working code without DSL
- **Keyword Support**: Optional keyword arguments for cleaner syntax
- **Hash Table Syntax**: Reader macro for literal hashmap construction

**Best For:** Search integration, full-text search, analytics, log aggregation.

**Note:** MIT License.

**ocicl recipes:** [cl-elastic](https://github.com/ocicl/cl-elastic/blob/master/README.org), [cl-elasticsearch](https://github.com/ocicl/cl-elasticsearch/blob/master/README.org)

**ocicl registry names:** `cl-elastic`

---


## lassie

**System Name:** `lassie`

**Purpose:** Library for Latent Semantic Indexing.

**Why Use It:**
- **LSI/LSA**: Latent Semantic Indexing/Analysis
- **Text Analysis**: Document similarity and retrieval
- **SVD**: Singular Value Decomposition via fsvd
- **Search**: Semantic search capabilities

**Best For:** Document search, text mining, information retrieval, semantic analysis.

**Note:** Licensed under MIT. Author: Gabor Melis. Version 0.0.1.

**ocicl recipes:** [lassie](https://github.com/ocicl/lassie/blob/master/README.org)

**ocicl registry names:** `lassie`

---


## cl-sphinx

**System Name:** `sphinx`

**Purpose:** A Common Lisp client for the Sphinx search server.

**Upstream:** [Project source](https://github.com/archimag/cl-sphinx)

**ocicl recipes:** [cl-sphinx](https://github.com/ocicl/cl-sphinx/blob/master/README.org)

---
