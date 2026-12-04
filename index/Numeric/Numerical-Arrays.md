# Numeric: Numerical-Arrays

3 libraries

---

## numcl

**System Name:** `numcl`

**Purpose:** Numpy clone in Common Lisp with array-based numerical computing.

**Why Use It:**
- **Numpy API**: Closely follows numpy function names/parameters
- **asarray/reshape/arange**: Array creation and manipulation
- **Type Correct**: Returns most specific array-element-type
- **zeros/ones**: Array initialization
- **Mathematical Operations**: Full numpy-like math operations
- **Broadcasting**: Numpy-style broadcasting
- **Zero Overhead**: Fully inlined, compiler-optimized
- **CL Arrays**: Uses native Common Lisp arrays

**Best For:** Numerical computing, scientific computing, data analysis, ML.

**Note:** Pure CL implementation. LGPL licensed. IBM copyright.

**ocicl recipes:** [numcl](https://github.com/ocicl/numcl/blob/master/README.org)

**ocicl registry names:** `numcl`

---


## dense-arrays

**System Name:** `dense-arrays`

**Purpose:** NumPy-like dense arrays with strides, offsets, and slicing.

**Why Use It:**
- **NumPy-like**: Similar API to NumPy arrays
- **Strides & Offsets**: Multi-dimensional strides and offsets
- **Copy-Free Slicing**: View-based slicing without copying
- **Layout Control**: Row-major or column-major layouts
- **Pretty Printing**: Respects *print-array*, *print-length*, *print-level*
- **Broadcasting**: NumPy-style broadcasting support

**Best For:** Numerical computing, scientific computing, matrix operations, NumPy-like workflows.

**Note:** Not a drop-in replacement for built-in arrays. See dense-arrays-plus for extras.

**ocicl recipes:** [dense-arrays](https://github.com/ocicl/dense-arrays/blob/master/README.org)

**Additional ASDF systems:** `dense-arrays-plus-lite`, `dense-arrays-plus`

**ocicl registry names:** `dense-arrays`, `dense-arrays-plus`, `dense-arrays-plus-lite`

---


## mgl-mat

**System Name:** `mgl-mat`

**Purpose:** Multi-dimensional array library with BLAS, CUBLAS, and CUDA support.

**Why Use It:**
- **BLAS Integration**: Efficient linear algebra via BLAS/CUBLAS
- **CUDA Support**: GPU acceleration for matrix operations
- **Foreign Interface**: Efficient interfacing to C/CUDA code
- **Convolution**: Neural network convolution operations
- **Max Pooling**: Pooling operations for neural networks
- **Static Vectors**: Integration with static-vectors for stable memory

**Best For:** Machine learning, numerical computing, GPU-accelerated applications.

**ocicl recipes:** [mgl-mat](https://github.com/ocicl/mgl-mat/blob/master/README.org)

**ocicl registry names:** `mgl-mat`

---
