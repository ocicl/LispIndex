# Foreign-Interface: Python

7 libraries

---

## py4cl2

**System Name:** `py4cl2`

**Purpose:** Integration between Common Lisp and Python (py4cl fork).

**Why Use It:**
- **defpymodule**: Import Python modules as Lisp packages
- **Call Python**: Invoke Python functions from Lisp
- **Call Lisp**: Invoke Lisp functions from Python
- **NumPy/SciPy**: Use scientific Python libraries
- **Matplotlib**: Generate plots from Lisp
- **Array Integration**: Pass arrays between Lisp and Python
- **Type Conversion**: Automatic type conversions

**Best For:** Scientific computing, data science, using Python libraries from Lisp.

**Note:** Fork of bendudson/py4cl. Requires bash 4+. Active development.

**ocicl recipes:** [py4cl2](https://github.com/ocicl/py4cl2/blob/master/README.org)

**ocicl registry names:** `py4cl2`

---


## burgled-batteries

**System Name:** `burgled-batteries`

**Purpose:** A bridge between Python and Lisp (FFI bindings, etc.).

**Why Use It:**
- **CPython Bridge**: Shim between CPython and Common Lisp
- **Python Libraries**: `import` and `defpyfun` expose Python library functions as Lisp functions
- **Embedded Python**: `startup-python` and `run` let you evaluate Python strings from Lisp
- **Deep Integration**: Aims to make Python libraries work without callers caring they are written in Python
- **Alternative to CLPython**: README suggests it for low-resource machines or Python libraries written in C

**Best For:** Calling Python libraries, including C extensions, from Common Lisp.

**Note:** The README says integration is not complete and may never be.

**Upstream:** [Project source](https://github.com/pinterface/burgled-batteries)

**ocicl recipes:** [burgled-batteries](https://github.com/ocicl/burgled-batteries/blob/master/README.org)

---


## burgled-batteries.syntax

**System Name:** `burgled-batteries.syntax`

**Purpose:** Embedded Python syntax for burgled-batteries.

**Why Use It:**
- **Embedded Python**: Python expressions written inside square brackets in Lisp code
- **Lisp Variables**: Identifiers starting with `$` are Lisp variable references
- **Result Conversion**: The `^` operator converts a Python result into a Lisp object
- **Lisp Expressions**: `$(<lisp expression>)` embeds Lisp inside Python code

**Best For:** Writing burgled-batteries calls with Python-like syntax.

**Note:** Enable with `(python.syntax:enable-python-syntax)`.

**Upstream:** [Project source](https://github.com/mmontone/burgled-batteries.syntax)

**ocicl recipes:** [burgled-batteries.syntax](https://github.com/ocicl/burgled-batteries.syntax/blob/master/README.org)

---


## burgled-batteries3

**System Name:** `burgled-batteries3`

**Purpose:** A bridge between Python and Lisp (FFI bindings, etc.).

**Why Use It:**
- **Python 3 Bridge**: Shim between Python 3 (CPython) and Common Lisp
- **Python Libraries**: `import` and `defpyfun` expose Python library functions as Lisp functions
- **Embedded Python**: `startup-python` and `run` evaluate Python from Lisp
- **Deep Integration**: Aims for CLPython-like integration where users need not care a library is written in Python

**Best For:** Calling Python 3 libraries, including C extensions, from Common Lisp.

**Note:** The README says integration is not complete and may never be.

**Upstream:** [Project source](https://github.com/mbakke/burgled-batteries3)

**ocicl recipes:** [burgled-batteries3](https://github.com/ocicl/burgled-batteries3/blob/master/README.org)

---


## cl-python-venv

**System Name:** `python-venv`

**Purpose:** Manage python virtual environments from Common Lisp.

**Upstream:** [Project source](https://github.com/atgreen/cl-python-venv)

**ocicl recipes:** [cl-python-venv](https://github.com/ocicl/cl-python-venv/blob/master/README.org)

**ocicl registry names:** `python-venv`

---


## py4cl

**System Name:** `py4cl`

**Purpose:** Call python from Common Lisp.

**Why Use It:**
- **Lisp-Python Bridge**: Lets Common Lisp interact with Python code
- **Stream Communication**: Talks to a separate Python process over streams, unlike the CFFI approach of burgled-batteries
- **Optional NumPy**: NumPy can be used for multidimensional arrays

**Best For:** Best for calling Python libraries from Common Lisp without CFFI.

**Note:** Needs ASDF 3.2.0 or later for `uiop:launch-program`, and CLISP is not supported.

**Upstream:** [Project source](https://github.com/bendudson/py4cl)

**ocicl recipes:** [py4cl](https://github.com/ocicl/py4cl/blob/master/README.org)

**ocicl registry names:** `py4cl`

---


## py4cl2-cffi

**System Name:** `py4cl2-cffi`

**Purpose:** CFFI based alternative to py4cl2.

**Why Use It:**
- **CFFI Python Interface**: Interfaces with Python from Common Lisp through CFFI rather than a separate process
- **Documented Design**: A published paper describes the broad design

**Best For:** Best for calling Python from Common Lisp via CFFI.

**Note:** The author does not recommend it yet for production or long-term projects.

**Upstream:** [Project source](https://github.com/digikar99/py4cl2-cffi)

**ocicl recipes:** [py4cl2-cffi](https://github.com/ocicl/py4cl2-cffi/blob/master/README.org)

**ocicl registry names:** `py4cl2-cffi`

---
