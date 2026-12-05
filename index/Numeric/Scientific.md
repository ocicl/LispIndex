# Numeric: Scientific

7 libraries

---

## antik

**System Name:** `antik`

**Purpose:** Scientific and engineering computation library.

**Why Use It:**
- **Physical Units**: Automatic unit tracking and conversion
- **Scientific Computing**: Functions for scientific and engineering calculations
- **Grid Integration**: Works with multi-dimensional grid data
- **Mathematical Functions**: Extended mathematical function library

**Best For:** Scientific computing applications requiring unit awareness and engineering calculations.

**ocicl recipes:** [antik](https://github.com/ocicl/antik/blob/master/README.org)

**Additional ASDF systems:** `antik-base`, `foreign-array`, `physical-dimension`, `science-data`

**ocicl registry names:** `antik`, `antik-base`, `foreign-array`, `physical-dimension`, `science-data`

---


## femlisp

**System Name:** `femlisp`

**Purpose:** Finite Element Method solver for partial differential equations.

**Why Use It:**
- **FEM Solver**: Complete finite element method implementation
- **PDE Solutions**: Solve partial differential equations
- **Academic Quality**: From FAU Erlangen-Nuernberg
- **Comprehensive**: Full FEM framework
- **Scientific Computing**: Professional scientific application

**Best For:** Scientific computing, engineering simulations, PDE solving.

**Note:** Full-featured finite element analysis system in Common Lisp.

**ocicl recipes:** [femlisp](https://github.com/ocicl/femlisp/blob/master/README.org)

**ocicl registry names:** `femlisp`

---


## cl-opsresearch

**System Name:** `cl-opsresearch`

**Purpose:** Distributed processing with native machine learning and analytics packages.

**Why Use It:**
- **FANN Integration**: Fast Artificial Neural Networking
- **GLPK Support**: GNU Linear Programming Kit
- **GSL Bindings**: GNU Scientific Library access
- **Distributed Processing**: Built for distributed computation
- **Multiple Implementations**: Tested on SBCL and ABCL

**Best For:** Operations research, linear programming, neural networks, scientific computing.

**Note:** Standard license. Requires native libraries (FANN, GLPK, GSL).

**ocicl recipes:** [cl-opsresearch](https://github.com/ocicl/cl-opsresearch/blob/master/README.org)

**ocicl registry names:** `cl-opsresearch`

---


## codata-recommended-values

**System Name:** `codata-recommended-values`

**Purpose:** CODATA recommended physical constants with uncertainties.

**Why Use It:**
- **Authoritative Values**: Official NIST/CODATA physical constants
- **Multiple Years**: Packages for 2010, 2014, 2018, 2022 values
- **Uncertainty Data**: Returns value, standard uncertainty, relative uncertainty
- **Long-Float Precision**: Uses long-float for maximum accuracy
- **Symbol Macros**: Easy integration as constant values

**Best For:** Scientific computing, physics simulations, unit conversions, educational software.

**Note:** All constants defined as both constant and function. Latest values in main package, historical in year-specific packages.

**ocicl recipes:** [codata-recommended-values](https://github.com/ocicl/codata-recommended-values/blob/master/README.org)

**ocicl registry names:** `codata-recommended-values`

---


## gsll

**System Name:** `gsll`

**Purpose:** GNU Scientific Library for Lisp - comprehensive CFFI bindings to GSL for numerical computing.

**Why Use It:**
- **Comprehensive Math Library**: Linear algebra (BLAS, LU, QR, SVD, Cholesky), special functions (Bessel, Gamma, elliptic), calculus (integration, differentiation, ODEs)
- **Random Number Generation**: 30+ probability distributions (Gaussian, Poisson, binomial, etc.) with multiple RNG algorithms
- **Statistical Functions**: Mean, variance, correlation, covariance, median, percentiles, autocorrelation
- **FFT and Signal Processing**: Fast Fourier transforms, wavelet transforms, discrete transforms
- **Optimization and Fitting**: Root finding, minimization, linear/nonlinear least squares, simulated annealing
- **Physical Constants**: Built-in MKSA, CGSM, and numerical constants
- **Matrix/Vector Types**: Foreign arrays with automatic memory management

**Best For:** Scientific computing, numerical analysis, statistics, signal processing, physics simulations.

**Note:** Requires GSL C library installed. GPLv3 license.

**ocicl recipes:** [gsll](https://github.com/ocicl/gsll/blob/master/README.org)

**ocicl registry names:** `gsll`

---


## qvm

**System Names:** `qvm-app-ng-tests`, `qvm-app-ng`, `qvm-app-tests`, `qvm-app`, `qvm-benchmarks`, `qvm-examples`, `qvm-tests`, `qvm`

**Purpose:** The high-performance and featureful Quil simulator.

**Why Use It:**
- **Quil Simulator**: Flexible simulator for Quil, implementing the Quantum Abstract Machine
- **Hardware Modelling**: Models characteristics of a true quantum computer without needing access to one
- **Library And App**: `qvm` is the library; `qvm-app` provides the binary and server interface
- **Runs Compiled Programs**: Evaluates Quil programs parsed and compiled by quilc

**Best For:** Simulating Quil quantum programs classically.

**Upstream:** [Project source](https://github.com/quil-lang/qvm)

**ocicl recipes:** [qvm](https://github.com/ocicl/qvm/blob/master/README.org)

---


## unit-formula

**System Name:** `unit-formulas`

**Purpose:** Common Lisp library for unit conversions and unit verified formulas.

**Why Use It:**
- **Unit Conversion**: Converts between units described as s-expressions
- **Consistency Checking**: Formulas get automated unit consistency checking
- **Unit Data**: Ships many predefined units in `unit-data.lisp`
- **Composable Units**: Units can be built with `*`, `/`, `expt`, `sqrt` and `formula`

**Best For:** Best for calculations where unit consistency and conversion should be checked automatically.

**Note:** The author says it is not yet well tested, and it is GPLv2.

**Upstream:** [Project source](https://github.com/Ramarren/unit-formula)

**ocicl recipes:** [unit-formula](https://github.com/ocicl/unit-formula/blob/master/README.org)

**ocicl registry names:** `unit-formulas`

---
