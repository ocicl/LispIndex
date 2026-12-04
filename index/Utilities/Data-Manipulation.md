# Utilities: Data-Manipulation

6 libraries

---

## group-by

**System Name:** `group-by`

**Purpose:** Group data into trees based on common/shared values.

**Why Use It:**
- **Grouping**: Group lists by key into alists
- **Trees**: Build hierarchical grouped structures
- **Multiple Implementations**: List or hash-table based
- **Performance Choice**: Choose implementation based on performance needs
- **grouped-list CLOS**: CLOS object for grouped data
- **Multiple Keys**: Group by multiple keys hierarchically

**Best For:** Organizing and querying hierarchically grouped data.

**Note:** Useful for reporting and data organization.

**ocicl recipes:** [group-by](https://github.com/ocicl/group-by/blob/master/README.org)

**ocicl registry names:** `group-by`

---


## data-lens

**System Name:** `data-lens`

**Purpose:** Language for expressing data manipulations as composed operations.

**Why Use It:**
- **Functional Composition**: Compose data transformations
- **Lens-like Operations**: over, transform, juxt, slice, etc.
- **Primitive Operations**: Build complex transformations from simple ones
- **List Processing**: Advanced list manipulation
- **Sorting/Filtering**: Integrated sort and filter operations
- **Readable**: Declarative data transformation syntax

**Best For:** Complex data transformations, functional data processing.

**Note:** Brings lens-like functional patterns to Common Lisp.

**ocicl recipes:** [data-lens](https://github.com/ocicl/data-lens/blob/master/README.org)

**ocicl registry names:** `data-lens`

---


## cl-general-accumulator

**System Name:** `general-accumulator`

**Purpose:** A general-purpose, extensible value accumulator.

**Why Use It:**
- **Accumulation**: Collect and combine values flexibly
- **Extensible**: Add custom accumulation strategies
- **Generic**: Works with various data types and operations

**Best For:** Data aggregation, fold operations, statistical computations.

**Note:** CC0 (public domain) by Teemu Likonen.

**ocicl recipes:** [cl-general-accumulator](https://github.com/ocicl/cl-general-accumulator/blob/master/README.org)

**ocicl registry names:** `general-accumulator`

---


## cl-groupby

**System Name:** `cl-groupby`

**Purpose:** Scala-style groupBy functionality for efficient data grouping.

**Why Use It:**
- **Performance**: O(n) grouping vs quadratic naive approach
- **Simple API**: Single higher-order function
- **Comprehensive**: Group by any function
- **Practical**: Solves real performance bottlenecks

**Best For:** Data processing, collection manipulation, performance-critical grouping.

**Note:** Standalone utility function. MIT license.

**ocicl recipes:** [cl-groupby](https://github.com/ocicl/cl-groupby/blob/master/README.org)

**Additional ASDF systems:** `groupby`

**ocicl registry names:** `groupby`

---


## dynamic-collect

**System Name:** `dynamic-collect`

**Purpose:** Dynamic, continuable, and abortable collection of data.

**Why Use It:**
- **Dynamic Collection**: Collect data from anywhere in code without explicit pipelines
- **Composable**: Tag-based composition allows nested collection contexts
- **Early Termination**: Abort collection with continuep parameter for error handling
- **Clean Code**: Avoids threading collection parameters through function calls
- **Code Analysis**: Originally designed for collecting warnings and errors during analysis
- **Simple API**: Just WITH-DYNAMIC-COLLECTION and COLLECT macros

**Best For:** Code analysis tools, warning/error collection, validation frameworks, data gathering from deep call stacks.

**Note:** BSD 3-clause license. By Robert Smith. Elegant solution for collecting data without polluting function signatures.

**ocicl recipes:** [dynamic-collect](https://github.com/ocicl/dynamic-collect/blob/master/README.org)

**ocicl registry names:** `dynamic-collect`

---


## select

**System Name:** `select`

**Purpose:** DSL for array and data-frame slicing and selection.

**Why Use It:**
- **Array Slicing**: Powerful array indexing and slicing operations
- **Data Frame Support**: Works with data frames for data science
- **DSL**: Domain-specific language for selections
- **Lisp-Stat Integration**: Part of the Lisp-Stat ecosystem
- **Sampling**: Random sampling capabilities
- **Anaphoric Macros**: Convenient selection syntax
- **MS-PL License**: Microsoft Public License

**Best For:** Data analysis, scientific computing, or any application requiring sophisticated array slicing and data frame operations.

**ocicl recipes:** [select](https://github.com/ocicl/select/blob/master/README.org)

**ocicl registry names:** `select`

---
