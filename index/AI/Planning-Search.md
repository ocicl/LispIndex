# AI: Planning-Search

3 libraries

---

## arrival

**System Name:** `arrival`

**Purpose:** Classical planning plan validator.

**Why Use It:**
- **Plan Validation**: Validate classical AI planning plans
- **Modern CL**: Written in modern Common Lisp with Trivia pattern matching
- **Planning Tools**: Essential for AI planning and automated planning research
- **Plan Checking**: Verify that plans are valid solutions

**Best For:** AI planning research and applications using classical planning algorithms.

---


## micmac

**System Name:** `micmac`

**Purpose:** Graph search library and bucket of random bits - alpha-beta, UCT, beam search, MCMC.

**Why Use It:**
- **Game AI**: Game tree search algorithms
- **Alpha-Beta**: Alpha-beta pruning for adversarial search
- **UCT**: Upper Confidence Bound for Trees (Monte Carlo Tree Search)
- **Beam Search**: Heuristic search algorithm
- **MCMC**: Metropolis-Hastings algorithm
- **Game Theory**: Game-theoretic algorithms
- **MGL-PAX**: Well-documented with MGL-PAX

**Best For:** Game AI, board game engines, decision making systems, or projects requiring advanced search algorithms and MCMC sampling.

**ocicl recipes:** [micmac](https://github.com/ocicl/micmac/blob/master/README.org)

**ocicl registry names:** `micmac`

---


## shop3

**System Name:** `shop3`

**Purpose:** A hierarchical task network planner with support for PDDL domains.

**Why Use It:**
- **HTN Planner**: Open source version of the SHOP3 Hierarchical Task Network AI planner
- **PDDL Axioms**: Version 4.2 supports PDDL axioms via `:derived-predicates`
- **PDDL Translation**: Translates PDDL domains into SHOP, with numeric fluents without initial values handled

**Best For:** AI planning work with hierarchical task networks, including PDDL domains.

**Upstream:** [Project source](https://github.com/shop-planner/shop3)

**ocicl recipes:** [shop3](https://github.com/ocicl/shop3/blob/master/README.org)

**ocicl registry names:** `shop3`

---
