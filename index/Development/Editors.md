# Development: Editors

15 libraries

---

## able

**System Name:** `able`

**Purpose:** A Common Lisp editor for MacOS X, Linux, and Windows.

**Why Use It:**
- **Cross-Platform**: Runs on MacOS, Linux, and Windows
- **Lisp-Native**: Editor written entirely in Common Lisp
- **ltk-Based**: Uses Tcl/Tk via the ltk library for GUI
- **Self-Contained**: Complete editing environment in Lisp

**Best For:** Users wanting a Lisp-based editor or projects needing an embeddable editor component.

**ocicl recipes:** [able](https://github.com/ocicl/able/blob/master/README.org)

**ocicl registry names:** `able`

---


## cl-indentify

**System Name:** `cl-indentify`

**Purpose:** Automatically indent Common Lisp source files.

**Why Use It:**
- **Auto-Formatting**: Automatically format/indent Lisp code
- **Template System**: Sophisticated indentation template system
- **Command-Line Utility**: Can be used as CLI tool via Roswell
- **Customizable**: Configure indentation for custom forms
- **Better than scmindent**: More complex indentation handling

**Best For:** Code formatting and maintaining consistent style in projects.

**ocicl recipes:** [cl-indentify](https://github.com/ocicl/cl-indentify/blob/master/README.org)

**ocicl registry names:** `cl-indentify`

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


## climacs

**System Name:** `climacs`

**Purpose:** Common Lisp CLIM-based Emacs editor.

**Why Use It:**
- **CLIM Integration**: Full CLIM application
- **Efficient Buffers**: Flexichain-based buffer protocol
- **Powerful Undo**: General and powerful undo protocol
- **Syntax Highlighting**: Incremental parsers for Common Lisp

**Best For:** Lisp development, CLIM applications, customizable editing.

**Note:** Aims to merge Goatee and Portable Hemlock. Supports arbitrary objects in buffers.

**ocicl recipes:** [climacs](https://github.com/ocicl/climacs/blob/master/README.org)

**ocicl registry names:** `climacs`

---


## cl-neovim

**System Name:** `cl-neovim`

**Purpose:** Neovim client library for writing Neovim plugins in Common Lisp.

**Why Use It:**
- **Plugin Development**: Write Neovim plugins in Common Lisp
- **Full API Access**: Access complete Neovim API with Lisp naming conventions
- **REPL Integration**: Test plugins interactively from REPL
- **Callbacks**: Define commands, autocmds, and functions with macro DSL
- **Synchronous/Asynchronous**: Choose blocking or non-blocking callbacks
- **Plugin Host**: Includes plugin host for running Lisp plugins in Neovim

**Best For:** Neovim users, editor plugin development, interactive text editing tools.

**Note:** MIT License. Requires libuv.

**ocicl recipes:** [cl-neovim](https://github.com/ocicl/cl-neovim/blob/master/README.org)

**ocicl registry names:** `cl-neovim`

---


## Cluffer

**System Name:** `cluffer-base`

**Purpose:** Protocol library for text-editor buffers with efficient line-based editing.

**Why Use It:**
- **Editor Foundation**: Core protocol for building text editors
- **Efficient**: Optimized for common editor operations
- **Flexible**: Multiple implementation strategies
- **Cursor Management**: Built-in support for multiple cursors

**Best For:** Building text editors, IDE components, code analysis tools.

**Note:** Part of the Second Climacs project. Used by McCLIM-based editors.

**ocicl recipes:** [Cluffer](https://github.com/ocicl/Cluffer/blob/master/README.org)

**Additional ASDF systems:** `cluffer`

**ocicl registry names:** `cluffer`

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


## lem

**System Name:** `lem/core`, `lem`

**Purpose:** Text editor and IDE for Common Lisp.

**Why Use It:**
- **Modern Editor**: Emacs-like editor written in Common Lisp
- **Language Support**: Multiple programming languages
- **LSP Support**: Language Server Protocol integration
- **Extensible**: Rich extension system
- **Multiple Frontends**: ncurses, webview, SDL2

**Best For:** Common Lisp development, text editing, IDE functionality.

**Note:** Licensed under MIT. Version 2.3.0. Includes extensive language mode support.

**ocicl recipes:** [lem](https://github.com/ocicl/lem/blob/master/README.org)

**Additional ASDF systems:** `lem-patch-mode`, `lem-tests`, `lem-ollama`, `lem-migemo`, `lem-mouse-sgr1006`, `lem-bracket-paren-mode`, `lem-trailing-spaces`, `lem-google-translate`, `lem-calc-mode`, `lem-tetris`, `lem-selection-mode`, `lem-modeline-battery`, `lem-version-up`, `lem-fbar`, `lem-c-mode`, `lem-sql-mode`, `lem-elisp-mode`, `lem-ocaml-mode`, `lem-color-preview`, `lem-css-mode`, `lem-paredit-mode`, `lem-rust-mode`, `lem-dart-mode`, `lem-documentation-mode`, `lem-asciidoc-mode`, `lem-java-mode`, `lem-welcome`, `lem-shell-mode`, `lem-json-mode`, `lem-js-mode`, `lem-html-mode`, `lem-lisp-mode`, `lem-elixir-mode`, `lem-scheme-mode`, `lem-python-mode`, `lem-makefile-mode`, `lem-go-mode`, `lem-posix-shell-mode`, `lem-asm-mode`, `lem-lsp-mode`, `lem-dot-mode`, `lem-swift-mode`, `lem-scala-mode`, `lem-vi-mode`, `lem-yaml-mode`, `lem-nim-mode`, `lem-typescript-mode`, `lem-haskell-mode`, `lem-review-mode`, `lem-xml-mode`, `lem-markdown-mode`, `lem-process`, `lem-lsp-base`, `lem-lisp-syntax`, `lem-language-server`, `lem-language-client`, `lem-encodings`, `lem-encodings-table`, `lem-fake-interface`, `lem-sdl2`, `lem-pdcurses`, `lem-ncurses`

**ocicl registry names:** `lem`, `lem-asciidoc-mode`, `lem-asm-mode`, `lem-bracket-paren-mode`, `lem-c-mode`, `lem-calc-mode`, `lem-color-preview`, `lem-css-mode`, `lem-dart-mode`, `lem-documentation-mode`, `lem-dot-mode`, `lem-elisp-mode`, `lem-elixir-mode`, `lem-encodings`, `lem-encodings-table`, `lem-fake-interface`, `lem-fbar`, `lem-go-mode`, `lem-google-translate`, `lem-haskell-mode`, `lem-html-mode`, `lem-java-mode`, `lem-js-mode`, `lem-json-mode`, `lem-jsonrpc`, `lem-jsonrpc_slash_executable`, `lem-language-client`, `lem-language-server`, `lem-language-server_slash_cli`, `lem-lisp-mode`, `lem-lisp-mode_slash_v2`, `lem-lisp-syntax`, `lem-lsp-base`, `lem-lsp-mode`, `lem-makefile-mode`, `lem-markdown-mode`, `lem-migemo`, `lem-modeline-battery`, `lem-mouse-sgr1006`, `lem-ncurses`, `lem-nim-mode`, `lem-ocaml-mode`, `lem-ollama`, `lem-paredit-mode`, `lem-paredit-mode_slash_tests`, `lem-patch-mode`, `lem-pdcurses`, `lem-posix-shell-mode`, `lem-process`, `lem-python-mode`, `lem-review-mode`, `lem-rust-mode`, `lem-scala-mode`, `lem-scheme-mode`, `lem-sdl2`, `lem-sdl2_slash_executable`, `lem-selection-mode`, `lem-shell-mode`, `lem-socket-utils`, `lem-sql-mode`, `lem-swift-mode`, `lem-tests`, `lem-tetris`, `lem-trailing-spaces`, `lem-typescript-mode`, `lem-version-up`, `lem-vi-mode`, `lem-vi-mode_slash_tests`, `lem-welcome`, `lem-xml-mode`, `lem-yaml-mode`, `lem/extensions`, `lem_slash_executable`, `lem_slash_extensions`, `lem_slash_legit`

---


## lem-extension-manager

**System Name:** `lem-extension-manager`

**Purpose:** Configuration library for managing Lem packages.

**Why Use It:**
- **Package Management**: Manage Lem extensions
- **Configuration**: Extension configuration system
- **Integration**: Works with Lem editor
- **Modular**: Clean extension architecture

**Best For:** Lem editor customization, extension development.

**Note:** Licensed under MIT. Part of Lem ecosystem.

**ocicl recipes:** [lem-extension-manager](https://github.com/ocicl/lem-extension-manager/blob/master/README.org)

**ocicl registry names:** `lem-extension-manager`

---


## minilem

**System Name:** `minilem`

**Purpose:** Minimal version of Lem, an Emacs-like editor for Common Lisp.

**Why Use It:**
- **Emacs-like Editing**: Emacs-style editor implemented in Common Lisp
- **Self-Modifying**: Editor that can modify itself
- **Lisp Mode**: Full-featured Lisp editing mode with SLIME integration
- **VI Mode**: VI-style modal editing support
- **Paredit Mode**: Structural editing for Lisp code
- **Multiple Encodings**: Support for various character encodings
- **Swank Integration**: Connect to running Lisp processes
- **REPL Integration**: Interactive Lisp REPL within the editor
- **Syntax Highlighting**: TextMate-style grammar support
- **Extensible**: Written in Common Lisp, fully programmable

**Best For:** Developers wanting an Emacs-like editor written entirely in Common Lisp that can be embedded or customized.

**ocicl recipes:** [minilem](https://github.com/ocicl/minilem/blob/master/README.org)

**ocicl registry names:** `minilem`

---


## trivial-indent

**System Name:** `trivial-indent`

**Purpose:** A very simple library to allow indentation hints for SWANK.

**Why Use It:**
- **Editor Integration**: SLIME/SWANK indentation
- **Indentation Hints**: Custom indentation rules
- **Macro Indentation**: Proper macro formatting
- **Zero Dependencies**: Standalone
- **Zlib License**: Very permissive

**Best For:** Library authors wanting to provide proper indentation hints for their macros in SLIME/Emacs.

**ocicl recipes:** [trivial-indent](https://github.com/ocicl/trivial-indent/blob/main/README.org)

**ocicl registry names:** `trivial-indent`

---


## autoload

**System Names:** `autoload`, `autoload-doc`

**Purpose:** A library for autoloading similar to Emacs autoload.

**Why Use It:**
- **Emacs-style Autoload**: Loads ASDF systems on demand, like Emacs autoload
- **Smaller Deployments**: Optional parts of a large system can be left unloaded, cutting deployment size and compile time
- **Loaddefs Generation**: ASDF integration can automatically generate loaddefs
- **Origin**: Factored out of PAX

**Best For:** Large systems with optional parts that should load only when used.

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


## projectured

**System Names:** `projectured.document`, `projectured.editor`, `projectured.executable`, `projectured.projection`, `projectured.sdl`, `projectured.sdl.test`, `projectured.swank`, `projectured.test`

**Purpose:** A generic purpose projectional editor.

**Why Use It:**
- **Projectional Editor**: General purpose projectional editor for presenting and editing arbitrary domains such as word processing, spreadsheets, programming languages and graphs
- **Domain Data Structures**: Edited data is kept in natural, domain-specific data structures rather than a flat string of characters
- **Multiple Projections**: The same data can have several simultaneous notations, textual or graphical, potentially all editable

**Best For:** Best for studying the original Common Lisp implementation of a projectional editor.

**Note:** Archived and no longer maintained; this is the original implementation kept for historical reference.

**Upstream:** [Project source](https://github.com/projectured/projectured)

**ocicl recipes:** [projectured](https://github.com/ocicl/projectured/blob/master/README.org)

---


## trivial-ed-functions

**System Name:** `trivial-ed-functions`

**Purpose:** A compatibility layer for ed hook extensions of various Common Lisp implementations.

**Why Use It:**
- **ED Hook Compatibility**: Compatibility layer for the `ED` hook extensions of various implementations
- **Hook List**: `*ed-functions*` holds functions called in order by `cl:ed` until one returns non-nil
- **Feature Flag**: `:ed-functions` is in `*features*` if the implementation supports it

**Best For:** Customizing what `cl:ed` does in a portable way.

**Upstream:** [Project source](https://github.com/yitzchak/trivial-ed-functions)

**ocicl recipes:** [trivial-ed-functions](https://github.com/ocicl/trivial-ed-functions/blob/master/README.org)

**ocicl registry names:** `trivial-ed-functions`

---
