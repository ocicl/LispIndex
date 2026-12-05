# Meta-Programming: Reflection

6 libraries

---

## descriptions

**System Name:** `descriptions`

**Purpose:** Meta-level descriptions library for domain models.

**Why Use It:**
- **Meta Descriptions**: Describe domain model aspects declaratively
- **Magritte-Inspired**: Inspired by Smalltalk Magritte
- **Auto-Generation**: Generate views, editors, validators from descriptions
- **Serialization Schemas**: Auto-generate serialization from descriptions
- **Composable**: Description objects are composable and inheritable

**Best For:** Domain modeling, MVC frameworks, form generation, data validation.

**Note:** MIT License. By Mariano Montone. Inspired by Smalltalk Magritte and Lisp On Lines.

**ocicl recipes:** [descriptions](https://github.com/ocicl/descriptions/blob/master/README.org)

**ocicl registry names:** `descriptions`

---


## definitions

**System Name:** `definitions`

**Purpose:** General definitions reflection library.

**Why Use It:**
- **Reflection**: Introspect definitions across implementations
- **Source Locations**: Find where functions, variables, classes are defined
- **Multi-Implementation**: Support for SBCL, CCL, CLASP
- **Protocol-Based**: Extensible protocol for definition types
- **Introspection**: Query definition properties and metadata

**Best For:** Development tools requiring code introspection and source location tracking.

**Note:** Licensed under zlib. Author: Yukari Hafner.

**ocicl recipes:** [definitions](https://github.com/ocicl/definitions/blob/master/README.org)

**ocicl registry names:** `definitions`

---


## trivial-arguments

**System Name:** `trivial-arguments`

**Purpose:** A simple library to retrieve the lambda-list of a function.

**Why Use It:**
- **Introspection**: Function lambda-list inspection
- **Portable**: Cross-implementation support
- **SBCL Support**: Uses sb-introspect
- **Reflection**: Runtime function analysis
- **Zlib License**: Very permissive
- **Simple API**: Single main function

**Best For:** Development tools, debuggers, or documentation generators needing to inspect function signatures.

**ocicl recipes:** [trivial-arguments](https://github.com/ocicl/trivial-arguments/blob/master/README.org)

**ocicl registry names:** `trivial-arguments`

---


## dref

**System Names:** `-depends-on`, `dref`, `dref/full`

**Purpose:** DRef is a library for definition introspection, a bit like sb-introspect, but portable.

**Why Use It:**
- **First-Class Definitions**: Introduces `DREF` objects for definitions that lack first-class objects, such as variables
- **Locatives**: Locative types cover variables, macros, functions, methods, types, conditions, packages and readtables
- **Listing Definitions**: Includes operations for listing the definitions of a name
- **Extensible**: Can be extended with new locative types and backends

**Best For:** Tools such as documentation systems that need to refer to Lisp definitions as objects.

**Upstream:** [Project source](https://github.com/melisgl/dref)

**ocicl recipes:** [dref](https://github.com/ocicl/dref/blob/main/README.org)

---


## sandalphon.lambda-list

**System Name:** `sandalphon.lambda-list`

**Purpose:** CL Lambda list parsing and usage.

**Why Use It:**
- **Lambda List Parsing**: Parses a lambda list and a grammar into an object of class `LAMBDA-LIST`
- **Binding Generation**: The other basic component generates bindings
- **General Handling**: Handles the different types of lambda lists, unlike ALEXANDRIA:PARSE-ORDINARY-LAMBDA-LIST

**Best For:** Existing code that already depends on it for manipulating lambda lists.

**Note:** No longer updated; consider Alexandria's parse-ordinary-lambda-list, Ecclesia or CST instead.

**Upstream:** [Project source](https://github.com/Bike/sandalphon.lambda-list)

**ocicl recipes:** [sandalphon.lambda-list](https://github.com/ocicl/sandalphon.lambda-list/blob/master/README.org)

**ocicl registry names:** `sandalphon.lambda-list`

---


## telos

**System Name:** `telos`

**Purpose:** Intent introspection for Common Lisp — make the WHY queryable.

**Why Use It:**
- **Queryable Intent**: Captures the purpose, goals and failure modes of code and lets you query them at runtime
- **Feature Declarations**: `deffeature` records a purpose and goals for a feature
- **Condition Integration**: `define-condition/i` ties conditions to features and the goals each failure violates
- **Agent Context**: Gives LLM agents the intent behind code rather than leaving them to infer it

**Best For:** Codebases where the reasons behind behavior should live in the code and be queried by people or agents.

**Upstream:** [Project source](https://github.com/quasi/telos)

**ocicl recipes:** [telos](https://github.com/ocicl/telos/blob/main/README.org)

**ocicl registry names:** `telos`

---
