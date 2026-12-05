# Numeric: Linear-Algebra

11 libraries

---

## fsvd

**System Name:** `fsvd`

**Purpose:** Implementation of Simon Funk's quasi-SVD (Singular Value Decomposition) algorithm.

**Why Use It:**
- **Quasi-SVD**: Approximation algorithm for SVD
- **Numeric**: Matrix decomposition for data analysis
- **Simple**: Straightforward implementation of Funk's algorithm
- **MIT Licensed**: Permissive licensing

**Best For:** Recommender systems, collaborative filtering, dimensionality reduction.

**Note:** Created by Gabor Melis. Based on Simon Funk's Netflix Prize work.

**ocicl recipes:** [fsvd](https://github.com/ocicl/fsvd/blob/master/README.org)

**ocicl registry names:** `fsvd`

---


## magicl

**System Name:** `magicl`

**Purpose:** Matrix Algebra proGrams In Common Lisp - BLAS/LAPACK wrapper with high-level interface.

**Why Use It:**
- **Linear Algebra**: Comprehensive matrix operations
- **BLAS/LAPACK**: Access to optimized Fortran libraries
- **Pure Lisp Fallback**: MAGICL/CORE works without foreign libs
- **Extensions**: BLAS, LAPACK, Expokit backends
- **High-Level API**: MATLAB/NumPy-like interface
- **Backend Control**: Choose Lisp vs accelerated at runtime
- **Portable**: SBCL, CCL, ECL support

**Best For:** Scientific computing, quantum computing, linear algebra, numerical analysis.

**Note:** Created by Rigetti Computing. Fork of CL-BLAPACK with major improvements.

**ocicl recipes:** [magicl](https://github.com/ocicl/magicl/blob/master/README.org)

**Additional ASDF systems:** `magicl-gen`, `magicl-transcendental`

**ocicl registry names:** `magicl`, `magicl-gen`, `magicl-transcendental`

---


## cl-blas

**System Name:** `cl-clblas`

**Purpose:** Common Lisp binding for clBLAS OpenCL BLAS library.

**Why Use It:**
- **GPU-Accelerated BLAS**: Run Basic Linear Algebra Subprograms on OpenCL devices
- **OpenCL Integration**: Leverage GPU computing for matrix operations
- **CFFI Bindings**: Direct access to clBLAS C API from Lisp
- **Tested**: Verified on NVIDIA GPUs with OpenCL 1.2

**Best For:** High-performance computing, machine learning, scientific computing, and applications needing GPU-accelerated linear algebra.

**Note:** Apache 2.0 license. Requires libclblas-dev system package. Tested on Ubuntu 16.04 with SBCL and NVIDIA GPUs. Depends on clBLAS 2.10 library.

---


## cl-bmas

**System Name:** `cl-bmas`

**Purpose:** C2FFI/cl-autowrap based wrapper for BMAS (Basic Matrix Array Subprograms) library.

**Why Use It:**
- **BMAS Integration**: Provides Lisp bindings to BMAS library for matrix array operations
- **Automatic Bindings**: Uses C2FFI and cl-autowrap for automated foreign function interface generation
- **Production Tested**: Successfully integrated into the numericals library
- **Low-Level Access**: Direct access to BMAS's efficient matrix operations from Common Lisp

**Best For:** Numerical computing projects requiring matrix operations, scientific computing applications, projects already using numericals library, and applications needing efficient linear algebra operations.

**Note:** Requires BMAS library installation. Part of the digikar99 numerical computing ecosystem. Used in production within numericals library.

**ocicl recipes:** [cl-bmas](https://github.com/ocicl/cl-bmas/blob/master/README.org)

**Additional ASDF systems:** `bmas`

**ocicl registry names:** `bmas`

---


## cl-ceigen-lite

**System Name:** `cl-ceigen-lite`

**Purpose:** C2FFI/cl-autowrap wrapper for ceigen_lite numerical library.

**Why Use It:**
- **Eigen Integration**: Provides Lisp bindings to ceigen_lite (lightweight Eigen wrapper)
- **Automatic Bindings**: Uses C2FFI and cl-autowrap for FFI generation
- **Production Integration**: Successfully used in the numericals library
- **Matrix Operations**: Access to Eigen's efficient linear algebra operations

**Best For:** Numerical computing requiring Eigen's matrix operations, scientific computing applications, integration with numericals library, and projects needing high-performance linear algebra.

**Note:** Part of digikar99 numerical ecosystem. Requires ceigen_lite library. Used in production within numericals library. Complements cl-bmas for complete numerical support.

**ocicl recipes:** [cl-ceigen-lite](https://github.com/ocicl/cl-ceigen-lite/blob/master/README.org)

**Additional ASDF systems:** `ceigen-lite`

**ocicl registry names:** `ceigen-lite`

---


## cl-clblas

**System Name:** `cl-clblas`

**Purpose:** Common Lisp binding to clBLAS library for GPU-accelerated linear algebra operations.

**Why Use It:**
- **GPU Acceleration**: Leverage OpenCL for GPU-accelerated BLAS operations
- **OpenCL Integration**: Access clBLAS's GPU computing capabilities from Common Lisp
- **Production Tested**: Verified on Ubuntu with TITAN X (Pascal) GPU
- **Apache Licensed**: Permissive Apache License 2.0

**Best For:** GPU-accelerated linear algebra, high-performance numerical computing, machine learning operations requiring BLAS, scientific computing with GPU resources, and OpenCL-based applications.

**Note:** Apache License 2.0. Requires libclblas-dev (clBLAS 2.10). Tested on SBCL 1.3.16+ with NVIDIA CUDA 8.0.0 and Driver 378.13. Test suite available with prove:run.

**ocicl recipes:** [cl-clblas](https://github.com/ocicl/cl-clblas/blob/master/README.org)

**ocicl registry names:** `cl-clblas`

---


## clem

**System Name:** `clem`

**Purpose:** Matrix library for Common Lisp (Common Lisp Egregious Matrices).

**Why Use It:**
- **Typed Matrices**: Support for various numeric types
- **Non-Consing**: Efficient matrix operations
- **Image Processing**: Designed for image and matrix operations
- **Transform Support**: Interpolation and transformations

**Best For:** Scientific computing, image processing, numerical analysis.

**Note:** BSD license. Optimized for SBCL.

**ocicl recipes:** [clem](https://github.com/ocicl/clem/blob/master/README.org)

**ocicl registry names:** `clem`

---


## linear-algebra

**System Name:** `linear-algebra`

**Purpose:** Linear Algebra for Common Lisp.

**Why Use It:**
- **Matrix Operations**: Comprehensive matrix algebra
- **Vector Operations**: Vector mathematics
- **Linear Solvers**: Gaussian elimination, Cholesky, conjugate gradient
- **Norms**: Vector and matrix norms
- **Data Structures**: Dense, sparse, symmetric, hermitian matrices

**Best For:** Scientific computing, numerical analysis, machine learning, data science.

**Note:** Licensed under MS-PL. Authors: Thomas M. Hermann, Steve Nunez, Brian Eberman. Version 0.3.0.

**ocicl recipes:** [linear-algebra](https://github.com/ocicl/linear-algebra/blob/master/README.org)

**ocicl registry names:** `linear-algebra`

---


## lla

**System Name:** `lla`

**Purpose:** Lisp Linear Algebra.

**Why Use It:**
- **Linear Algebra**: Comprehensive linear algebra operations
- **BLAS/LAPACK**: Bindings to optimized BLAS and LAPACK libraries
- **Matrices**: Matrix operations, factorizations, decompositions
- **Performance**: Native code performance via CFFI
- **Pinned Arrays**: Efficient memory management for foreign calls
- **Factorizations**: LU, QR, Cholesky, SVD factorizations
- **Array Interface**: Clean array-based interface
- **Numerical Computing**: Foundation for scientific computing

**Best For:** Scientific computing, numerical analysis, machine learning, data science, or any application requiring high-performance linear algebra operations.

**ocicl recipes:** [lla](https://github.com/ocicl/lla/blob/master/README.org)

**ocicl registry names:** `lla`

---


## cl-cblas

**System Name:** `cblas`

**Purpose:** C2FFI based wrapper for CBLAS.

**Why Use It:**
- **CBLAS Bindings**: Wrapper for CBLAS generated with c2ffi and cl-autowrap
- **Layout Parameter**: Matrix functions take a LAYOUT argument allowing row-major or column-major matrices
- **No WORK Arguments**: Avoids the WORK parameters of several high-level FORTRAN BLAS functions
- **Array Friendly**: Pointer arguments map naturally to displaced arrays used by numcl and dense-numericals

**Best For:** Calling BLAS routines from Lisp for numeric code, especially with numcl.

**Note:** OpenBLAS is the recommended installation.

**Upstream:** [Project source](https://github.com/digikar99/cl-cblas)

**ocicl recipes:** [cl-cblas](https://github.com/ocicl/cl-cblas/blob/master/README.org)

---


## cl-simple-matrix

**System Name:** `simple-matrix`

**Purpose:** Common Lisp library with basic functions for matrices.

**Why Use It:**
- **Basic Matrix Functions**: Implements some functions to work with matrices
- **Number Elements**: Matrices are 2D arrays of `number`, so integers, rationals, floats and complexes can mix
- **Single File**: Code is in one file and can be loaded directly

**Best For:** A few simple, generic matrix computations.

**Note:** README says it is not for fast work on many big matrices.

**Upstream:** [Project source](https://codeberg.org/glv/cl-simple-matrix)

**ocicl recipes:** [cl-simple-matrix](https://github.com/ocicl/cl-simple-matrix/blob/master/README.org)

**ocicl registry names:** `simple-matrix`

---
