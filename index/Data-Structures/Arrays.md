# Data-Structures: Arrays

12 libraries

---

## abstract-arrays

**System Name:** `abstract-arrays`

**Purpose:** Provides an abstract array protocol with a metaclass and unified array operations.

**Why Use It:**
- **Custom Array Types**: Create array-like classes with custom storage and behavior
- **Unified Interface**: Standard array operations (`aref`, `array-dimensions`, etc.) work on custom types
- **CLOS Integration**: Uses metaclass `abstract-array-class` for extensibility
- **Storage Abstraction**: Separate logical array interface from underlying storage representation

**Best For:** Implementing custom array types (e.g., GPU arrays, memory-mapped arrays, sparse arrays) with standard array interface.

**Note:** Beta status - API may change.

**ocicl recipes:** [abstract-arrays](https://github.com/ocicl/abstract-arrays/blob/master/README.org)

**ocicl registry names:** `abstract-arrays`

---


## array-operations

**System Name:** `array-operations`

**Purpose:** Collection of functions and macros for manipulating Common Lisp arrays and data frames.

**Why Use It:**
- **Array Manipulation**: Comprehensive array operations beyond CL standard
- **Data Frame Support**: Works with Lisp-Stat data frames
- **Slicing**: Array slicing and indexing operations
- **Transformation**: Reshape, transpose, and transform arrays
- **Lisp-Stat Ecosystem**: Part of the Lisp-Stat statistical computing ecosystem

**Best For:** Scientific computing, data analysis, and statistical programming with Lisp-Stat.

**ocicl recipes:** [array-operations](https://github.com/ocicl/array-operations/blob/master/README.org)

**ocicl registry names:** `array-operations`

---


## array-utils

**System Name:** `array-utils`

**Purpose:** Array manipulation utilities (part of Shinmera ecosystem).

**Why Use It:**
- **Array Utilities**: Additional array operation functions
- **Convenience Functions**: Common array patterns made simple
- **Shinmera Ecosystem**: Consistent with other Shinmera libraries

**Best For:** Projects using Shinmera libraries needing additional array utilities.

**ocicl recipes:** [array-utils](https://github.com/ocicl/array-utils/blob/master/README.org)

**ocicl registry names:** `array-utils`

---


## aplesque

**System Name:** `aplesque`

**Purpose:** APL-inspired array manipulation functions for Common Lisp.

**Why Use It:**
- **Array-Oriented**: APL-style array operations and manipulations
- **Concise Notation**: Compact expressions for complex array transformations
- **Functional Style**: Compose array operations functionally
- **High-Level Operations**: Reshape, transpose, reduce, and scan operations

**Best For:** Array processing, numerical computing, data transformation, scientific computing.

**Note:** Brings APL's array programming paradigm to Common Lisp.

---


## cl-slice

**System Name:** `cl-slice`

**Purpose:** Array slicing DSL for Common Lisp.

**Why Use It:**
- **Array Slicing**: Pythonic array slicing for Common Lisp
- **Range Syntax**: cons, including, head, tail slice specifications
- **Dimension Dropping**: Singleton slices drop dimensions
- **Bit Vector Masks**: Use bit vectors as selection masks
- **Negative Indexing**: Python-style negative indices from end
- **Extensible DSL**: Define custom slice semantics via canonical-representation

**Best For:** Numerical computing, array manipulation, data analysis, matrix operations.

**Note:** Abandoned. Superseded by https://github.com/Lisp-Stat/select

**ocicl recipes:** [cl-slice](https://github.com/ocicl/cl-slice/blob/master/README.org)

**ocicl registry names:** `cl-slice`

---


## dynamic-array

**System Name:** `dynamic-array`

**Purpose:** An optimized 1-dimensional array of fixnums that automatically re-adjusts in size.

**Why Use It:**
- **Auto-Resizing**: Automatically grows as needed
- **Optimized**: Specialized for fixnum storage
- **Performance**: Fast operations on integer arrays
- **Simple API**: Easy-to-use dynamic array implementation

**Best For:** Applications needing efficient dynamic integer arrays.

**Note:** Licensed under MIT. Author: Michael Fiano.

**ocicl recipes:** [dynamic-array](https://github.com/ocicl/dynamic-array/blob/master/README.org)

**ocicl registry names:** `dynamic-array`

---


## listoflist

**System Name:** `listoflist`

**Purpose:** Makes listoflist an xarray'able data structure.

**Why Use It:**
- **Data Structure**: Specialized list-of-lists data structure
- **XArray Integration**: Works with xarray for array-like operations
- **Statistical Computing**: Foundation for statistical data structures
- **Testing**: Includes clunit-based unit tests
- **Data Organization**: Tabular data representation
- **Array Interface**: Array-like interface for nested lists

**Best For:** Statistical computing, data analysis projects, or applications requiring tabular data structures compatible with xarray.

**ocicl recipes:** [listoflist](https://github.com/ocicl/listoflist/blob/master/README.org)

**ocicl registry names:** `listoflist`

---


## trivial-adjust-simple-array

**System Name:** `trivial-adjust-simple-array`

**Purpose:** A tiny utility to change array size ensuring it is simple.

**Why Use It:**
- **Array Resizing**: Resize simple arrays
- **Simple Arrays**: Maintain simple array property
- **Alexandria**: Utility support
- **Parachute Tests**: Comprehensive testing
- **MIT License**: Permissive license

**Best For:** Applications needing to resize arrays while ensuring they remain simple arrays for performance.

**ocicl recipes:** [trivial-adjust-simple-array](https://github.com/ocicl/trivial-adjust-simple-array/blob/master/README.org)

**ocicl registry names:** `trivial-adjust-simple-array`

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


## xarray

**System Name:** `xarray`

**Purpose:** Array manipulation and operations library.

**Why Use It:**
- **Array Operations**: Extended array manipulation
- **Views**: Array views without copying
- **Iterate Integration**: Works with Iterate
- **Metabang-Bind**: Binding support
- **Sequences**: Array sequence operations
- **Anaphora**: Anaphoric macros support
- **MIT License**: Permissive licensing

**Best For:** Numerical computing, data processing, or applications requiring advanced array manipulation beyond standard CL.

**ocicl recipes:** [xarray](https://github.com/ocicl/xarray/blob/master/README.org)

**ocicl registry names:** `xarray`

---


## unboxables

**System Name:** `unboxables`

**Purpose:** A simple wrapper around CFFI to enable contiguously allocated arrays of structures in Common Lisp.

**Why Use It:**
- **Contiguous Structs**: Wraps CFFI to allow contiguously allocated arrays of structures
- **Primitive Definition**: `define-unboxable-primitive` defines a type with typed slots, a constructor and accessors

**Best For:** Best for experimenting with arrays of foreign-style structures in Lisp.

**Note:** Proof of concept; the README recommends cffi-object for something more production quality.

**Upstream:** [Project source](https://github.com/digikar99/unboxables)

**ocicl recipes:** [unboxables](https://github.com/ocicl/unboxables/blob/master/README.org)

**ocicl registry names:** `unboxables`

---


## Xecto

**System Name:** `xecto`

**Purpose:** Vectors and operations on vectors in Common Lisp.

**Why Use It:**
- **Array Parallelism**: Library for regular array parallelism in Common Lisp
- **Reshaping**: Arrays are a flat data vector plus shape, so slicing and transposition are nearly free
- **Bulk Operations**: Provides map, reduce and scan
- **Typed Arrays**: Arrays are typed, currently only double floats

**Best For:** Experimenting with simple array-parallel computations expressed without hand-written loops.

**Note:** The README is a design sketch and several features are marked as not yet implemented.

**Upstream:** [Project source](https://github.com/pkhuong/Xecto)

**ocicl recipes:** [Xecto](https://github.com/ocicl/Xecto/blob/master/README.org)

**ocicl registry names:** `xecto`

---
