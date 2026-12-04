# Text: Search

3 libraries

---

## montezuma

**System Name:** `montezuma`

**Purpose:** Full-text search engine library (Lucene/Ferret port to Common Lisp).

**Why Use It:**
- **Full-Text Search**: Lucene-based indexing and search
- **Indexing**: Create searchable indexes from text
- **Query Support**: Powerful query language
- **Portable**: Tested on SBCL and CCL
- **Based on Ferret/Lucene**: Proven search technology

**Best For:** Text search, document indexing, search applications.

**Note:** Port from Ruby's Ferret and Java's Lucene. Tutorial available.

**ocicl recipes:** [montezuma](https://github.com/ocicl/montezuma/blob/master/README.org)

**ocicl registry names:** `montezuma`

---


## cl-migemo

**System Name:** `cl-migemo`

**Purpose:** C/Migemo binding for Common Lisp.

**Why Use It:**
- **Japanese Incremental Search**: Migemo-style incremental search using romanization
- **C/Migemo Binding**: CFFI bindings to libmigemo
- **Japanese Text Search**: Search Japanese text using ASCII input

**Best For:** Japanese text editors, search applications, Japanese text processing tools.

**Note:** Requires libmigemo to be installed. Licensed under MIT.

**ocicl recipes:** [cl-migemo](https://github.com/ocicl/cl-migemo/blob/master/README.org)

**ocicl registry names:** `cl-migemo`

---


## lassie-20240503-209b343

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
