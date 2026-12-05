# Data-Formats: CSV-Tabular

13 libraries

---

## cl-csv

**System Name:** `cl-csv`

**Purpose:** Read and write CSV (Comma-Separated Values) files.

**Why Use It:**
- **Streaming**: Process very large CSVs via streaming reads
- **Flexible Format**: Custom quote, separator, and escape characters
- **Multiline Support**: Handles multiline quoted data
- **Multiple Sources**: Read/write from strings, streams, and files
- **Custom Formatting**: Settable data formatting
- **Good Error Reporting**: Detailed state on error (line/column numbers)
- **BSD License**: Permissive license

**Best For:** Any application needing robust CSV processing.

**ocicl recipes:** [cl-csv](https://github.com/ocicl/cl-csv/blob/master/README.org)

**Additional ASDF systems:** `cl-csv-clsql`, `cl-csv-data-table`

**ocicl registry names:** `cl-csv`, `cl-csv-clsql`, `cl-csv-data-table`

---


## dataloader

**System Name:** `dataloader`

**Purpose:** Universal loader for various data formats (images, audio, data files).

**Why Use It:**
- **Auto-Detection**: Automatically detects file types via libmagic
- **Multiple Formats**: PNG, JPG, TIFF, CSV, TSV, WAV, NPY
- **NUMCL Arrays**: Returns numcl-compatible arrays
- **Consistent Interface**: Uniform interface across formats
- **Image Loading**: Images as width×height×channels arrays
- **Audio Loading**: Sound files as 1D (mono) or 2D (stereo) arrays
- **NumPy**: Load numpy files

**Best For:** Loading image/audio/data files into arrays for machine learning.

**ocicl recipes:** [dataloader](https://github.com/ocicl/dataloader/blob/master/README.org)

**ocicl registry names:** `dataloader`

---


## fare-csv

**System Name:** `fare-csv`

**Purpose:** Read and write CSV files with multiple standard variants.

**Why Use It:**
- **Multiple Standards**: creativyst, RFC 4180, and variants
- **Flexible Separators**: Comma, semicolon, tab, or custom
- **Flexible Quoting**: Double-quote, single-quote, or custom
- **All Variants**: Handles prevailing CSV "standards"
- **Proper Quoting**: Correct quoting when printing
- **Simple API**: `read-csv-file`, `with-rfc4180-csv-syntax`

**Best For:** CSV file parsing and generation with standard compliance.

**Note:** Handles the CSV "standard" chaos comprehensively.

**ocicl recipes:** [fare-csv](https://github.com/ocicl/fare-csv/blob/master/README.org)

**ocicl registry names:** `fare-csv`

---


## cl-arff-parser

**System Name:** `cl-arff-parser`

**Purpose:** Parser for ARFF (Attribute-Relation File Format).

**Why Use It:**
- **ARFF Support**: Parse Weka machine learning file format
- **Simple API**: Easy to use parser
- **Portable**: Works on all major implementations (SBCL, CCL, etc.)
- **Machine Learning**: For ML data exchange
- **Weka Compatible**: Reads Weka dataset files

**Best For:** Machine learning, data science, Weka integration.

**Note:** ARFF is the standard format for Weka ML tool.

**ocicl recipes:** [cl-arff-parser](https://github.com/ocicl/cl-arff-parser/blob/master/README.org)

**ocicl registry names:** `cl-arff-parser`

---


## cl-ltsv

**System Name:** `cl-ltsv`

**Purpose:** LTSV (Labeled Tab-Separated Values) parser for Common Lisp.

**Why Use It:**
- **LTSV Format**: Parse and generate LTSV format (http://ltsv.org/)
- **Log Processing**: Ideal for processing structured log files
- **Simple API**: parse-line for single lines, with-ltsv-from-stream for streaming
- **Bidirectional**: Both parsing and generation support
- **Alist Format**: Returns data as association lists

**Best For:** Log file processing, structured data exchange, web server log analysis.

**Note:** Licensed under LLGPL.

**ocicl recipes:** [cl-ltsv](https://github.com/ocicl/cl-ltsv/blob/master/README.org)

**ocicl registry names:** `cl-ltsv`

---


## csv-validator

**System Name:** `csv-validator`

**Purpose:** Validates tabular CSV data using predefined validations similar to Python's Great Expectations.

**Why Use It:**
- **Data Validation**: Validate CSV data against schemas and rules
- **Parallel Processing**: lparallel support for fast validation of large files
- **Great Expectations Style**: Similar API to Python's data validation library
- **Binary Generation**: Can build standalone validation tools
- **Type Checking**: Validate data types, ranges, and constraints

**Best For:** Data pipelines, ETL processes, data quality assurance, CSV data validation.

**Note:** BSD-3 licensed. Depends on local-time, lparallel, parse-float. Version 1.0.0.

**ocicl recipes:** [csv-validator](https://github.com/ocicl/csv-validator/blob/master/README.org)

**ocicl registry names:** `csv-validator`

---


## dfio

**System Name:** `dfio`

**Purpose:** Data frame I/O library for reading and writing data frames.

**Why Use It:**
- **CSV Support**: Read and write CSV files to data frames
- **R Data Files**: Read RData files
- **HTTP Downloads**: Download data files via Dexador
- **Lisp-Stat Integration**: Part of Lisp-Stat ecosystem
- **Delimited Text**: Handle various delimited text formats

**Best For:** Data science, statistical computing, CSV processing, data frames.

**Note:** MS-PL License. By Steve Nunez. Part of Lisp-Stat project.

**ocicl recipes:** [dfio](https://github.com/ocicl/dfio/blob/master/README.org)

**ocicl registry names:** `dfio`

---


## CSV

**System Name:** `csv`

**Purpose:** Read and convert CSV (Comma Separated Values) data into Lisp lists.

**Why Use It:**
- **Simple CSV Reading**: Parse CSV files into native Lisp data structures
- **Native Implementation**: Pure Lisp implementation without external dependencies
- **Direct Conversion**: Convert CSV data directly into lists for easy manipulation

**Best For:** Reading CSV files into Lisp data structures for processing and analysis.

**Note:** Licensed under GNU GPL, version 3.

**ocicl recipes:** [CSV](https://github.com/ocicl/CSV/blob/master/README.org)

**ocicl registry names:** `csv`

---


## csv-parser

**System Name:** `csv-parser`

**Purpose:** CSV parsing/writing utilities, a la Microsoft Excel.

**Why Use It:**
- **Excel Compatibility**: Handles CSV files the way Excel does
- **Simple API**: Straightforward parsing and writing functions
- **Lightweight**: Single-file implementation
- **Proven**: Well-tested CSV handling

**Best For:** Reading and writing CSV files with Excel-compatible behavior.

**Note:** Licensed under LLGPL. Author: Alain Picard.

**ocicl recipes:** [csv-parser](https://github.com/ocicl/csv-parser/blob/master/README.org)

**ocicl registry names:** `csv-parser`

---


## read-csv

**System Name:** `read-csv`

**Purpose:** A library for reading CSV data from streams.

**Why Use It:**
- **CSV Parsing**: Read comma-separated value files
- **Stream-based**: Efficient streaming CSV reader
- **Simple API**: Easy to use CSV parsing
- **No Dependencies**: Zero external dependencies
- **Public Domain**: CC0 license, completely free to use
- **Lightweight**: Minimal, focused implementation

**Best For:** Data import, processing CSV files, reading spreadsheet exports, or any application requiring CSV parsing.

**ocicl recipes:** [read-csv](https://github.com/ocicl/read-csv/blob/master/README.org)

**ocicl registry names:** `read-csv`

---


## conserve

**System Name:** `conserve`

**Purpose:** A tiny library for reading and writing RFC 4180 CSV data.

**Why Use It:**
- **RFC 4180 CSV**: Reads and writes CSV data per RFC 4180
- **Tiny**: About 200 lines of code
- **No Dependencies**: Has no dependencies

**Best For:** Simple CSV reading and writing without extra dependencies.

**Upstream:** [Project source](https://github.com/sjl/conserve)

**ocicl recipes:** [conserve](https://github.com/ocicl/conserve/blob/main/README.org)

**ocicl registry names:** `conserve`

---


## fast-csv

**System Name:** `fast-csv`

**Purpose:** Fast, RFC 4180 compliant CSV parser/writer for Common Lisp.

**Why Use It:**
- **RFC 4180 Compliant**: Strict adherence to CSV standard
- **High Performance**: Optimized for speed
- **Read and Write**: Both parsing and generation
- **Standards Compliant**: Follows official CSV specification
- **Efficient**: Fast processing of large CSV files

**Best For:** Applications requiring high-performance, standards-compliant CSV processing.

**Note:** Focuses on performance while maintaining strict RFC 4180 compliance.

**ocicl recipes:** [fast-csv](https://github.com/ocicl/fast-csv/blob/master/README.org)

**ocicl registry names:** `fast-csv`

---


## vellum-csv

**System Name:** `vellum-csv`

**Purpose:** CSV integration for Vellum tables.

**Why Use It:**
- **CSV Import**: `vellum:copy-from :csv` reads tables from CSV files, with header and column options
- **CSV Export**: `vellum:copy-to :csv` writes tables to CSV
- **Command Input**: Supports `cl-ds.fs:command` input, handy for compressed CSV files
- **Large Files**: `csv-range` can aggregate files too large for memory, using reservoir sampling or sketches from CL-DS

**Best For:** Best for moving CSV data in and out of Vellum tables.

**Note:** Only numbers and strings are converted by default; other types need `from-string` and `to-string` methods.

**Upstream:** [Project source](https://github.com/sirherrbatka/vellum-csv)

**ocicl recipes:** [vellum-csv](https://github.com/ocicl/vellum-csv/blob/master/README.org)

**ocicl registry names:** `vellum-csv`

---
