# Numeric: Special-Functions

3 libraries

---

## cephes.cl

**System Name:** `cephes`

**Purpose:** CFFI wrapper for SciPy's version of Cephes special functions.

**Why Use It:**
- **Special Functions**: Comprehensive library of mathematical special functions
- **Statistical Functions**: Distribution functions (Beta, Chi-square, F, Gamma, etc.)
- **Bessel Functions**: Complete set of Bessel functions and modified Bessel functions
- **Elliptic Integrals**: Complete and incomplete elliptic integrals
- **High Accuracy**: SciPy-enhanced version with improved accuracy
- **Double Precision**: All functions work with double-float values

**Best For:** Scientific computing, statistical analysis, mathematical modeling, numerical methods.

**Note:** Microsoft Public License. Auto-builds shared library on load. Not all functions overlap with CL numerical tower.

**ocicl recipes:** [cephes.cl](https://github.com/ocicl/cephes.cl/blob/master/README.org)

**ocicl registry names:** `cephes`

---


## special-functions

**System Name:** `special-functions`

**Purpose:** Mathematical special functions (error functions, gamma functions, factorials).

**Why Use It:**
- **Error Functions**: erf, erfc and inverses
- **Gamma Functions**: Gamma, log-gamma functions
- **Factorials**: Efficient factorial computation
- **Lanczos Approximation**: High-quality numeric approximations
- **Lisp-Stat Integration**: Part of Lisp-Stat ecosystem
- **Numerical Utilities**: Num-utils integration
- **MS-PL License**: Microsoft Public License

**Best For:** Scientific computing, statistics, or mathematical applications requiring special mathematical functions.

**ocicl recipes:** [special-functions](https://github.com/ocicl/special-functions/blob/master/README.org)

**ocicl registry names:** `special-functions`

---


## cl-cerf

**System Name:** `cl-cerf`

**Purpose:** Lisp wrapper to the libcerf library for complex error functions.

**Why Use It:**
- **libcerf Wrapper**: Front-end to libcerf for complex error functions
- **Two Layers**: `cl-cerf-cffi` is the CFFI layer and `cl-cerf` is the Lisp wrapper
- **Real or Complex**: Generic functions accept real or complex arguments, as in `erf` and `faddeeva-w`

**Best For:** Numerical code needing the complex error function family.

**Upstream:** [Project source](https://github.com/ghollisjr/cl-cerf)

**ocicl recipes:** [cl-cerf](https://github.com/ocicl/cl-cerf/blob/master/README.org)

---
