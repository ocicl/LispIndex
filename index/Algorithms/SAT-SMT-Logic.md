# Algorithms: SAT-SMT-Logic

7 libraries

---

## cl-logic

**System Name:** `cl-logic`

**Purpose:** Boolean algebra package for Common Lisp.

**Why Use It:**
- **Boolean Algebra**: Comprehensive boolean algebra operations
- **Quine-McCluskey**: Includes Quine-McCluskey method for boolean minimization
- **Boolean Simplification**: Automatic simplification of boolean expressions
- **Dual Forms**: Generate dual forms of boolean expressions
- **Infix Notation**: Support for infix boolean expressions
- **Random Generation**: Generate random boolean expressions for testing

**Best For:** Logic design, circuit optimization, boolean expression manipulation, computer science education.

**Note:** Licensed under GNU GPLv3.

**ocicl recipes:** [cl-logic](https://github.com/ocicl/cl-logic/blob/master/README.org)

**ocicl registry names:** `cl-logic`

---


## cl-maxsat

**System Name:** `cl-maxsat`

**Purpose:** Common interface to MAX-SAT solvers from Common Lisp.

**Why Use It:**
- **MAX-SAT Solving**: Extends CL-SAT with weighted clause optimization
- **Competition Winners**: Access to MaxSAT competition solver implementations
- **Soft Clauses**: Support for weighted soft clauses
- **Auto-Download**: Automatically downloads and builds solvers
- **Multiple Solvers**: LMHS, MaxHS, Open-WBO, maxino, QMaxSAT, and more
- **CPLEX Integration**: Some solvers support IBM CPLEX for enhanced performance

**Best For:** Optimization problems, constraint satisfaction, weighted boolean satisfiability.

**Note:** Licensed under LGPL. Some solvers require IBM CPLEX.

**ocicl recipes:** [cl-maxsat](https://github.com/ocicl/cl-maxsat/blob/master/README.org)

**ocicl registry names:** `cl-maxsat`

---


## cl-sat.minisat

**System Name:** `cl-sat.minisat`

**Purpose:** Common Lisp API to the MiniSat SAT solver.

**Why Use It:**
- **SAT Solving**: Fast Boolean satisfiability problem solving
- **MiniSat Integration**: Native bindings to the popular MiniSat solver
- **Automated Building**: Automatically compiles MiniSat with make and g++
- **CL-SAT Compatibility**: Part of the cl-sat ecosystem for constraint solving

**Best For:** Boolean satisfiability problems, constraint solving, logic verification.

**Note:** LLGPL License. Requires make and g++ for building MiniSat.

**ocicl recipes:** [cl-sat.minisat](https://github.com/ocicl/cl-sat.minisat/blob/master/README.org)

**ocicl registry names:** `cl-sat.minisat`

---


## cl-smt-lib

**System Name:** `cl-smt-lib`

**Purpose:** Common Lisp integration with SMT-LIB solvers.

**Why Use It:**
- **SMT Solver Integration**: Interface to Z3, CVC4, and other SMT solvers
- **Case-Sensitive Reader**: #! reader macro for SMT-LIB forms
- **Process Management**: Launch and communicate with solver processes
- **Lisp Integration**: Read and write SMT-LIB directly from Lisp
- **Debugging Support**: Copy solver I/O to streams for debugging
- **Multiple Solvers**: Works with any SMT-LIB 2.0 compliant solver

**Best For:** Formal verification, theorem proving, constraint solving, program analysis.

**Note:** BSD License. Sponsored by AFRL and DARPA.

**ocicl recipes:** [cl-smt-lib](https://github.com/ocicl/cl-smt-lib/blob/master/README.org)

**ocicl registry names:** `cl-smt-lib`

---


## cl-sat

**System Name:** `cl-sat`

**Purpose:** Common Lisp API to Boolean SAT solvers with S-exp to CNF translation.

**Why Use It:**
- **SAT Solver Interface**: Unified API for multiple solvers
- **Arbitrary Formulas**: Accepts any logical formula, not just CNF
- **Tseytin Transformation**: Automatic CNF conversion
- **Competition Solvers**: Access to SAT Competition 2016-2018 solvers
- **Rich Operators**: IMPLY, IFF, and more beyond basic logic

**Best For:** Constraint solving, formal verification, logic problems, planning.

**Note:** Requires separate solver implementations like cl-sat.minisat or cl-sat.glucose.

**ocicl recipes:** [cl-sat](https://github.com/ocicl/cl-sat/blob/master/README.org)

**ocicl registry names:** `cl-sat`

---


## cl-sat.glucose

**System Name:** `cl-sat.glucose`

**Purpose:** CL-SAT instance using Glucose state-of-the-art SAT solver.

**Why Use It:**
- **Top Performance**: 2nd place in 2014 competition
- **State-of-the-art**: One of the best SAT solvers available
- **CL-SAT Integration**: Works with cl-sat API
- **Automatic Build**: Downloads and builds Glucose binary

**Best For:** Difficult SAT problems, formal verification, constraint solving, optimization.

**Note:** Requires cURL and Make for download and build. See cl-sat for API details.

**ocicl recipes:** [cl-sat.glucose](https://github.com/ocicl/cl-sat.glucose/blob/master/README.org)

**ocicl registry names:** `cl-sat.glucose`

---


## cl-z3

**System Name:** `cl-z3`

**Purpose:** Common Lisp bindings for the Z3 SMT solver's C API.

**Why Use It:**
- **Z3 Interface**: Lets Common Lisp code use the Z3 SMT solver from inside the Lisp image
- **Rich Constraints**: Z3 can solve constraints over numbers, strings, bitvectors, uninterpreted functions and more
- **Optimization**: Supports optimization problems as well as satisfiability

**Best For:** Lisp programs that need to pose constraint or optimization problems to the Z3 SMT solver.

**Note:** Requires Z3 4.8.15 or newer installed on the system, plus a C compiler.

**Upstream:** [Project source](https://github.com/mister-walter/cl-z3)

**ocicl recipes:** [cl-z3](https://github.com/ocicl/cl-z3/blob/master/README.org)

---
