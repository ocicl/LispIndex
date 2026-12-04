# Meta-Programming: Reactive

4 libraries

---

## live-cells-cl

**System Name:** `live-cells`

**Purpose:** Reactive programming library for Common Lisp, ported from Live Cells for Dart.

**Why Use It:**
- **Reactive Cells**: Reactive containers that automatically update when dependencies change
- **Computed Cells**: Define cells using expressions that reference other cells
- **Observer Pattern**: Watch cell changes with the LIVE macro
- **Declarative**: Express dynamic relationships between data declaratively
- **Automatic Updates**: No manual dependency tracking needed

**Best For:** Reactive UI programming, data flow applications, and managing complex state dependencies.

**Note:** Licensed under MIT. Author: Alexander Gutev. Beta software subject to changes.

**ocicl recipes:** [live-cells-cl](https://github.com/ocicl/live-cells-cl/blob/master/README.org)

**ocicl registry names:** `live-cells`

---


## cells

**System Name:** `cells`

**Purpose:** Spreadsheet-like expressiveness for CLOS with automatic dependency tracking.

**Why Use It:**
- **Reactive Programming**: Automatic propagation of changes through dependency graphs
- **Declarative**: Express relationships declaratively rather than imperatively
- **CLOS Integration**: Works naturally with Common Lisp Object System
- **Formula Cells**: Cells with formulas that automatically recompute
- **Event Propagation**: Changes cascade through dependent cells automatically

**Best For:** Reactive UIs, data flow programming, spreadsheet-like applications, constraint systems.

**Note:** Ports to Clojure/ClojureScript (MatrixCLJS) and Javascript (MatrixJS) available. Limited documentation, test suite available.

**ocicl recipes:** [cells](https://github.com/ocicl/cells/blob/master/README.org)

**ocicl registry names:** `cells`

---


## cl-refs

**System Name:** `cl-refs`

**Purpose:** Reference cell system for declarative state management with automatic updates.

**Why Use It:**
- **Reactive Cells**: Value holders that share state across refs
- **Automatic Updates**: Setting a ref updates all related refs
- **Computed Refs**: Define relationships between ref cells
- **Declarative**: Specify what should happen, not how
- **Bidirectional**: Set computed refs to update source cells

**Best For:** Reactive programming, state management, GUI applications, data binding.

**Note:** GPL 2.0 or later. Implements reactive reference system for maintaining state.

**ocicl recipes:** [cl-refs](https://github.com/ocicl/cl-refs/blob/master/README.org)

**ocicl registry names:** `cl-refs`

---


## observables

**System Name:** `observables`

**Purpose:** A library for defining activity/changes on objects that can be observed by remote trigger functions.

**Upstream:** [Project source](https://shinmera.com/projects/observables)

**ocicl recipes:** [observables](https://github.com/ocicl/observables/blob/main/README.org)

**ocicl registry names:** `observables`

---
