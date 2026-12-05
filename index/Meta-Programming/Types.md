# Meta-Programming: Types

17 libraries

---

## cl-form-types

**System Name:** `cl-form-types`

**Purpose:** Determine value types of Common Lisp forms from environment information.

**Why Use It:**
- **Type Inference**: Infer types of forms from environment declarations
- **Static Analysis**: Analyze code for type information
- **Compiler Integration**: Works with CLTL2 environment API
- **Full Coverage**: Supports all special forms except CATCH
- **Macro Expansion**: Fully expands macros and symbol-macros
- **Type Safety**: Enable better type checking in your code

**Best For:** Static analysis tools, type checkers, and compiler optimizations.

**Note:** Requires cl-environments library.

**ocicl recipes:** [cl-form-types](https://github.com/ocicl/cl-form-types/blob/main/README.org)

**ocicl registry names:** `cl-form-types`

---


## trivial-types

**System Name:** `trivial-types`

**Purpose:** Missing but important type definitions.

**Why Use It:**
- **Proper-List**: Proper list type (vs circular)
- **Association-List**: Alist type definition
- **Property-List**: Plist type definition
- **Tuple**: Tuple types
- **Designators**: Package/stream/pathname designators from ANSI
- **Type Safety**: More accurate type declarations

**Best For:** More precise type declarations in your code.

**Note:** Makes type declarations more specific and accurate.

**ocicl recipes:** [trivial-types](https://github.com/ocicl/trivial-types/blob/master/README.org)

**ocicl registry names:** `trivial-types`

---


## cl-rte

**System Name:** `rte`

**Purpose:** Rational Type Expression (RTE) system for type-based pattern matching.

**Why Use It:**
- **Type Expressions**: Rational expressions over CL types
- **Pattern Matching**: Sequence matching based on types
- **Type Analysis**: Advanced type manipulation
- **Multiple Packages**: rte, rte-regexp, 2d-array, dispatch modules
- **Research Quality**: PhD thesis result

**Best For:** Type-based dispatch, pattern matching, static analysis, type theory applications.

**Note:** Includes several utility packages.

**ocicl recipes:** [cl-rte](https://github.com/ocicl/cl-rte/blob/master/README.org)

**Additional ASDF systems:** `dispatch`, `rte-regexp`

**ocicl registry names:** `dispatch`, `rte`, `rte-regexp`

---


## defvariant

**System Name:** `defvariant`

**Purpose:** Variant types for Common Lisp (ML-style algebraic data types).

**Why Use It:**
- **Algebraic Types**: ML/Haskell-style variant types
- **Pattern Matching**: match-* macros for variant destructuring
- **Type Safety**: Structured variant constructors
- **ML Nostalgia**: Familiar syntax for functional programmers

**Best For:** Functional programming, abstract syntax trees, type-safe data structures.

**Note:** Brings ML-style variants with pattern matching to Common Lisp.

**ocicl recipes:** [defvariant](https://github.com/ocicl/defvariant/blob/master/README.org)

**ocicl registry names:** `defvariant`

---


## gtype

**System Name:** `gtype`

**Purpose:** Julia-like runtime parametric type checking for Common Lisp with type variable unification.

**Why Use It:**
- **Type Variables**: Use ?t, ?n1, ?n2 as type parameters that unify at runtime (like Julia generics)
- **Runtime Type Safety**: Automatically verify consistent types across function arguments (array element types, dimensions)
- **Matrix Dimension Checking**: Verify compatible matrix dimensions for operations (e.g., gemm matrix multiplication)
- **Static Declarations**: Generates equivalent type declarations for SBCL optimization
- **Non-Invasive**: Uses gtype declarations and resolve macro without modifying defun or special operators
- **Type Inference**: Automatic type consistency checking across related values

**Best For:** Numerical computing, matrix operations, type-safe generic programming, NUMCL foundation.

**Note:** Part of NUMCL project. Best performance on SBCL. MIT license.

**ocicl recipes:** [gtype](https://github.com/ocicl/gtype/blob/master/README.org)

**ocicl registry names:** `gtype`

---


## ctype

**System Name:** `ctype`

**Purpose:** An implementation of the Common Lisp type system.

**Why Use It:**
- **Type System**: Complete reimplementation of CL type operations
- **Multi-Implementation**: Support for SBCL, CCL, CMUCL, CLASP, ABCL, ECL, SICL
- **Type Inference**: Advanced type derivation and function return types
- **Data Structure Types**: Extensions for typed lists, plists, arrays, and hash tables
- **Precise Semantics**: More precise type operations than standard CL

**Best For:** Advanced type checking, type inference, and static analysis tools.

**Note:** Licensed under BSD. Author: Bike.

**ocicl recipes:** [ctype](https://github.com/ocicl/ctype/blob/master/README.org)

**ocicl registry names:** `ctype`

---


## extensible-compound-types

**System Name:** `extensible-compound-types`

**Purpose:** EXTENSIBLE-COMPOUND-TYPES for user-defined compound-types like (array &optional element-type dimension-spec).

**Why Use It:**
- **Type System Extension**: Define custom compound type specifiers
- **Type Inference**: Support for type inference and checking with user-defined types
- **TYPEP/SUBTYPEP**: Extended TYPEP and SUBTYPEP for custom types
- **Compiler Integration**: Integrates with compiler type system via compiler-macro-notes
- **Environment Introspection**: Uses introspect-environment and cl-environments
- **Pattern Matching**: Optima integration for pattern matching on types
- **Class Specializers**: Support for specializing on custom type specifiers

**Best For:** Advanced type system programming, creating domain-specific type systems, and improving type safety in complex applications.

---


## extensible-optimizing-coerce

**System Name:** `extensible-optimizing-coerce`

**Purpose:** Extensible alternative to cl:coerce with optimization support.

**Why Use It:**
- **Extensible Coercion**: Define custom coercion rules
- **Type-based Dispatch**: Efficient type-based coercion selection
- **Optimizing**: Support for compile-time optimization of coercions
- **Integration**: Works with extensible-compound-types

**Best For:** Type conversion frameworks, performance-critical coercion, custom type systems.

**Note:** Licensed under MIT. Author: Shubhamkar Ayare. Version 0.1.0.

**ocicl recipes:** [extensible-optimizing-coerce](https://github.com/ocicl/extensible-optimizing-coerce/blob/master/README.org), [trivial-coerce](https://github.com/ocicl/trivial-coerce/blob/master/README.org)

**ocicl registry names:** `extensible-optimizing-coerce`

---


## narrowed-types

**System Name:** `narrowed-types`

**Purpose:** Type definitions narrowed with predicates.

**Why Use It:**
- **Predicate Types**: Define types using predicates
- **Type Narrowing**: Refine existing types
- **No Dependencies**: Pure Common Lisp
- **Type System Extension**: Extend type system with predicates

**Best For:** Applications needing refined type definitions beyond standard Common Lisp type specifiers.

**ocicl recipes:** [narrowed-types](https://github.com/ocicl/narrowed-types/blob/master/README.org)

**ocicl registry names:** `narrowed-types`

---


## lisp-types

**System Name:** `lisp-types`

**Purpose:** Lisp type reduction utilities, and CL type-system compatible ROBDD implementation.

**Why Use It:**
- **Type Reduction**: Simplify and reduce complex type expressions
- **ROBDD Integration**: Binary Decision Diagram implementation for type systems
- **SUBTYPEP Enhancement**: Enhanced type relationship analysis
- **Type Decomposition**: Break down complex types into simpler forms
- **SAT Solving**: Satisfiability checking for type expressions
- **TYPECASE Optimization**: Generate optimized typecase forms
- **BDD-Based**: Reduced Ordered Binary Decision Diagram algorithms
- **Type Analysis**: Advanced Common Lisp type system analysis

**Best For:** Advanced type analysis, compiler optimizations, type-based code generation, or projects requiring sophisticated type system operations.

**ocicl recipes:** [lisp-types](https://github.com/ocicl/lisp-types/blob/master/README.org)

**ocicl registry names:** `lisp-types`

---


## peltadot

**System Name:** `peltadot`

**Purpose:** PELTADOT Extends Lisp's Types And Dispatches Over Them - advanced type system and polymorphic functions.

**Why Use It:**
- **Extended Types**: Advanced type system beyond standard CL
- **Polymorphic Functions**: Multiple dispatch on types
- **Type Inference**: Form type inference
- **Parametric Types**: Generic type parameters
- **Traits**: Trait-based programming
- **Optimizations**: Compiler optimizations via type information
- **CLOS Integration**: Works with CLOS
- **Type Coercion**: Automatic and manual type coercion
- **SBCL Deftransform**: SBCL-specific optimizations

**Best For:** Advanced Common Lisp projects requiring sophisticated type systems, static typing benefits, or high-performance polymorphic dispatch.

**ocicl recipes:** [peltadot](https://github.com/ocicl/peltadot/blob/master/README.org)

**ocicl registry names:** `peltadot`

---


## trivialib.type-unify

**System Name:** `trivialib.type-unify`

**Purpose:** Unifies polymorphic type specifiers with type variables against actual type specifiers.

**Why Use It:**
- **Type Unification**: Unify polymorphic types with concrete types
- **Type Variables**: Support for type variables in specifications
- **Trivia Integration**: Works with the Trivia pattern matching library
- **Type Inference**: Helps with type inference systems
- **Environment Introspection**: Uses introspect-environment
- **LLGPL License**: Free software licensing

**Best For:** Advanced type systems, code generators, or pattern matching systems that need type unification.

**ocicl recipes:** [trivialib.type-unify](https://github.com/ocicl/trivialib.type-unify/blob/master/README.org)

**ocicl registry names:** `trivialib.type-unify`

---


## type-r

**System Name:** `type-r`

**Purpose:** Collections of accessor functions and patterns to access elements in compound type specifiers.

**Why Use It:**
- **Type Inspection**: Access components of compound type specifiers
- **Pattern Matching**: Trivia patterns for type specifiers
- **Type Analysis**: Analyze dimensions, element-types, etc.
- **Metaprogramming**: Tools for type-level metaprogramming
- **Alexandria**: Uses Alexandria utilities
- **LLGPL License**: Free software licensing

**Best For:** Advanced metaprogramming, type analysis tools, or code generators working with type specifiers.

**ocicl recipes:** [type-r](https://github.com/ocicl/type-r/blob/master/README.org)

**ocicl registry names:** `type-r`

---


## type-templates

**System Name:** `type-templates`

**Purpose:** A library for defining and expanding templated functions.

**Why Use It:**
- **Function Templates**: Define generic function templates
- **Type Specialization**: Generate specialized versions for different types
- **Compile-Time Expansion**: Templates expanded at compile time
- **Performance**: Create optimized type-specific code
- **Documentation Utils**: Integrated documentation support
- **zlib License**: Permissive licensing

**Best For:** High-performance libraries that need type-specialized code generation without runtime overhead.

**ocicl recipes:** [type-templates](https://github.com/ocicl/type-templates/blob/master/README.org)

**ocicl registry names:** `type-templates`

---


## regular-type-expression

**System Names:** `2d-array-test`, `2d-array`, `adjuvant-test`, `adjuvant`, `cl-robdd-analysis-test`, `cl-robdd-analysis`, `cl-robdd-test`, `cl-robdd`, `dispatch-test`, `dispatch`, `lisp-types-analysis`, `lisp-types-test`, `lisp-types`, `ndfa-test`, `ndfa`, `research`, `rte-regexp-test`, `rte-regexp`, `rte-test`, `rte`, `scrutiny-test`, `scrutiny`

**Purpose:** Regular type expressions for Common Lisp.

**Upstream:** [Project source](https://gitlab.lrde.epita.fr/jnewton/regular-type-expression)

**ocicl recipes:** [regular-type-expression](https://github.com/ocicl/regular-type-expression/blob/master/README.org)

---


## restricted-functions

**System Name:** `restricted-functions`

**Purpose:** Reasoning about functions with restricted argument types.

**Why Use It:**
- **Narrowed Functions**: `restrict` creates functions narrowed to particular argument types
- **Funcallable Instances**: Each restricted function is a `funcallable-standard-class` instance queryable for return types, name and arity
- **Type Inference**: `infer-type` derives types for a wide range of standard Common Lisp functions

**Best For:** Compilers and tools that need to reason about argument and return types of standard functions.

**Upstream:** [Project source](https://github.com/marcoheisig/restricted-functions)

**ocicl recipes:** [restricted-functions](https://github.com/ocicl/restricted-functions/blob/master/README.org)

**ocicl registry names:** `restricted-functions`

---


## simplified-types

**System Name:** `simplified-types`

**Purpose:** Simplification of Common Lisp type specifiers.

**Why Use It:**
- **Type Simplification**: `simplify-type` takes a type specifier and optionally an environment and returns the simplified type
- **Object Types**: `simplified-type-of` returns the simplified type of an object
- **Small Hierarchy**: Simplified type hierarchy balances simplicity and expressiveness

**Best For:** Tools that manipulate Common Lisp type specifiers and want a simpler form to reason about.

**Upstream:** [Project source](https://github.com/marcoheisig/simplified-types)

**ocicl recipes:** [simplified-types](https://github.com/ocicl/simplified-types/blob/master/README.org)

**ocicl registry names:** `simplified-types`

---
