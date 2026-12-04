# System: Modules

4 libraries

---

## modularize

**System Name:** `modularize`

**Purpose:** Module system for organizing code into isolated units.

**Why Use It:**
- **Moved to Codeberg**: Project relocated in August 2025
- **By Shinmera**: Check https://shinmera.com/projects/modularize

**Best For:** Code organization, modularity.

**Note:** This repository no longer receives updates. Use Codeberg instead.

**ocicl recipes:** [modularize](https://github.com/ocicl/modularize/blob/master/README.org)

**ocicl registry names:** `modularize`

---


## modularize-hooks

**System Name:** `modularize-hooks`

**Purpose:** Generic hooks and triggers extension for modularize framework.

**Why Use It:**
- **Event Hooks**: Define and trigger hooks within modules
- **Trigger System**: Generic trigger mechanism for module events
- **Module Integration**: Extends modularize with hook capabilities
- **Flexible Arguments**: Support for various argument patterns via lambda-fiddle

**Best For:** Event-driven architectures, plugin communication, module lifecycle management.

**Note:** zlib License by Yukari Hafner. Extends modularize with event handling capabilities.

**ocicl recipes:** [modularize-hooks](https://github.com/ocicl/modularize-hooks/blob/master/README.org)

**ocicl registry names:** `modularize-hooks`

---


## modularize-interfaces

**System Name:** `modularize-interfaces`

**Purpose:** Programmatic interfaces extension for modularize framework.

**Why Use It:**
- **Interface Definition**: Define abstract interfaces that modules can implement
- **Implementation Switching**: Switch between different interface implementations
- **Component System**: Standard components for interface building
- **Module Contracts**: Enforce contracts between modules via interfaces

**Best For:** Plugin systems, swappable implementations, abstract interfaces, modular design patterns.

**Note:** zlib License by Yukari Hafner. Enables interface-based programming in modularize.

**ocicl recipes:** [modularize-interfaces](https://github.com/ocicl/modularize-interfaces/blob/master/README.org)

**ocicl registry names:** `modularize-interfaces`

---


## deferred

**System Name:** `deferred`

**Purpose:** A simple library allowing you to write code using deferred libraries.

**Why Use It:**
- **Optional Libraries**: Include code that uses a library's symbols without requiring that library as a dependency
- **Deferred Symbols**: `#^` reader macro refers to symbols in packages that do not exist at read time
- **Load On Demand**: `with-deferred-library` loads the library when the code block executes
- **Conditional Compile**: `when-packages` emits code only if the listed packages already exist, otherwise NIL

**Best For:** Libraries with optional integrations that should not add hard dependencies.

**Note:** Deferred SETF functions are unsupported.

**Upstream:** [Project source](https://codeberg.org/shinmera/deferred)

**ocicl recipes:** [deferred](https://github.com/ocicl/deferred/blob/master/README.org)

**ocicl registry names:** `deferred`

---
