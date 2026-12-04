# Meta-Programming: Namespaces

4 libraries

---

## lisp-namespace

**System Name:** `lisp-namespace`

**Purpose:** Provides LISP-N - extensible namespaces in Common Lisp.

**Why Use It:**
- **Custom Namespaces**: Define and manage custom namespaces beyond functions and variables
- **Namespace-let**: Convenient let-style bindings for namespaced values
- **Extensible**: Create your own namespace types
- **Clean API**: Simple interface built on Alexandria

**Best For:** Large codebases, namespace organization, domain-specific languages, modular systems.

**Note:** LLGPL license.

**ocicl recipes:** [lisp-namespace](https://github.com/ocicl/lisp-namespace/blob/main/README.org)

**ocicl registry names:** `lisp-namespace`

---


## in-nomine

**System Name:** `in-nomine`

**Purpose:** Utilities for extensible namespaces in Common Lisp.

**Why Use It:**
- **Namespace Management**: Create and manage custom namespaces
- **Extensible**: Define new namespace types
- **Documentation Support**: Built-in documentation for namespaces
- **Method Integration**: Integrate with CLOS methods

**Best For:** Language extensions, custom namespaces, symbol management.

**Note:** Licensed under LLGPL. Authors: Masataro Asai and Michał "phoe" Herda. Version 1.0.

**ocicl recipes:** [in-nomine](https://github.com/ocicl/in-nomine/blob/master/README.org)

**ocicl registry names:** `in-nomine`

---


## in-nomine

**System Name:** `in-nomine`

**Purpose:** Utilities for extensible namespaces in Common Lisp.

**Why Use It:**
- **Namespace System**: Define custom namespaces
- **Extensible**: Add new namespace types
- **Documentation**: Integrated documentation support
- **MOP Integration**: Closer-MOP based
- **Clean API**: Simple namespace definition
- **Beyond Functions/Variables**: Extend CL's namespace system

**Best For:** Language extensions, namespace management, symbol organization.

**Note:** Licensed under LLGPL. Authors: Masataro Asai, Michał "phoe" Herda. Requires ASDF 3.1+.

---


## package-renaming

**System Name:** `package-renaming`

**Purpose:** This library allows you to locally rename CL packages.

**Upstream:** [Project source](https://gitlab.common-lisp.net/frideau/package-renaming)

**ocicl recipes:** [package-renaming](https://github.com/ocicl/package-renaming/blob/master/README.org)

**ocicl registry names:** `package-renaming`

---
