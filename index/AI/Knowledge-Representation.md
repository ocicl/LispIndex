# AI: Knowledge-Representation

4 libraries

---

## fact-base

**System Name:** `fact-base`

**Purpose:** Simple fact-base data storage for Common Lisp.

**Why Use It:**
- **Fact Storage**: Store and query facts
- **Dependencies**: Uses alexandria, anaphora, local-time, optima, cl-fad
- **Simple Implementation**: Straightforward fact database
- **Pattern Matching**: Uses optima for queries

**Best For:** Logic programming, rule-based systems, knowledge bases.

**Note:** Simple fact database implementation for Lisp.

**ocicl recipes:** [fact-base](https://github.com/ocicl/fact-base/blob/master/README.org)

**ocicl registry names:** `fact-base`

---


## gendl

**System Name:** `gendl`

**Purpose:** Generative Design Language - Knowledge-based engineering framework.

**Upstream:** [Project source](https://gitlab.common-lisp.net/gendl/gendl)

**ocicl recipes:** [gendl](https://github.com/ocicl/gendl/blob/master/README.org)

---


## Racer

**System Names:** `racer`, `lracer`

**Purpose:** Racer is a knowledge representation system that implements a highly optimized tableau calculus for the description logic SRIQ(D).

**Why Use It:**
- **Description Logic**: Knowledge representation system implementing a tableau calculus for the description logic SRIQ(D)
- **Server Mode**: Can run as a server with `(racer:racer-toplevel)` on ACL, CCL or LW, and is also usable directly from Lisp
- **Documentation**: Ships a User's Guide and Reference Manual in the `doc` directory

**Best For:** Knowledge representation and description logic reasoning from Common Lisp.

**Note:** The server toplevel is not available on SBCL.

**Upstream:** [Project source](https://github.com/ha-mo-we/Racer)

**ocicl recipes:** [Racer](https://github.com/ocicl/Racer/blob/master/README.org)

---


## SNARK

**System Names:** `snark-dpll`, `snark-infix-reader`, `snark-auxiliary-packages`, `snark-implementation`, `snark-loads`, `snark-pkg`

**Purpose:** SNARK - SRI's New Automated Reasoning Kit.

**Why Use It:**
- **Theorem Prover**: Automated theorem prover aimed at AI and software engineering applications
- **Inference Rules**: Principal rules are resolution and paramodulation
- **Special Features**: Supports special unification algorithms, sorts, answer construction for program synthesis and procedural attachment
- **Extensible**: Can be extended with Lisp code and specialized with strategic controls

**Best For:** Applications needing automated reasoning over large sets of assertions.

**Upstream:** [Project source](https://github.com/nilqed/SNARK)

**ocicl recipes:** [SNARK](https://github.com/ocicl/SNARK/blob/master/README.org)

**ocicl registry names:** `snark-auxiliary-packages`, `snark-dpll`, `snark-implementation`, `snark-infix-reader`, `snark-loads`, `snark-pkg`

---
