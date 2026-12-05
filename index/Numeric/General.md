# Numeric: General

14 libraries

---

## cl-forward-diff

**System Name:** `cl-forward-diff`

**Purpose:** Automatic differentiation system using forward mode.

**Why Use It:**
- **Auto Differentiation**: Compute derivatives automatically
- **Forward Mode**: Efficient for functions with few inputs
- **Compiler Integration**: Uses SBCL compiler optimizations when available

**Best For:** Numerical optimization, machine learning gradients, scientific computing.

**Note:** 2-clause BSD by Vasily Postnicov.

**ocicl recipes:** [cl-forward-diff](https://github.com/ocicl/cl-forward-diff/blob/master/README.org)

**ocicl registry names:** `cl-forward-diff`

---


## cl-iterative

**System Name:** `cl-iterative`

**Purpose:** Framework for iterative algorithms with refined control over iteration process.

**Why Use It:**
- **Control Structures**: Manage convergence, limits, logging, value bounds
- **Functional Approach**: Solve x=f(x) iterative equations
- **Extensible Controls**: Add custom iteration controls
- **Progress Tracking**: Log and monitor computation progress

**Best For:** Numerical algorithms, optimization, iterative solvers, convergence testing.

**Note:** LGPL licensed. Tested on SBCL and ECL.

**ocicl recipes:** [cl-iterative](https://github.com/ocicl/cl-iterative/blob/master/README.org)

**ocicl registry names:** `cl-iterative`

---


## math

**System Name:** `math`

**Purpose:** Comprehensive math library with linear algebra, statistics, and interpolation.

**Why Use It:**
- **Linear Algebra**: Matrix operations and solvers
- **Statistics**: Statistical functions and analysis
- **Interpolation**: Linear and bilinear interpolation
- **Polynomial Approximation**: Fitting and approximation

**Best For:** Scientific computing, numerical analysis, mathematical operations.

**Note:** GPL-3.0 license.

**ocicl recipes:** [math](https://github.com/ocicl/math/blob/master/README.org)

**ocicl registry names:** `math`

---


## L-MATH

**System Name:** `l-math`

**Purpose:** Simple math library focused on linear algebra.

**Why Use It:**
- **Vector Operations**: Comprehensive vector mathematics
- **Matrix Operations**: Matrix creation, multiplication, and transformations
- **3D Transformations**: Rotation, scaling, and translation matrices
- **Interpolation**: Linear and spline interpolation support
- **Random Utilities**: Random vector and matrix generation

**Best For:** 3D graphics, game development, and linear algebra computations.

**Note:** Licensed under GPLv3 with Classpath Exception. Author: Rudolph Neeser.

**ocicl recipes:** [L-MATH](https://github.com/ocicl/L-MATH/blob/master/README.org)

**ocicl registry names:** `l-math`

---


## mathkit

**System Name:** `mathkit`

**Purpose:** Various utilities for math.

**Why Use It:**
- **Math Utilities**: Collection of mathematical utilities
- **Quaternions**: Quaternion operations
- **Vectors**: Vector mathematics
- **SB-CGA**: Builds on SB-CGA for graphics math
- **3D Math**: 3D mathematics support
- **Alexandria**: Built on Alexandria

**Best For:** 3D graphics, game development, physics simulations, or any project requiring vector and quaternion mathematics.

**ocicl recipes:** [mathkit](https://github.com/ocicl/mathkit/blob/master/README.org)

**ocicl registry names:** `mathkit`

---


## numerical-utilities

**System Name:** `num-utils`

**Purpose:** Numerical utilities for Common Lisp including matrix operations, polynomial functions, and numerical methods.

**Why Use It:**
- **Matrix Operations**: Comprehensive matrix manipulation and arithmetic
- **Polynomial Functions**: Polynomial evaluation and manipulation
- **Numerical Methods**: Quadrature, root finding, Chebyshev polynomials
- **Extended Real Numbers**: Extended real number arithmetic
- **Interval Arithmetic**: Interval mathematics support
- **Array Operations**: Uses array-operations for efficient array handling
- **Test Utilities**: Built-in utilities for numerical testing
- **Log-Exp Functions**: Special logarithmic and exponential functions

**Best For:** Scientific computing, numerical analysis, matrix mathematics, and polynomial calculations in Common Lisp.

**ocicl recipes:** [numerical-utilities](https://github.com/ocicl/numerical-utilities/blob/master/README.org)

---


## numericals

**System Name:** `numericals`

**Purpose:** High performance numerical computing library for Common Lisp with focus on basic math operations.

**Why Use It:**
- **High Performance**: Optimized for speed with SIMD support considerations
- **Basic Math**: Comprehensive elementwise array operations
- **Transcendental Functions**: Sin, cos, exp, log, etc. for arrays
- **Linear Algebra**: Matrix operations via ceigen-lite and bmas
- **Statistics**: Mean, variance, standard deviation functions
- **Random Numbers**: Random number generation with Gaussian, beta, chi-square
- **Broadcasting**: NumPy-style array broadcasting
- **Parallel**: Uses lparallel for parallel computations

**Best For:** High-performance numerical computing tasks requiring fast array operations, linear algebra, and statistical computations.

**ocicl recipes:** [numericals](https://github.com/ocicl/numericals/blob/master/README.org)

**Additional ASDF systems:** `dense-numericals`

**ocicl registry names:** `dense-numericals`, `numericals`

---


## oct

**System Name:** `oct`

**Purpose:** Portable implementation of quad-double arithmetic.

**Why Use It:**
- **Quad-Double Precision**: Extended precision arithmetic (4x double)
- **High Accuracy**: Approximately 212 bits of precision
- **Mathematical Functions**: Elliptic integrals, theta functions, gamma, Bessel
- **Complex Numbers**: Quad-double complex arithmetic
- **Format Control**: Custom formatting for quad-double numbers
- **Reader Syntax**: Named-readtables support for literals
- **Special Functions**: Comprehensive mathematical function library
- **Testing**: Includes comprehensive test suite

**Best For:** Scientific computing requiring precision beyond standard double-float arithmetic.

**ocicl recipes:** [oct](https://github.com/ocicl/oct/blob/master/README.org)

**Additional ASDF systems:** `octi`

**ocicl registry names:** `oct`, `octi`

---


## bodge-math

**System Name:** `bodge-math`

**Purpose:** Core math utilities of `bodge` library collection.

**Upstream:** [Project source](https://github.com/borodust/bodge-math)

**ocicl recipes:** [bodge-math](https://github.com/ocicl/bodge-math/blob/master/README.org)

---


## cl-generic-arithmetic

**System Name:** `cl-generic-arithmetic`

**Purpose:** Generic arithmetic operators for Common Lisp.

**Why Use It:**
- **CLOS-ified Operators**: Arithmetic and numeric functions such as `+`, `max`, `cos` and `sqrt` become generic functions
- **Alternative Packages**: Provided as packages like `CL/GA` and `CL/GA-USER` that replace the standard ones
- **Custom Types**: Define methods like `binary-+` to make `+` work on strings or other types
- **Extensible Functions**: Methods on `abs` and similar functions can be defined for your own types

**Best For:** Code that wants to overload standard arithmetic operators for user-defined types.

**Note:** Operators with `&rest` arguments need nullary, unary and binary methods defined; depends on CONDUIT-PACKAGES.

**Upstream:** [Project source](https://github.com/stylewarning/cl-generic-arithmetic)

**ocicl recipes:** [cl-generic-arithmetic](https://github.com/ocicl/cl-generic-arithmetic/blob/master/README.org)

---


## generic-arithmetic

**System Name:** `generic-arithmetic`

**Purpose:** Generic arithmetic operations for Common Lisp.

**Why Use It:**
- **Generic Numerics**: Re-implements the standard numeric functions as CLOS generic functions
- **Custom Number Types**: Lets you add types such as quaternions, dual numbers or intervals and use ordinary operators
- **Shadowed Names**: Shadows the standard `cl` names so existing arithmetic syntax stays natural

**Best For:** Defining new number-like types that work with `+`, `-`, `*` and `/`.

**Note:** Not yet in Quicklisp.

**Upstream:** [Project source](https://github.com/jrm-code-project/generic-arithmetic)

**ocicl recipes:** [generic-arithmetic](https://github.com/ocicl/generic-arithmetic/blob/master/README.org)

---


## num-utils

**System Name:** `num-utils`

**Purpose:** Numerical utilities for array operations, statistics, and other Lisp-Stat calculations.

**Why Use It:**
- **Float Comparison**: Includes `num=`, a comparison operator for floats
- **Arithmetic Helpers**: Simple arithmetic functions like `sum` and `l2norm`, plus element-wise operations for arrays and vectors
- **Numerical Methods**: Provides intervals, Chebyshev polynomials, quadratures and univariate root finding
- **Statistics And Matrices**: Includes sample statistics and special matrices with shorthand input

**Best For:** Best for statistical computing and numerical code that needs small numerical building blocks in one system.

**Upstream:** [Project source](https://github.com/Lisp-Stat/numerical-utilities)

**ocicl registry names:** [`num-utils`](https://github.com/orgs/ocicl/packages/container/package/num-utils)

---


## physical-quantities

**System Name:** `physical-quantities`

**Purpose:** A common lisp library that provides a numeric type with optional unit and/or uncertainty for computations with automatic error propagation.

**Why Use It:**
- **Values With Units**: Handles quantities made of a value, an uncertainty and a unit, with any `real` subtype as value
- **Error Propagation**: Error propagation and unit checking are performed for all defined operations
- **Custom Units**: User-defined units with abbreviations and prefixes are supported, and `define-si-units` provides SI units
- **Read Macro**: `#q(1.00 +/- 0.01 kg)` creates quantities, with conversion such as `#q(e -> PJ)`

**Best For:** Best for scientific calculations that need unit checking and uncertainty propagation.

**Upstream:** [Project source](https://github.com/mrossini-ethz/physical-quantities)

**ocicl recipes:** [physical-quantities](https://github.com/ocicl/physical-quantities/blob/master/README.org)

**ocicl registry names:** `physical-quantities`

---


## ratmath

**System Name:** `ratmath`

**Purpose:** Utilities for Rational Numbers in Common Lisp (rational approximations and interval arithmetic) Available in quicklisp (ql:quickload :ratmath).

**Why Use It:**
- **Rational Approximation**: `rat` finds the closest rational given a maximum numerator or denominator, extending `rationalize`
- **Interval Bounds**: `infsup` finds the smallest bounded rational interval for a number
- **Interval Arithmetic**: `with-interval-math` carries out further arithmetic on intervals instead of exact values

**Best For:** Working with rational numbers, approximations and interval arithmetic.

**Upstream:** [Project source](https://github.com/jesseoff/ratmath)

**ocicl recipes:** [ratmath](https://github.com/ocicl/ratmath/blob/master/README.org)

**ocicl registry names:** `ratmath`

---
