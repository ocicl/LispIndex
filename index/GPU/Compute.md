# GPU: Compute

7 libraries

---

## cl-cuda

**System Name:** `cl-cuda`

**Purpose:** CUDA integration for GPU computing in Common Lisp.

**Why Use It:**
- **GPU acceleration**: Write CUDA kernels in Lisp-like syntax
- **Automatic compilation**: Compile to CUDA C and manage GPU memory
- **High performance**: Leverage NVIDIA GPUs for parallel computation

**Best For:** Scientific computing, machine learning, image processing, and compute-intensive parallel algorithms.

**Note:** MIT license. Version 0.1. By Masayuki Takagi. Requires CUDA SDK.

**ocicl recipes:** [cl-cuda](https://github.com/ocicl/cl-cuda/blob/master/README.org)

**ocicl registry names:** `cl-cuda`

---


## cl-opencl

**System Name:** `cl-opencl`

**Purpose:** CFFI bindings for OpenCL and Lisp wrapper API.

**Why Use It:**
- **GPU Computing**: Access GPU acceleration through OpenCL
- **Parallel Processing**: Execute code on multiple compute devices
- **CFFI Bindings**: Low-level access to OpenCL API
- **Wrapper API**: Higher-level Lisp-friendly interface
- **Cross-Platform**: Works with any OpenCL-compatible device

**Best For:** GPU-accelerated computing and parallel processing applications.

**Note:** Licensed under Public Domain. Author: Gary Hollis.

**ocicl recipes:** [cl-opencl](https://github.com/ocicl/cl-opencl/blob/master/README.org)

**ocicl registry names:** `cl-opencl`

---


## cl-opencl-utils

**System Name:** `cl-opencl-utils`

**Purpose:** OpenCL utility library built on cl-opencl.

**Why Use It:**
- **OpenCL C Compiler**: Lispified OpenCL C system for writing GPU kernels in a Lisp-like syntax
- **Math Utilities**: Complex numbers, math functions, and libcerf integration for GPU computing
- **Advanced Algorithms**: Map-reduce, convolutions, integration, splines, RNG, BLAS, and Runge-Kutta solvers
- **Function Sampling**: Tools for sampling and evaluating functions on GPU devices
- **Resource Management**: Automatic cleanup utilities for OpenCL resources

**Best For:** Advanced GPU computing with high-level utilities for scientific computing and numerical analysis.

**Note:** Licensed under GPLv3. Author: Gary Hollis.

**ocicl recipes:** [cl-opencl-utils](https://github.com/ocicl/cl-opencl-utils/blob/master/README.org)

**ocicl registry names:** `cl-opencl-utils`

---


## oclcl

**System Name:** `oclcl`

**Purpose:** S-expression to OpenCL C compiler/translator library.

**Why Use It:**
- **OpenCL Integration**: Write OpenCL kernels in Lisp syntax
- **S-Expression Syntax**: Express OpenCL code as Lisp forms
- **Kernel Definition**: defkernel macro for defining GPU kernels
- **Type System**: OpenCL type support and checking
- **Pattern Matching**: Uses cl-pattern for code patterns
- **External Programs**: Run OpenCL compiler with external-program
- **CFFI**: Interface with OpenCL libraries
- **Compilation**: Compile Lisp forms to OpenCL C code

**Best For:** Writing OpenCL GPU kernels using Lisp syntax for high-performance parallel computing.

**ocicl recipes:** [oclcl](https://github.com/ocicl/oclcl/blob/master/README.org)

**ocicl registry names:** `oclcl`

---


## cl-clsparse

**System Name:** `cl-clsparse`

**Purpose:** Common Lisp bindings for clSPARSE.

**Upstream:** [Project source](https://github.com/gos-k/cl-clsparse)

**ocicl recipes:** [cl-clsparse](https://github.com/ocicl/cl-clsparse/blob/master/README.org)

---


## eazy-opencl

**System Name:** `eazy-opencl`

**Purpose:** OpenCL binding for Common Lisp.

**Upstream:** [Project source](https://github.com/guicho271828/eazy-opencl)

**ocicl recipes:** [eazy-opencl](https://github.com/ocicl/eazy-opencl/blob/master/README.org)

---


## nineveh

**System Name:** `nineveh`

**Purpose:** A library of common GPU functions.

**Upstream:** [Project source](https://github.com/cbaggers/nineveh)

**ocicl recipes:** [nineveh](https://github.com/ocicl/nineveh/blob/master/README.org)

---
