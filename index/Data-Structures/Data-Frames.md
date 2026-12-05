# Data-Structures: Data-Frames

8 libraries

---

## data-frame

**System Name:** `data-frame`

**Purpose:** Data frames for Common Lisp (two-dimensional array-like structure).

**Why Use It:**
- **Data Science**: Essential for statistical and data analysis work
- **Lisp-Stat**: Part of the Lisp-Stat ecosystem
- **Column-Oriented**: Each column contains one variable
- **Row-Oriented**: Each row contains one observation
- **Comprehensive Docs**: Well-documented with manuals

**Best For:** Statistical computing and data analysis in Common Lisp.

**Note:** Part of the Lisp-Stat project.

**ocicl recipes:** [data-frame](https://github.com/ocicl/data-frame/blob/master/README.org)

**ocicl registry names:** `data-frame`

---


## data-table

**System Name:** `data-table`

**Purpose:** Data-table data structure with rows, columns, names, and types.

**Why Use It:**
- **Tabular Data**: Handle tabular data with column names/types
- **Database Integration**: Easier interaction with databases
- **Type Conversion**: Auto-convert strings to Lisp values
- **Data Comparison**: Compare data from two tables
- **Sub-tables**: Extract sub-tables from larger tables
- **Format Conversion**: Convert to/from lists of alists/plists

**Best For:** Working with tabular data from databases or spreadsheets.

**ocicl recipes:** [data-table](https://github.com/ocicl/data-table/blob/master/README.org)

**Additional ASDF systems:** `data-table-clsql`

**ocicl registry names:** `data-table`, `data-table-clsql`

---


## cl-simple-table

**System Name:** `cl-simple-table`

**Purpose:** Simple in-memory table operations and CSV/TSV support.

**Why Use It:**
- **Tabular Data**: Arrays-based table and row abstractions
- **CSV/TSV Import**: Read comma and tab-separated files
- **SQL-Like Queries**: Select, distinct, where, order-by, top operations
- **Filter Combinators**: where-filter, where-and, where-or for complex filtering
- **No Dependencies**: Pure Common Lisp implementation
- **File I/O**: Direct CSV/TSV file reading and parsing

**Best For:** Data analysis, CSV processing, simple database operations, data exploration.

**Note:** MIT License. Perfect for quick tabular data manipulation.

**ocicl recipes:** [cl-simple-table](https://github.com/ocicl/cl-simple-table/blob/master/README.org)

**ocicl registry names:** `cl-simple-table`

---


## cl-data-frame

**System Name:** `cl-data-frame`

**Purpose:** Data frames for Common Lisp.

**Upstream:** [Project source](https://github.com/tpapp/cl-data-frame)

**ocicl recipes:** [cl-data-frame](https://github.com/ocicl/cl-data-frame/blob/master/README.org)

---


## ls-server

**System Name:** `ls-server`

**Purpose:** HTTP server for Lisp-Stat, serving plots, data frames, and DataTables views.

**Why Use It:**
- **Lisp-Stat Server**: HTTP server for the Lisp-Stat system, built on Hunchentoot
- **Browser Layer**: A lightweight browser-facing layer over Lisp-Stat data frames and registered plots
- **Endpoints**: Provides data, table and plot endpoints

**Best For:** Serving Lisp-Stat data frames and plots to a browser.

**Upstream:** [Project source](https://github.com/Lisp-Stat/ls-server)

**ocicl recipes:** [ls-server](https://github.com/ocicl/ls-server/blob/main/README.org)

---


## teddy

**System Name:** `teddy`

**Purpose:** A data framework for Common Lisp.

**Why Use It:**
- **Data Frames**: Common Lisp facilities for working with data frames
- **Slicing And Joining**: Define data frames, slice them in different ways and join them
- **Statistics**: Shows statistics about the data

**Best For:** Experimenting with pandas-style tabular data in Lisp.

**Note:** A proof of concept whose API will change.

**Upstream:** [Project source](https://github.com/40ants/teddy)

**ocicl recipes:** [teddy](https://github.com/ocicl/teddy/blob/master/README.org)

**ocicl registry names:** `teddy`

---


## vellum

**System Name:** `vellum`

**Purpose:** Data Frames for Common Lisp.

**Why Use It:**
- **Data Frames**: Data frame library for Common Lisp
- **Interactive Use**: Designed to be easy to learn and use, especially interactively
- **Column Access**: Refer to columns by name instead of tracking column numbers in vectors of vectors
- **Format Plugins**: Companion systems add binary, CSV, Postgres and CLIM table support

**Best For:** Best for data processing and analysis in Lisp that would otherwise use vectors of vectors.

**Upstream:** [Project source](https://github.com/sirherrbatka/vellum)

**ocicl recipes:** [vellum](https://github.com/ocicl/vellum/blob/master/README.org)

**ocicl registry names:** `vellum`

---


## vellum-clim

**System Name:** `vellum-clim`

**Purpose:** McCLIM integration for Vellum tables.

**Why Use It:**
- **Table Viewer**: Simple table viewer built on McCLIM
- **Easy Invocation**: Call `vellum:show` with `:clim` as the first argument

**Best For:** Best for quickly viewing small Vellum tables in a CLIM window.

**Note:** View only with no interactivity, and suitable only for small tables.

**Upstream:** [Project source](https://github.com/sirherrbatka/vellum-clim)

**ocicl recipes:** [vellum-clim](https://github.com/ocicl/vellum-clim/blob/master/README.org)

**ocicl registry names:** `vellum-clim`

---
