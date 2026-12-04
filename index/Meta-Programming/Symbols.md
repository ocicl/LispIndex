# Meta-Programming: Symbols

4 libraries

---

## nsymbols

**System Name:** `nsymbols`

**Purpose:** A set of convenience functions to list class, variable, function, and other symbols.

**Why Use It:**
- **Symbol Introspection**: List symbols by type
- **Class Symbols**: Find all classes
- **Function Symbols**: Find all functions
- **Variable Symbols**: Find all variables
- **Star Variant**: Enhanced version with better results
- **Atlas Engineer**: Part of Atlas Engineer ecosystem

**Best For:** Development tools, REPLs, and introspection utilities needing to query and categorize symbols in packages.

**ocicl recipes:** [nsymbols](https://github.com/ocicl/nsymbols/blob/master/README.org)

**ocicl registry names:** `nsymbols`

---


## symbol-munger

**System Name:** `symbol-munger`

**Purpose:** Functions to convert between the spacing and capitalization conventions of various environments.

**Why Use It:**
- **Case Conversion**: Convert between naming conventions
- **Multiple Styles**: CamelCase, snake_case, kebab-case conversions
- **Symbol Manipulation**: Transform symbol names
- **Iterate Integration**: Uses Iterate for transformations
- **Interoperability**: Interface with different naming conventions
- **MIT License**: Permissive licensing

**Best For:** Foreign function interfaces, web APIs, or database interfaces where naming conventions differ from Lisp conventions.

**ocicl recipes:** [symbol-munger](https://github.com/ocicl/symbol-munger/blob/master/README.org)

**ocicl registry names:** `symbol-munger`

---


## synonyms

**System Name:** `synonyms`

**Purpose:** Defines synonyms for Common Lisp symbols.

**Why Use It:**
- **Synonyms Only**: Provides synonyms for existing CL functionality, with no new algorithms or data structures
- **Readability**: Includes names such as TRUE and FALSE
- **Functional Style**: Includes helpers such as STRCAT and NON-ZERO-P

**Best For:** Programmers who want alternative, more readable names for common CL operations.

**Upstream:** [Project source](https://github.com/stylewarning/synonyms)

**ocicl recipes:** [synonyms](https://github.com/ocicl/synonyms/blob/master/README.org)

**ocicl registry names:** `synonyms`

---


## vault

**System Names:** `-depends-on`, `vault`, `vault/docs`

**Purpose:** A small Common Lisp utility that maps symbols to functions.

**Why Use It:**
- **Function Namespace**: A vault maps symbols to functions, like a separate namespace for functions
- **No Package Pollution**: Lets you name functions without polluting a package
- **Extensible Macros**: Handy for macros where users can define named extensions

**Best For:** Best for macro authors who want user-extensible named functions outside normal packages.

**Upstream:** [Project source](https://github.com/HectareaGalbis/vault)

**ocicl recipes:** [vault](https://github.com/ocicl/vault/blob/main/README.org)

**ocicl registry names:** `-depends-on`, `vault`, `vault/docs`

---
