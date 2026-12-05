# Meta-Programming: Environments

3 libraries

---

## cl-environments

**System Name:** `cl-environments`

**Purpose:** CLTL2 environment access compatibility layer for all CL implementations.

**Why Use It:**
- **Universal API**: Uniform environment access across implementations, even without CLTL2 support
- **Code Walking**: Automatic code-walking for implementations lacking native CLTL2
- **Environment Augmentation**: Create and manipulate lexical environments portably

**Best For:** Metaprogramming, macros, code analysis, compiler development.

**Note:** No explicit license in README.

**ocicl recipes:** [cl-environments](https://github.com/ocicl/cl-environments/blob/main/README.org)

**ocicl registry names:** `cl-environments`

---


## introspect-environment

**System Name:** `introspect-environment`

**Purpose:** Small interface to portable but nonstandard introspection of CL environments.

**Why Use It:**
- **Environment Introspection**: Query lexical environment
- **Portable**: Works on SBCL, CCL, CMUCL, Clasp
- **Compiler Info**: Access compiler environment data
- **Macro Expanders**: Get macro expander functions
- **Variable Info**: Query variable bindings
- **Function Info**: Query function definitions

**Best For:** Code walkers, advanced macros, development tools, compiler utilities.

**Note:** Licensed under WTFPL. Author: Bike. Based on CLtL2 extensions.

**ocicl recipes:** [introspect-environment](https://github.com/ocicl/introspect-environment/blob/main/README.org)

**ocicl registry names:** `introspect-environment`

---


## Trucler

**System Names:** `trucler`, `trucler-base`, `trucler-reference`, `trucler-native`

**Purpose:** Environment protocol for Common Lisp compilers.

**Why Use It:**
- **Environment Protocol**: CLOS-based protocol for compilers to query and update environments
- **Native Inspection**: The `trucler-native` interface lets library authors inspect native environments
- **Introspection Scope**: Supports variables, functions, tags, blocks and optimization policies
- **Macro-time Use**: Macros can call `describe-variable` on their `&environment` to check local definitions

**Best For:** Compiler authors and macro writers who need to inspect or define Lisp environments.

**Upstream:** [Project source](https://github.com/s-expressionists/Trucler)

**ocicl recipes:** [Trucler](https://github.com/ocicl/Trucler/blob/master/README.org)

**ocicl registry names:** `trucler`, `trucler-base`, `trucler-native`, `trucler-reference`

---
