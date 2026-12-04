# Algorithms: Constraint-Solving

3 libraries

---

## amb

**System Name:** `amb`

**Purpose:** John McCarthy's ambiguous operator for nondeterministic programming.

**Why Use It:**
- **Automatic Search**: Automatically search for variable values satisfying constraints
- **Backtracking**: Built-in backtracking when constraints aren't met
- **Constraint Programming**: Declarative constraint satisfaction
- **SICP Examples**: Implements examples from Structure and Interpretation of Computer Programs
- **Ambiguous Variables**: Define variables that can take multiple values and automatically find valid combinations

**Best For:** Constraint satisfaction problems, puzzles, and nondeterministic algorithms.

**ocicl recipes:** [amb](https://github.com/ocicl/amb/blob/master/README.org)

**ocicl registry names:** `amb`

---


## classowary

**System Name:** `classowary`

**Purpose:** Implementation of the Cassowary linear constraint solver toolkit.

**Why Use It:**
- **Constraint Solving**: Solve systems of linear equality and inequality constraints
- **UI Layouts**: Commonly used for responsive UI layout engines
- **Incremental Updates**: Efficiently update constraints without full re-solve
- **Symbolic Variables**: Work with named variables in constraint expressions
- **MOP Integration**: Uses CLOS and MOP for extensibility

**Best For:** GUI layout systems, responsive design, constraint-based graphics, and applications needing linear constraint solving.

**Note:** zlib license. Repository migrated to Codeberg. Depends on documentation-utils. Based on Greg Badros's Cassowary constraint solver.

**ocicl recipes:** [classowary](https://github.com/ocicl/classowary/blob/master/README.org)

**ocicl registry names:** `classowary`

---


## rs-dlx

**System Name:** `rs-dlx`

**Purpose:** A Common Lisp implementation of Knuth's Algorithm X using the dancing links technique.

**Why Use It:**
- **Algorithm X**: Implements Knuth's Algorithm X using the dancing links technique
- **Incidence Matrices**: Define the problem with `matrix-from-array` and name columns
- **Solving**: `solve` finds solutions as lists of row indices

**Best For:** Exact cover problems such as those from Knuth's Dancing Links paper.

**Upstream:** [Project source](https://github.com/ralph-schleicher/rs-dlx)

**ocicl recipes:** [rs-dlx](https://github.com/ocicl/rs-dlx/blob/master/README.org)

**ocicl registry names:** `rs-dlx`

---
