# Numeric: Optimization

8 libraries

---

## cl-grnm

**System Name:** `cl-grnm`

**Purpose:** Grid-Restrained Nelder-Mead and traditional Nelder-Mead optimization algorithms.

**Why Use It:**
- **Provably Convergent**: Reliable GRNM variant
- **No Derivatives**: Direct search method, no gradient needed
- **Two Algorithms**: Both traditional and grid-restrained variants
- **Customizable**: Configurable convergence tests

**Best For:** Function optimization, numerical optimization, derivative-free methods.

**Note:** MIT license. Originally by Mario S. Mommer, maintained by Rigetti Computing.

**ocicl recipes:** [cl-grnm](https://github.com/ocicl/cl-grnm/blob/master/README.org)

**ocicl registry names:** `cl-grnm`

---


## cl-optim

**System Name:** `cl-optim`

**Purpose:** Collection of algorithms for minimizing real functions of one or many arguments.

**Why Use It:**
- **Multiple Methods**: Various optimization algorithms
- **Single/Multi Variable**: Optimize functions of one or many arguments
- **Real-Valued**: Work with real-valued functions
- **Documented**: Comprehensive online documentation
- **Pure Lisp**: No external dependencies

**Best For:** Numerical optimization, function minimization, scientific computing.

**Note:** Standard license. See online documentation for algorithm details.

**ocicl recipes:** [cl-optim](https://github.com/ocicl/cl-optim/blob/master/README.org)

**ocicl registry names:** `cl-optim`

---


## linear-programming

**System Name:** `linear-programming`

**Purpose:** Library for solving linear programming problems.

**Why Use It:**
- **LP Solver**: Solve linear programming optimization problems
- **Mathematical Optimization**: Find optimal solutions to constrained problems
- **Clean API**: Simple interface for defining and solving LP problems
- **Well-Documented**: Comprehensive documentation and examples

**Best For:** Optimization problems, resource allocation, operations research, mathematical modeling.

**Note:** MIT license.

**ocicl recipes:** [linear-programming](https://github.com/ocicl/linear-programming/blob/master/README.org)

**ocicl registry names:** `linear-programming`

---


## Open-VRP

**System Name:** `open-vrp`

**Purpose:** Vehicle Routing Problem solver.

**Why Use It:**
- **VRP Algorithms**: Multiple algorithms for routing optimization
- **Greedy Heuristics**: Nearest neighbor and best insertion methods
- **Tabu Search**: Advanced metaheuristic for solution improvement
- **Visualization**: Generate route visualizations using Vecto
- **Testing Suite**: Comprehensive test cases included

**Best For:** Logistics optimization, delivery routing, and operations research.

**Note:** Licensed under LLGPL. Author: Marc Kuo.

**ocicl recipes:** [Open-VRP](https://github.com/ocicl/Open-VRP/blob/master/README.org)

**Additional ASDF systems:** `open-vrp-lib`

**ocicl registry names:** `open-vrp`, `open-vrp-lib`

---


## anatevka

**System Name:** `anatevka`

**Purpose:** A distributed blossom algorithm for computing minimum-weight perfect matchings on graphs.

**Why Use It:**
- **Distributed Matching**: Implements a distributed variant of Edmonds's blossom algorithm for minimum-weight perfect matchings
- **Simulation**: Built on `aether`, so you can simulate the solver on large networks and infer performance
- **Extensible**: Written so application-specific behaviors can go in derived packages
- **Error Correction Origin**: Motivated by Fowler's program for quantum error correction using a distributed matching solver

**Best For:** Researchers simulating distributed minimum-weight perfect matching, for example for quantum error correction.

**Upstream:** [Project source](https://github.com/dtqec/anatevka)

**ocicl recipes:** [anatevka](https://github.com/ocicl/anatevka/blob/master/README.org)

---


## linear-programming-glpk

**System Name:** `linear-programming-glpk`

**Purpose:** GLPK backend for the linear-programming library.

**Why Use It:**
- **GLPK Backend**: A solver backend for the linear-programming library using GLPK
- **Simple Activation**: Set `linear-programming:*solver*` to `glpk:glpk-solver` before `solve-problem`

**Best For:** Solving linear-programming problems with GLPK through the linear-programming library.

**Note:** Requires a GLPK shared library findable by CFFI.

**Upstream:** [Project source](https://github.com/neil-lindquist/linear-programming-glpk)

**ocicl recipes:** [linear-programming-glpk](https://github.com/ocicl/linear-programming-glpk/blob/master/README.org)

---


## linear-programming-scip

**System Name:** `linear-programming-scip`

**Purpose:** Implements a SCIP backend for linear-programming.

**Why Use It:**
- **SCIP Backend**: A solver backend for the linear-programming library using the SCIP solver
- **Solver Options**: `scip-solver` supports a number of SCIP options, such as `:time-limit`
- **Simple Activation**: Set `linear-programming:*solver*` to `linear-programming-scip:scip-solver`

**Best For:** Solving linear-programming problems with SCIP through the linear-programming library.

**Note:** Requires a SCIP shared library.

**Upstream:** [Project source](https://github.com/kchanqvq/linear-programming-scip)

**ocicl recipes:** [linear-programming-scip](https://github.com/ocicl/linear-programming-scip/blob/main/README.org)

**ocicl registry names:** `linear-programming-scip`

---


## nlopt

**System Name:** `nlopt`

**Purpose:** Common Lisp interface to Non-linear Optimization Library (NLOpt).

**Why Use It:**
- **NLopt Bindings**: Common Lisp interface to NLopt, a library for nonlinear optimization with many algorithms
- **Simple Macro**: The `nloptimize` macro states `:minimize` and `:satisfy` constraints directly
- **C-Style API**: Also offers functions equivalent to the NLopt C library, such as `create`, `set-lower-bounds` and `optimize-nlp`
- **Constraints And Bounds**: Supports objectives, inequality constraints, bounds and stopping criteria like `xtol-rel`

**Best For:** Best for Lisp users solving nonlinear optimization problems with NLopt's algorithms.

**Upstream:** [Project source](https://github.com/bpanthi977/nlopt)

**ocicl recipes:** [nlopt](https://github.com/ocicl/nlopt/blob/master/README.org)

---
