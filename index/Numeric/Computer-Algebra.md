# Numeric: Computer-Algebra

5 libraries

---

## cl-buchberger

**System Name:** `cl-buchberger`

**Purpose:** Implementation of Buchberger's algorithm for computing Gröbner bases of polynomial ideals.

**Why Use It:**
- **Polynomial Algebra**: Compute Gröbner bases over rational polynomial rings
- **System Solver**: Solve systems of polynomial equations via basis computation
- **Multiple Orderings**: Support for lex, grlex, and grevlex monomial orderings
- **Full Arithmetic**: Ring operations (RING+, RING-, RING*, RING/) including multivariate polynomial division
- **Flexible Rings**: Define custom polynomial rings with arbitrary variable sets
- **S-Expression Syntax**: Intuitive polynomial definition using Lisp syntax

**Best For:** Computer algebra systems, automated theorem proving, solving polynomial systems, graph coloring problems, algebraic geometry applications, and symbolic mathematics.

**Note:** Mailing list at sr.ht/~jmbr/cl-buchberger-devel. Uses patches via git-send-email workflow. Default ring is ℚ[X,Y,Z]. Functions groebner, reduced-groebner, and basis available for computations.

**ocicl recipes:** [cl-buchberger](https://github.com/ocicl/cl-buchberger/blob/master/README.org)

**ocicl registry names:** `cl-buchberger`

---


## horner

**System Name:** `horner`

**Purpose:** Macro for efficient polynomial evaluation using Horner's rule with compile-time optimization.

**Why Use It:**
- **Optimal Evaluation**: Horner's rule minimizes multiplications for polynomial computation
- **Compile-Time Inlining**: Constants are inlined for zero memory access overhead
- **Preconditioning**: For polynomials degree 4+, precalculates intermediate values for fewer operations than Horner's rule
- **Complex Support**: Goertzel's rule for complex variables
- **Special Functions**: Foundation for implementing error functions, approximations, and other special functions
- **Type Inference**: Works with compiler type inference for optimized machine code

**Best For:** Numerical computing, special function implementations, polynomial approximations, scientific computing.

**Note:** Inspired by Julia's @evalpoly. MIT license.

**ocicl recipes:** [horner](https://github.com/ocicl/horner/blob/master/README.org)

**ocicl registry names:** `horner`

---


## kenzo

**System Name:** `kenzo`

**Purpose:** Symbolic software for effective homology computation in algebraic topology.

**Why Use It:**
- **Algebraic Topology**: Compute homology groups and algebraic topology structures
- **Symbolic Computation**: Exact symbolic calculations, not numeric approximations
- **Research Tool**: Used by students and researchers in topology
- **Multiple Implementations**: Works with CCL, ECL, SBCL, and other Lisp compilers
- **Regression Tests**: FiveAM-based test suite
- **Jupyter Integration**: Examples runnable from cl-jupyter

**Best For:** Algebraic topology research, homology computation, mathematical software, topology students.

**Note:** GPLv3 license. Comprehensive documentation via Kenzo Handbook.

**ocicl recipes:** [kenzo](https://github.com/ocicl/kenzo/blob/master/README.org)

**ocicl registry names:** `kenzo`

---


## mini-cas

**System Name:** `mini-cas`

**Purpose:** A MINImal Computer Algebra System.

**Why Use It:**
- **Symbolic Math**: Symbolic mathematics and algebra
- **Derivatives**: Symbolic differentiation
- **Simplification**: Expression simplification
- **Substitution**: Variable substitution in expressions
- **Arrays**: Array/matrix support
- **Lightweight**: Minimal CAS implementation
- **Educational**: Learn CAS implementation

**Best For:** Symbolic mathematics, educational purposes, prototyping mathematical software, or lightweight computer algebra needs.

**ocicl recipes:** [mini-cas](https://github.com/ocicl/mini-cas/blob/master/README.org)

**ocicl registry names:** `mini-cas`

---


## symath

**System Name:** `symath`

**Purpose:** A simple symbolic math package for Common Lisp.

**Why Use It:**
- **Symbolic Simplification**: `simplify` takes an algebraic expression and returns a simplified version
- **Arrays As Vectors**: 1D arrays are treated as vectors and square 2D arrays as matrices
- **Large Expressions**: Author uses it on expressions with thousands of terms in CFD code generation

**Best For:** Simplifying algebraic expressions symbolically in Lisp.

**Note:** The README warns it is in beta and results should be tested for validity.

**Upstream:** [Project source](https://github.com/hemml/symath)

**ocicl recipes:** [symath](https://github.com/ocicl/symath/blob/master/README.org)

**ocicl registry names:** `symath`

---
