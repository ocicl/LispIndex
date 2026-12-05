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

**Why Use It:**
- **Composition**: Provides `compose`, `compose2` and binary compose variants
- **Currying**: `curry-left` fixes the left argument of a binary function
- **Higher-Order Utilities**: Utilities for partial application and argument manipulation

**Best For:** Functional-style Lisp code that composes and curries functions.

**Upstream:** [Project source](https://github.com/jrm-code-project/function)

**ocicl recipes:** [function](https://github.com/ocicl/function/blob/master/README.org)

---


## parameterized-function

**System Name:** `parameterized-function`

**Purpose:** Utilities for defining parameterized functions.

**Why Use It:**
- **Compile-Time Dispatch**: Functions are dispatched on parameters at compile time when the first argument is a constant quoted list
- **Runtime Fallback**: If the first argument is not constant, dispatch occurs at runtime
- **Declared Dispatchers**: `define-dispatch-function` declares the dispatch parameters, and `define-parameterized-function` defines each variant

**Best For:** Best for code that wants type-parameterized function variants selected at macroexpansion time.

**Upstream:** [Project source](https://github.com/stylewarning/parameterized-function)

**ocicl recipes:** [parameterized-function](https://github.com/ocicl/parameterized-function/blob/master/README.org)

**ocicl registry names:** `parameterized-function`

---


## specialization-store

**System Name:** `specialization-store`

**Purpose:** Store functions whose behavior depends on the types of objects passed.

**Why Use It:**
- **Store Functions**: New kind of function whose behavior is selected by the types of its arguments
- **Types Not Classes**: Dispatch uses types rather than classes, and considers optional, rest and keyword arguments
- **Compile-Time Dispatch**: Supports compile time optimizations using compiler macros and the CLTL2 environment API
- **Customizable**: Includes a meta object protocol to change the default implementation
- **Tested Implementations**: Tested on SBCL, Clozure CL, CMUCL and ECL

**Best For:** Writing functions whose implementations are chosen by argument types, all performing the same task.

**Upstream:** [Project source](https://github.com/markcox80/specialization-store)

**ocicl recipes:** [specialization-store](https://github.com/ocicl/specialization-store/blob/master/README.org)

**ocicl registry names:** `specialization-store`

---


## strict-function

**System Name:** `strict-function`

**Purpose:** Utilities for strict function definitions.

**Why Use It:**
- **Typed Inputs**: `define-strict-function` declares the type of each argument via `:inputs`
- **Typed Outputs**: Optional `:outputs` declares the types of return values, including multiple values
- **Full Lambda Lists**: Examples cover optional, rest, keyword and `&aux` parameters
- **Quux Origin**: Based on strict-functions.lisp from the quux library

**Best For:** Defining functions whose argument and return types are declared in one form.

**Upstream:** [Project source](https://github.com/cxxxr/strict-function)

**ocicl recipes:** [strict-function](https://github.com/ocicl/strict-function/blob/master/README.org)

**ocicl registry names:** `strict-function`

---


## template

**System Name:** `template`

**Purpose:** Templates and template functions modeled on C++ templates.

**Why Use It:**
- **Templates**: Templates and template functions, similar to C++ templates
- **Type Instantiation**: `define-templated-function` plus `instantiate-templated-function` for chosen types
- **Typed Dispatch**: Instantiated versions are called with a type list such as `'(fixnum)`

**Best For:** Writing one generic function body that is instantiated for specific types.

**Upstream:** [Project source](https://github.com/stylewarning/template)

**ocicl recipes:** [template](https://github.com/ocicl/template/blob/master/README.org)

**ocicl registry names:** `template`

---


## template-function

**System Names:** `template-function-tests`, `template-function`

**Purpose:** When code is a function of type.

**Why Use It:**
- **Type-Specialized Code**: Request an implementation specialized to a set of types
- **Runtime Selection**: The generated specialization is associated with a template function object and selected automatically
- **Generality Kept**: Avoids sacrificing generality for performance when working with arrays, sequences and numbers

**Best For:** Algorithms over arrays, sequences or numbers that need type-specialized implementations.

**Upstream:** [Project source](https://github.com/markcox80/template-function)

**ocicl recipes:** [template-function](https://github.com/ocicl/template-function/blob/master/README.org)

**ocicl registry names:** `template-function`, `template-function-tests`

---


## temporal-functions

**System Name:** `temporal-functions`

**Purpose:** Rewrite of the temporal function code from cepl.

**Why Use It:**
- **Time-Aware Lambda**: `tlambda` is a lambda with an internal concept of time
- **Expiry**: After its window the function returns `nil` and signals an expired condition; `expiredp` checks it
- **Sequencing**: `then` chains stages such as several `before` windows
- **State Machine**: Complex forms expand into a fast state-machine

**Best For:** Code that should act only for a limited time window or run in timed stages.

**Upstream:** [Project source](https://github.com/cbaggers/temporal-functions)

**ocicl recipes:** [temporal-functions](https://github.com/ocicl/temporal-functions/blob/master/README.org)

**ocicl registry names:** `temporal-functions`

---


## transparent-wrap

**System Name:** `transparent-wrap`

**Purpose:** Generate wrapper functions that display the same signature in the SLIME minibuffer as the functions they wrap. Available through Quicklisp.

**Why Use It:**
- **Signature-Preserving Wrappers**: Generates wrapper functions with the same signature as the wrapped functions
- **SLIME Arglists**: Keeps the function signature visible in the SLIME minibuffer
- **Wrapping Foreign Calls**: Example masks float traps around lispbuilder-sdl calls instead of disabling them globally

**Best For:** Wrapping whole packages of functions, such as foreign-call bindings, while keeping their interactive signatures.

**Upstream:** [Project source](https://github.com/DalekBaldwin/transparent-wrap)

**ocicl recipes:** [transparent-wrap](https://github.com/ocicl/transparent-wrap/blob/master/README.org)

**ocicl registry names:** `transparent-wrap`

---
