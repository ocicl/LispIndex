# Meta-Programming: Lenses

4 libraries

---

## fresnel

**System Name:** `fresnel`

**Purpose:** Lenses - lossless, composable bidirectional translations.

**Why Use It:**
- **Lenses**: Bidirectional transformations (get/put in both directions)
- **Program Synthesis**: Used for AST transformation in program synthesis
- **Composable**: Combine lenses for complex transformations
- **DSL Conversion**: Convert between ASTs and simplified DSLs
- **Parser-Like**: Writing lenses feels like writing parsers
- **Automatic Reverse**: Get reverse translation "for free"

**Best For:** Program transformation, AST manipulation, bidirectional data conversion.

**Note:** Not functional lenses/optics - these are bidirectional transformations.

**ocicl recipes:** [fresnel](https://github.com/ocicl/fresnel/blob/master/README.org)

**ocicl registry names:** `fresnel`

---


## modf

**System Name:** `modf`

**Purpose:** setf-like macro for functional programming - modify data structures without mutation.

**Why Use It:**
- **Functional Updates**: Create new objects with requested changes
- **No Mutation**: Original data unchanged
- **Familiar Syntax**: Works like setf but returns new values
- **Many Types**: Lists, arrays, hash tables, CLOS objects, structs
- **define-modf-expander**: Custom expansion definitions
- **Portable**: Works on major Libre Software implementations

**Best For:** Functional programming, immutable data structures, persistent data.

**Note:** By Zach Kost-Smith. Uses heuristics for undefined expanders.

**ocicl recipes:** [modf](https://github.com/ocicl/modf/blob/master/README.org)

**ocicl registry names:** `modf`

---


## lense

**System Name:** `lense`

**Purpose:** Racket style lenses for the Common Lisp.

**Why Use It:**
- **Functional Lenses**: Composable data accessors
- **Immutable Updates**: Functional data structure updates
- **CLOS Integration**: Works with CLOS objects
- **Documentation**: Documentation-utils integration

**Best For:** Functional programming, immutable data structures, data transformation.

**Note:** Licensed under BSD-2. Author: Marek Kochanowicz. Version 0.0.0.

**ocicl recipes:** [lense](https://github.com/ocicl/lense/blob/master/README.org)

**ocicl registry names:** `lense`

---


## picolens

**System Name:** `picolens`

**Purpose:** A tiny library for working with lenses on Common Lisp.

**Why Use It:**
- **Lens Operations**: `view` reads and `set` updates a value through a lens
- **List Lenses**: Includes lenses like `picolens:caar` for nested conses
- **Tiny Library**: Described as a tiny library for working with lenses

**Best For:** Best for functional-style access and updates of nested data with lenses.

**Upstream:** [Project source](https://github.com/shamazmazum/picolens)

**ocicl recipes:** [picolens](https://github.com/ocicl/picolens/blob/master/README.org)

**ocicl registry names:** `picolens`

---
