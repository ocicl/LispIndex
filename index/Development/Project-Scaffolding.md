# Development: Project-Scaffolding

7 libraries

---

## cl-project

**System Name:** `cl-project`

**Purpose:** Generate modern Common Lisp project skeletons with best practices.

**Why Use It:**
- **Flexible Templates**: CL-EMB-based templates with extensive parameters
- **Modern Style**: One package per file, following CL style guide
- **Unit Testing**: Generates test system automatically (Rove framework)
- **Complete Generation**: .gitignore, README, .asd files, src/, t/ directories
- **Extensive Parameters**: :author, :email, :license, :depends-on, :export, :code, etc.
- **Immediate Compilation**: :load-system t to compile/load after generation
- **Import/Export Control**: :use, :import-from, :export for package definition

**Best For:** Starting new projects, project scaffolding, maintaining consistent project structure.

**Note:** MIT license. By Eitaro Fukamachi.

**ocicl recipes:** [cl-project](https://github.com/ocicl/cl-project/blob/master/README.org)

**ocicl registry names:** `cl-project`

---


## cl-atelier

**System Name:** `cl-atelier`

**Purpose:** Project scaffolding and development tools for Lisp developers.

**Why Use It:**
- **Project Templates**: Generate new Lisp projects with standard structure
- **Linting**: Code quality analysis tools
- **Best Practices**: Enforce consistent project organization
- **Quick Start**: Automated project setup

**Best For:** Starting new projects, maintaining code quality, project scaffolding.

**Note:** MIT license by Melusina.org.

**ocicl recipes:** [cl-atelier](https://github.com/ocicl/cl-atelier/blob/master/README.org)

**Additional ASDF systems:** `org.melusina.atelier`

**ocicl registry names:** `org.melusina.atelier`

---


## mystic

**System Name:** `mystic`

**Purpose:** A project skeleton generator.

**Why Use It:**
- **Project Templates**: Generate project skeletons
- **Mustache Templates**: Uses cl-mustache for templating
- **Configuration**: Uses ubiquitous for settings
- **Time Support**: Uses local-time
- **String Utilities**: Uses split-sequence and anaphora

**Best For:** Creating new Common Lisp projects from customizable templates.

**ocicl recipes:** [mystic](https://github.com/ocicl/mystic/blob/master/README.org)

**ocicl registry names:** `mystic`

---


## quickproject

**System Name:** `quickproject`

**Purpose:** Creates the skeleton of a new Common Lisp project.

**Why Use It:**
- **Project Templates**: Standard project structure generation
- **ASDF Integration**: Creates proper .asd system definitions
- **Template System**: Uses html-template for customization
- **Quick Start**: Get new projects up and running quickly
- **Best Practices**: Follows Common Lisp project conventions
- **Maintained**: By Zach Beane, Quicklisp creator
- **MIT License**: Permissive licensing

**Best For:** Starting new Common Lisp projects, creating library skeletons, or developers wanting standardized project structures.

**ocicl recipes:** [quickproject](https://github.com/ocicl/quickproject/blob/master/README.org)

**ocicl registry names:** `quickproject`

---


## eazy-project

**System Name:** `eazy-project`

**Purpose:** Boost your development!

**Why Use It:**
- **Interactive Generator**: An interactive project generator and manager with a menu, launched with `eazy-project` or `!` at the REPL
- **Template Projects**: Creates projects from templates, as shown in its tutorial
- **Saved State**: `!!` restores the saved Lisp state

**Best For:** Generating and managing Common Lisp projects interactively from the shell or REPL.

**Note:** Originally forked from cl-project but almost entirely rewritten.

**Upstream:** [Project source](https://github.com/guicho271828/eazy-project)

**ocicl recipes:** [eazy-project](https://github.com/ocicl/eazy-project/blob/master/README.org)

---


## skeleton-creator

**System Name:** `skeleton-creator`

**Purpose:** Create projects from a skeleton directory.

**Why Use It:**
- **Project Scaffolding**: Creates projects from a skeleton directory
- **Dependencies**: Uses conf, cl-fad and cl-ppcre

**Best For:** Generating new projects from a template directory.

**Note:** Author tested only on Linux with SBCL.

**Upstream:** [Project source](https://github.com/noloop/skeleton-creator)

**ocicl recipes:** [skeleton-creator](https://github.com/ocicl/skeleton-creator/blob/master/README.org)

---


## trivial-project

**System Name:** `trivial-project`

**Purpose:** A simple project skeleton generator with key-value substitution.

**Why Use It:**
- **Project Generation**: Creates new projects populated with files from a template
- **Key Substitution**: Replaces `~~KEYNAME~~` markers in text, with multipass substitution
- **Configurable**: Filename renaming, file-action manifests and the substitution syntax are all configurable
- **Custom Templates**: `:template-path` selects among your own templates; `.local.tp` stores your name and preferences

**Best For:** Best for developers who regularly scaffold new projects from customizable templates.

**Upstream:** [Project source](https://github.com/stacksmith/trivial-project)

**ocicl recipes:** [trivial-project](https://github.com/ocicl/trivial-project/blob/master/README.org)

**ocicl registry names:** `trivial-project`

---
