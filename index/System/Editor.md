# System: Editor

5 libraries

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


## lem-20250810-bbe1ed3b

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
