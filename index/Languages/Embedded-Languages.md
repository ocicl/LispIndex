# Languages: Embedded-Languages

8 libraries

---

## april

**System Name:** `april`

**Purpose:** APL (Array Programming Language) compiler for Common Lisp.

**Why Use It:**
- **APL in Lisp**: Write APL code that compiles to Common Lisp
- **Array Programming**: Extremely concise array operations
- **Data Processing**: Replace hundreds of lines with single APL expressions
- **Algorithmic Power**: APL's expressive power for numeric processing
- **Lisp Integration**: Full integration with Common Lisp - access Lisp data, databases, files, etc.
- **APL Implementation**: Compiles a subset of APL into Common Lisp

**Best For:** Numeric and array-heavy computation, data analysis, and developers who want APL's expressive power with Lisp's connectivity.

**ocicl recipes:** [april](https://github.com/ocicl/april/blob/master/README.org)

**ocicl registry names:** `april`

---


## cl-forth

**System Name:** `cl-forth`

**Purpose:** Forth 2012 Standard implementation in Common Lisp.

**Why Use It:**
- **Forth Language**: Complete Forth 2012 implementation
- **Embedded**: Use Forth as embedded language
- **Standards Compliant**: Passes Forth 2012 test suite
- **Multiple Platforms**: CCL, SBCL support

**Best For:** Forth development, embedded scripting, language research.

**Note:** MIT license. Full Forth 2012 Standard support.

**ocicl recipes:** [cl-forth](https://github.com/ocicl/cl-forth/blob/master/README.org)

**ocicl registry names:** `cl-forth`

---


## cl-lambdacalc

**System Name:** `cl-lambdacalc`

**Purpose:** Define Lisp functions using lambda calculus syntax.

**Why Use It:**
- **Lambda Calculus Syntax**: Write functions using traditional lambda calculus notation with 'A' as lambda
- **Nested Functions**: Support for nested lambda expressions in function bodies
- **Shortened Arguments**: Can group arguments (Afx.x equivalent to Af.Ax.x)
- **Church Encodings**: Includes Church booleans, numerals, and arithmetic operations
- **Educational Tool**: Define Lisp functions using lambda calculus concepts

**Best For:** Computer science education, functional programming exploration, lambda calculus experimentation.

**ocicl recipes:** [cl-lambdacalc](https://github.com/ocicl/cl-lambdacalc/blob/master/README.org)

**ocicl registry names:** `cl-lambdacalc`

---


## cl-python

**System Name:** `clpython`

**Purpose:** Implementation of Python in Common Lisp for running Python programs in a Lisp environment.

**Why Use It:**
- **Python Interpreter**: Run Python code within Common Lisp
- **Lisp-Python Interop**: Access Lisp libraries from Python and vice versa
- **Mixed Code**: Combine Python and Lisp code in same project
- **Open Source**: LLGPL license for flexible usage

**Best For:** Python-Lisp integration, legacy Python code migration, polyglot applications.

**Note:** LLGPL. Started in 2006, not actively developed since 2013. Requires ASDF 3.3 or higher.

**ocicl recipes:** [cl-python](https://github.com/ocicl/cl-python/blob/master/README.org)

**ocicl registry names:** `clpython`

---


## cl-vhdl

**System Name:** `cl-vhdl`

**Purpose:** VHDL parser and tooling with Lisp macros for hardware description.

**Why Use It:**
- **VHDL Parsing**: Parse VHDL design files
- **Lisp Macros**: Express VHDL with Lisp syntax
- **Grammar Support**: Full VHDL grammar implementation
- **Extensible**: Build custom VHDL tools

**Best For:** Hardware design, FPGA development, VHDL analysis tools.

**Note:** MIT license. Experimental VHDL integration with Common Lisp.

**ocicl recipes:** [cl-vhdl](https://github.com/ocicl/cl-vhdl/blob/master/README.org)

**ocicl registry names:** `cl-vhdl`

---


## ook

**System Name:** `ook`

**Purpose:** A compiler and environment for literate Orangutans (Ook! esoteric language).

**Why Use It:**
- **Esoteric Language**: Implement the Ook! programming language
- **Compiler**: Full Ook! compiler implementation
- **Environment**: Runtime environment for Ook! programs
- **Educational**: Learn about esoteric language implementation
- **Public Domain**: Free to use without restrictions
- **Literate Programming**: Support for literate Orangutan code

**Best For:** Implementing or executing Ook! esoteric language programs, or learning about compiler implementation for fun.

**ocicl recipes:** [ook](https://github.com/ocicl/ook/blob/master/README.org)

**ocicl registry names:** `ook`

---


## openldk

**System Name:** `openldk`

**Purpose:** Java in Common Lisp - Java Virtual Machine implementation.

**Why Use It:**
- **JVM Implementation**: Run Java bytecode in Common Lisp
- **Java Interop**: Execute Java programs from Lisp
- **Classpath Support**: Load Java classes
- **Bytecode Interpretation**: Execute JVM bytecode
- **Reflection**: Java reflection support
- **Native Methods**: Some native method implementations
- **Zip/JAR**: Handle Java archives
- **Multithreading**: Uses bordeaux-threads for Java threads

**Best For:** Running Java code within Common Lisp environments or building Java/Lisp hybrid applications.

**ocicl recipes:** [openldk](https://github.com/ocicl/openldk/blob/master/README.org)

**ocicl registry names:** `openldk`

---


## cl-cel

**System Name:** `cl-cel`

**Purpose:** A cost-bounded Common Expression Language (CEL) compiler and evaluator for Common Lisp.

**Why Use It:**
- **CEL Evaluator**: Compiler and evaluator for the Common Expression Language
- **Compile Once**: Compiles expressions once and checks declared variables and function overloads
- **Cost Limit**: Evaluates against caller-owned bindings with a deterministic cost limit
- **Built-in Library**: Includes strings, regular expressions, lists, sets, timestamps, durations, IP addresses, CIDRs and semantic versions

**Best For:** Evaluating user-supplied CEL expressions under bounded cost.

**Note:** Depends on cl-re2.

**Upstream:** [Project source](https://github.com/atgreen/cl-cel)

**ocicl recipes:** [cl-cel](https://github.com/ocicl/cl-cel/blob/main/README.org)

**ocicl registry names:** `cl-cel`

---
