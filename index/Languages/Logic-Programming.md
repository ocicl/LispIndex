# Languages: Logic-Programming

6 libraries

---

## cl-kanren

**System Name:** `cl-kanren`

**Purpose:** Implementation of miniKanren logic programming embedded in Common Lisp.

**Why Use It:**
- **Logic Programming**: Embed logic programming in Common Lisp applications
- **miniKanren**: Based on microKanren and miniKanren
- **Relational Queries**: Define relations and run logic queries
- **Educational**: Learn logic programming concepts

**Best For:** Constraint solving, relational programming, symbolic reasoning.

**Note:** Implementation of the miniKanren language from "The Reasoned Schemer".

**ocicl recipes:** [cl-kanren](https://github.com/ocicl/cl-kanren/blob/master/README.org)

**ocicl registry names:** `cl-kanren`

---


## cl-kanren-trs

**System Name:** `kanren-trs`

**Purpose:** Original cl-kanren-trs implementation of miniKanren.

**Why Use It:**
- **Classic Implementation**: Original Common Lisp miniKanren port
- **Logic Programming**: Relational and logic programming capabilities
- **Alternative**: Different from the newer cl-kanren package
- **conde Support**: Uses conde instead of condi

**Best For:** Logic programming, constraint satisfaction, relational queries.

**Note:** BSD licensed. Earlier miniKanren implementation for Common Lisp.

**ocicl recipes:** [cl-kanren-trs](https://github.com/ocicl/cl-kanren-trs/blob/master/README.org)

**ocicl registry names:** `kanren-trs`

---


## ag-prolog

**System Names:** `ag-prolog`, `ag-prolog/syntax`

**Purpose:** A Prolog compiler for Common Lisp, with Lisp and Prolog syntax.

**Why Use It:**
- **Compiled Predicates**: Compiles each predicate to a Lisp function, in the style of Norvig's PAIP
- **Two Syntaxes**: Programs can be written as Lisp data or in conventional Prolog syntax sharing the same databases
- **Built-ins**: Over 180 built-in and library predicates, plus DCGs, exceptions and user-defined operators
- **Bounded Queries**: Queries can be limited by step count, result count or a cancellation callback
- **Top Level**: Interactive top level available through the `ag-prolog/syntax` system

**Best For:** Lisp programs with search, parsing or matching problems that are easier to state as rules.

**Note:** Developed and tested on SBCL; the Prolog reader depends on iparse.

**Upstream:** [Project source](https://github.com/atgreen/ag-prolog)

**ocicl recipes:** [ag-prolog](https://github.com/ocicl/ag-prolog/blob/main/README.org)

**ocicl registry names:** `ag-prolog`, `ag-prolog/syntax`

---


## paiprolog

**System Name:** `paiprolog`

**Purpose:** Forked Christophe Rhodes's PAIProlog that an update of Peter Norvig's "Prolog in Common Lisp".

**Upstream:** [Project source](https://github.com/quek/paiprolog)

**ocicl recipes:** [paiprolog](https://github.com/ocicl/paiprolog/blob/master/README.org)

**ocicl registry names:** `paiprolog`

---


## screamer

**System Name:** `screamer`

**Purpose:** Screamer is an extension of Common Lisp that adds support for nondeterministic programming.

**Why Use It:**
- **Nondeterministic Programming**: Choose values and backtrack automatically
- **Constraint Programming**: Solve constraint satisfaction problems
- **Search and Backtracking**: Built-in search with automatic backtracking
- **Logic Variables**: Unification and logic programming features
- **Integration**: Seamlessly integrates with Common Lisp
- **Powerful Abstractions**: Express search problems declaratively

**Best For:** Constraint satisfaction, combinatorial search, puzzle solving, AI applications requiring backtracking search.

**Note:** Classic Common Lisp nondeterministic programming extension, useful for problems with multiple possible solutions.

**ocicl recipes:** [screamer](https://github.com/ocicl/screamer/blob/master/README.org)

**ocicl registry names:** `screamer`

---


## si-kanren

**System Name:** `si-kanren`

**Purpose:** An implementation of microKanren in Common Lisp, with disequality store.

**Why Use It:**
- **microKanren**: microKanren implementation in Common Lisp based on the 2013 Scheme Workshop paper
- **Extra Constraints**: Adds disequality, `numbero`, `symbolo` and `absento` constraints
- **Pure Lisp**: Written in pure and simple Common Lisp without external libraries, record types or structs

**Best For:** Relational programming experiments with constraints in Common Lisp.

**Upstream:** [Project source](https://github.com/rgc69/si-kanren)

**ocicl recipes:** [si-kanren](https://github.com/ocicl/si-kanren/blob/master/README.org)

**ocicl registry names:** `si-kanren`

---
