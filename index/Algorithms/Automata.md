# Algorithms: Automata

5 libraries

---

## cl-automaton

**System Name:** `automaton`

**Purpose:** DFA/NFA finite-state automata implementation with Unicode alphabet and regex operations.

**Why Use It:**
- **Unicode Support**: Full Unicode character alphabet for modern text processing
- **Standard Operations**: Concatenation, union, Kleene star regex operations
- **Advanced Operations**: Intersection, complement, and other non-standard automata operations
- **DFA and NFA**: Support for both deterministic and non-deterministic automata
- **Automaton Derivation**: Based on BRICS Automaton Java library

**Best For:** Pattern matching, lexical analysis, compiler construction, text processing, and formal language applications.

**Note:** License unspecified. Depends on rt test framework. More actively maintained version exists in McCLIM's Drei library.

**ocicl recipes:** [cl-automaton](https://github.com/ocicl/cl-automaton/blob/master/README.org)

**ocicl registry names:** `automaton`

---


## cl-ca

**System Name:** `cl-ca`

**Purpose:** Library for implementing cellular automata programs like Conway's Game of Life.

**Why Use It:**
- **Flexible Architecture**: Stores automata in closure-protected hash table with functional interface
- **Programmable Cells**: Each automaton has state and function called each step
- **Neighborhood Functions**: Built-in Moore and Von Neumann neighborhood implementations
- **Dynamic Behavior**: Automaton functions can modify both state and behavior of cells
- **Step-by-Step Control**: Run-step function for controlled simulation advancement
- **2D Coordinate System**: Uses (x . y) cons pairs as spatial keys

**Best For:** Conway's Game of Life implementations, cellular automaton simulations, artificial life experiments, pattern generation, and educational demonstrations of emergence.

**Note:** Includes example programs. Functions: set-automaton, get-automaton, run-step. Well-documented with docstrings.

**ocicl recipes:** [cl-ca](https://github.com/ocicl/cl-ca/blob/master/README.org)

**ocicl registry names:** `cl-ca`

---


## cl-simple-fsm

**System Name:** `finite-state-machine`

**Purpose:** Intuitive implementation of finite state machines.

**Why Use It:**
- **FSM Framework**: Define and run finite state machines
- **Method-Based Transitions**: Use CLOS methods for state transitions
- **Accepting States**: Mark final/accepting states
- **State History**: Track state machine execution history
- **Generic Events**: Any object can be an event via specialization
- **Subclassable**: Extend finite-state-machine class for custom machines

**Best For:** Parsers, protocol implementations, game AI, workflow engines.

**Note:** MIT License. Clean object-oriented FSM design.

**ocicl recipes:** [cl-simple-fsm](https://github.com/ocicl/cl-simple-fsm/blob/master/README.org)

**ocicl registry names:** `finite-state-machine`

---


## ndfa

**System Name:** `ndfa`

**Purpose:** Implementation of non-deterministic finite automata.

**Why Use It:**
- **NFA Implementation**: Non-deterministic finite automata
- **Minimization**: DFA minimization algorithms
- **Graphviz Export**: Export to DOT format
- **Product Construction**: Automata product operations
- **Transit Operations**: State transition analysis
- **Adjuvant Integration**: Uses adjuvant utilities

**Best For:** Compiler construction, pattern matching, or formal language applications needing finite automata.

**ocicl recipes:** [ndfa](https://github.com/ocicl/ndfa/blob/master/README.org)

**ocicl registry names:** `ndfa`

---


## petri

**System Name:** `petri`

**Purpose:** Implementation of Petri nets in Common Lisp.

**Why Use It:**
- **Petri Nets**: Common Lisp implementation of Petri nets, with "bags" in place of places
- **Funcallable Nets**: Each net is a funcallable object, with `:compress` and `:ignore-errors` keyword arguments
- **Immutable Structure**: Nets are immutable after creation; only the referenced bag objects are mutable
- **Bag Interface**: Bags are queried with `bag-contents`, `bag-insert`, `bag-remove` and `bag-count`

**Best For:** Best for modelling concurrent processes or workflows as Petri nets in Common Lisp.

**Note:** README is beta quality and builds on `phoe-toolbox/bag`.

**Upstream:** [Project source](https://github.com/phoe/petri)

**ocicl recipes:** [petri](https://github.com/ocicl/petri/blob/master/README.org)

**ocicl registry names:** `petri`

---
