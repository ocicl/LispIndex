# Science: Bioinformatics

3 libraries

---

## cl-sam

**System Name:** `cl-sam`

**Purpose:** DNA sequence alignment data manipulation in SAM/BAM format.

**Why Use It:**
- **SAM/BAM Support**: Read BAM, write both SAM and BAM
- **De Novo Creation**: Create BAM records from scratch
- **Header Manipulation**: Create and merge headers systematically
- **External Sorting**: Merge sort with custom predicates
- **FFI to zlib**: C interface for compression

**Best For:** Bioinformatics, genomics, DNA sequencing analysis, computational biology.

**Note:** Faster than scripting bindings for some operations. Includes LIFT tests.

**ocicl recipes:** [cl-sam](https://github.com/ocicl/cl-sam/blob/master/README.org)

---


## cl-gene-searcher

**System Name:** `cl-gene-searcher`

**Purpose:** Common lisp libraries to search for genes of interest in HG18 or HG19.

**Why Use It:**
- **Local Gene Lookup**: Searches UCSC gene information from a local database
- **Name Queries**: `query-gene-by-name` looks up one or more genes by name
- **Range Queries**: `query-gene-by-range` finds genes in a chromosome region with `:chr`, `:start` and `:stop`
- **SQLite Backend**: Uses an sqlite database, hg18 in the README

**Best For:** Looking up UCSC gene records by name or genomic location without network access.

**Note:** README says API-based UCSC access is planned and the hg19 database is not yet available.

**Upstream:** [Project source](https://github.com/TheDarkTrumpet/cl-gene-searcher)

**ocicl recipes:** [cl-gene-searcher](https://github.com/ocicl/cl-gene-searcher/blob/master/README.org)

---


## faster

**System Name:** `faster`

**Purpose:** Pure Common Lisp library for parsing FASTQ files and multithreading their processing.

**Why Use It:**
- **FASTQ Processing**: Library for working with FASTQ files in bioinformatics
- **Record Loop**: `faster:run` calls a work function on each record and an output function on each result
- **Multithreading**: Optional worker threads while keeping output unmangled

**Best For:** Bioinformatics code that loops over FASTQ records and writes a result per record.

**Upstream:** [Project source](https://github.com/sjl/faster)

**ocicl recipes:** [faster](https://github.com/ocicl/faster/blob/main/README.org)

**ocicl registry names:** `faster`

---
