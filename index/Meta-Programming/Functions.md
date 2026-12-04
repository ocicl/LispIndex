# Meta-Programming: Functions

10 libraries

---

## cl-advice

**System Name:** `cl-advice`

**Purpose:** Lightweight function advising system for Common Lisp.

**Why Use It:**
- **Before/After/Around Advice**: All three advice types
- **Portable**: Works across implementations
- **Named Advice**: Add/remove advice by name
- **Advisable Functions**: Convert regular functions to advisable
- **Compatible Arguments**: Advice must match function signature
- **Function Wrapping**: Non-destructive function modification

**Best For:** AOP (Aspect-Oriented Programming), debugging, instrumentation.

**Note:** Similar to Emacs Lisp's advice system.

**ocicl recipes:** [cl-advice](https://github.com/ocicl/cl-advice/blob/master/README.org)

**ocicl registry names:** `cl-advice`

---


## named-closure

**System Name:** `named-closure`

**Purpose:** Define closures with readable names and inspectable state.

**Why Use It:**
- **Readable Print Syntax**: Named closures print with their name and arguments
- **Inspectable Slots**: Closure state accessible via CLOS slots
- **Hot Updates**: Re-evaluating DEFNCLO updates existing closure instances
- **Funcallable Objects**: Full CLOS integration with funcallable-standard-class

**Best For:** Debugging closures, inspectable function objects, REPL-driven development.

**Note:** MIT licensed by Qiantan Hong. Requires closer-mop, alexandria, serapeum, iterate, trivial-cltl2.

**ocicl recipes:** [named-closure](https://github.com/ocicl/named-closure/blob/master/README.org)

**ocicl registry names:** `named-closure`

---


## function

**System Name:** `function`

**Purpose:** Function utilities and higher-order programming support for Common Lisp.

**Upstream:** [Project source](https://github.com/jrm-code-project/function)

**ocicl recipes:** [function](https://github.com/ocicl/function/blob/master/README.org)

---


## parameterized-function

**System Name:** `parameterized-function`

**Purpose:** Utilities for defining parameterized functions.

**Upstream:** [Project source](https://github.com/stylewarning/parameterized-function)

**ocicl recipes:** [parameterized-function](https://github.com/ocicl/parameterized-function/blob/master/README.org)

**ocicl registry names:** `parameterized-function`

---


## specialization-store

**System Name:** `specialization-store`

**Purpose:** Store functions whose behavior depends on the types of objects passed.

**Upstream:** [Project source](https://github.com/markcox80/specialization-store)

**ocicl recipes:** [specialization-store](https://github.com/ocicl/specialization-store/blob/master/README.org)

**ocicl registry names:** `specialization-store`

---


## strict-function

**System Name:** `strict-function`

**Purpose:** Utilities for strict function definitions.

**Upstream:** [Project source](https://github.com/cxxxr/strict-function)

**ocicl recipes:** [strict-function](https://github.com/ocicl/strict-function/blob/master/README.org)

**ocicl registry names:** `strict-function`

---


## template

**System Name:** `template`

**Purpose:** Templates and template functions modeled on C++ templates.

**Upstream:** [Project source](https://github.com/stylewarning/template)

**ocicl recipes:** [template](https://github.com/ocicl/template/blob/master/README.org)

**ocicl registry names:** `template`

---


## template-function

**System Names:** `template-function-tests`, `template-function`

**Purpose:** When code is a function of type.

**Upstream:** [Project source](https://github.com/markcox80/template-function)

**ocicl recipes:** [template-function](https://github.com/ocicl/template-function/blob/master/README.org)

**ocicl registry names:** `template-function`, `template-function-tests`

---


## temporal-functions

**System Name:** `temporal-functions`

**Purpose:** Rewrite of the temporal function code from cepl.

**Upstream:** [Project source](https://github.com/cbaggers/temporal-functions)

**ocicl recipes:** [temporal-functions](https://github.com/ocicl/temporal-functions/blob/master/README.org)

**ocicl registry names:** `temporal-functions`

---


## transparent-wrap

**System Name:** `transparent-wrap`

**Purpose:** Generate wrapper functions that display the same signature in the SLIME minibuffer as the functions they wrap. Available through Quicklisp.

**Upstream:** [Project source](https://github.com/DalekBaldwin/transparent-wrap)

**ocicl recipes:** [transparent-wrap](https://github.com/ocicl/transparent-wrap/blob/master/README.org)

**ocicl registry names:** `transparent-wrap`

---
