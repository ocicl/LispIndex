# Graphics: GUI-Widgets

8 libraries

---

## file-select

**System Name:** `file-select`

**Purpose:** File selection dialog library.

**Why Use It:**
- **GUI Dialogs**: Native file selection dialogs
- **Repository Moved**: Now on Codeberg (shinmera.com/projects/file-select)
- **Shinmera Project**: Part of Shinmera's ecosystem
- **Cross-platform**: Platform-native file dialogs

**Best For:** GUI applications, file choosers, desktop apps.

**Note:** Repository moved from GitHub to Codeberg in August 2025.

**ocicl recipes:** [file-select](https://github.com/ocicl/file-select/blob/master/README.org)

**ocicl registry names:** `file-select`

---


## filter-maker

**System Name:** `filter-maker`

**Purpose:** GUI filter builder using predicates and keys.

**Why Use It:**
- **Visual Filtering**: GUI-based filter construction
- **Predicates & Keys**: Combine predicates with data keys
- **CLIM-based**: Uses Common Lisp Interface Manager
- **Email-style**: Similar to email filter GUIs
- **Flexible**: Developer provides predicates and keys

**Best For:** Data filtering UIs, search interfaces, query builders.

**Note:** CLIM-based GUI may need styling improvements (author's admission).

**ocicl recipes:** [filter-maker](https://github.com/ocicl/filter-maker/blob/master/README.org)

**ocicl registry names:** `filter-maker`

---


## clim-widgets

**System Name:** `clim-widgets`

**Purpose:** Collection of CLIM widgets including calendar, clock, and treeview.

**Why Use It:**
- **Calendar Widget**: Display calendars
- **Clock Widgets**: Analog and digital clocks
- **Treeview**: Flexible tree display widget
- **Ready-to-Use**: Pre-built CLIM components

**Best For:** CLIM applications, GUI development, widget libraries.

**Note:** Includes customizable treeview with icons and grid options.

**ocicl recipes:** [clim-widgets](https://github.com/ocicl/clim-widgets/blob/master/README.org)

**ocicl registry names:** `clim-widgets`

---


## ltk-mw

**System Name:** `ltk-mw`

**Purpose:** Ltk mega-widgets collection - higher-level widgets built on Ltk.

**Why Use It:**
- **Composite Widgets**: Complex widgets built from basic ones
- **Higher Abstractions**: Higher-level abstractions over basic Tk widgets
- **Extends Ltk**: Built on top of ltk library

**Best For:** Advanced GUI applications, custom widget development, complex UIs.

**Note:** Part of ltk project. By Peter Herth. LLGPL license.

---


## messagebox

**System Name:** `messagebox`

**Purpose:** Library to show native message box dialogs across platforms.

**Why Use It:**
- **Cross-Platform**: Works on Linux, macOS, Windows, Nintendo Switch
- **Native Dialogs**: Uses OS-native dialog boxes (zenity, kdialog, macOS, Win32)
- **Simple API**: Easy-to-use interface for displaying messages
- **No GUI Framework**: Standalone message boxes without full GUI toolkit

**Best For:** Command-line tools needing user feedback, simple notifications, error dialogs.

**ocicl recipes:** [messagebox](https://github.com/ocicl/messagebox/blob/master/README.org)

**ocicl registry names:** `messagebox`

---


## qtools-ui

**System Name:** `qtools-ui`

**Purpose:** Premade Qtools UI components.

**Why Use It:**
- **Widget Collection**: Provides useful widgets and pre-made components for Qt applications
- **Layouting Focus**: Mostly concerns layouting and other base components usable anywhere
- **Replaces Weak Components**: Reinvents Qt components it considers scarcely useful or close to broken
- **Reusable Layouts**: Layouts are designed to be rewriteable and extensible, unlike Qt's usual ones

**Best For:** Qtools users who want reusable, extensible layouts and standard components beyond what Qt provides.

**Upstream:** [Project source](https://codeberg.org/Shinmera/qtools-ui)

**ocicl recipes:** [qtools-ui](https://github.com/ocicl/qtools-ui/blob/master/README.org)

---


## select-file

**System Name:** `select-file`

**Purpose:** A file chooser for Common Lisp applications.

**Why Use It:**
- **CLIM File Selector**: File selector dialog for CLIM 2 and McCLIM applications
- **Customizable**: Includes some programmable customization features
- **Fills A Gap**: Provides a facility missing from McCLIM, as the CLIM 2 specification has no select-file
- **Franz-Like API**: API is similar to the select-file in the Franz CLIM 2 User Guide

**Best For:** McCLIM applications that need a file chooser dialog.

**Upstream:** [Project source](https://github.com/tapioco71/select-file)

**ocicl recipes:** [select-file](https://github.com/ocicl/select-file/blob/master/README.org)

**ocicl registry names:** `select-file`

---


## trivial-debug-console

**System Name:** `trivial-debug-console`

**Purpose:** Better console behavior for GUI Lisp apps on Windows.

**Why Use It:**
- **Windows Console Toggle**: Un-hides the console window when the debugger is entered and re-hides it afterwards
- **Wrap Functions**: `debuggify` applies a function to arguments with the debug wrapper
- **Wrap Bodies**: `with-debug-console` wraps a series of actions
- **Normal Errors**: `*debugger-hook*` and regular error handling keep working normally

**Best For:** GUI applications on Windows built with SBCL or CLISP that need a console only when debugging.

**Note:** Works only on Windows.

**Upstream:** [Project source](https://github.com/mtstickney/trivial-debug-console)

**ocicl recipes:** [trivial-debug-console](https://github.com/ocicl/trivial-debug-console/blob/master/README.org)

**ocicl registry names:** `trivial-debug-console`

---
