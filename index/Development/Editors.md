# Development: Editors

6 libraries

---

## micros

**System Name:** `micros`

**Purpose:** Micro SLIME/Swank implementation forked for Lem editor.

**Why Use It:**
- **Lem Integration**: Designed specifically for Lem editor
- **SLIME Independence**: Avoids SLIME version coupling
- **Stable Interface**: Not subject to SLIME breaking changes
- **Custom Features**: Easier to add Lem-specific features
- **Performance**: Fixes REPL output bottlenecks

**Best For:** Lem editor development, custom SLIME-like tools.

**Note:** Created due to SLIME's tight Emacs coupling and breaking changes.

**ocicl recipes:** [micros](https://github.com/ocicl/micros/blob/master/README.org)

**ocicl registry names:** `micros`

---


## magic-ed

**System Name:** `magic-ed`

**Purpose:** Edit code directly from the REPL.

**Why Use It:**
- **REPL Integration**: Edit functions without leaving REPL
- **Quick Edits**: Fast iteration during development
- **Simple Interface**: Easy to use

**Best For:** Interactive development, REPL-driven workflow, quick fixes.

**Note:** By Sanel Zukan. MIT license.

**ocicl recipes:** [magic-ed](https://github.com/ocicl/magic-ed/blob/master/README.org)

**ocicl registry names:** `magic-ed`

---


## autoload

**System Names:** `autoload`, `autoload-doc`

**Purpose:** A library for autoloading similar to Emacs autoload.

**Upstream:** [Project source](https://github.com/melisgl/autoload)

**ocicl recipes:** [autoload](https://github.com/ocicl/autoload/blob/main/README.org)

**ocicl registry names:** `autoload`, `autoload-doc`

---


## hemlock

**System Names:** `spell`, `hemlock.tty`, `hemlock.qt`, `hemlock.clx`, `hemlock.base`

**Purpose:** Portable version of the Hemlock editor.

**Upstream:** [Project source](https://github.com/bluelisp/hemlock)

**ocicl recipes:** [hemlock](https://github.com/ocicl/hemlock/blob/master/README.org)

---


## lem-base16-themes

**System Name:** `lem-base16-themes`

**Purpose:** Base16 themes for Lem editor/IDE.

**Upstream:** [Project source](https://github.com/lukpank/lem-base16-themes)

**ocicl recipes:** [lem-base16-themes](https://github.com/ocicl/lem-base16-themes/blob/master/README.org)

**ocicl registry names:** `lem-base16-themes`

---


## projectured

**System Names:** `projectured.document`, `projectured.editor`, `projectured.executable`, `projectured.projection`, `projectured.sdl`, `projectured.sdl.test`, `projectured.swank`, `projectured.test`

**Purpose:** A generic purpose projectional editor.

**Upstream:** [Project source](https://github.com/projectured/projectured)

**ocicl recipes:** [projectured](https://github.com/ocicl/projectured/blob/master/README.org)

---
