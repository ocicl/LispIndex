# Terminal: Input

4 libraries

---

## cl-readline

**System Name:** `cl-readline`

**Purpose:** Bindings to GNU Readline library.

**Why Use It:**
- **Line Editing**: Emacs and vi editing modes for input
- **History**: Command history management
- **Completion**: Tab completion support
- **Lispy Interface**: Reduces pain of using GNU Readline
- **Cross-Platform**: Works on Linux, macOS (Homebrew), Windows (msys2)

**Best For:** Interactive command-line applications requiring line editing.

**Note:** GPL 3 licensed.

**ocicl recipes:** [cl-readline](https://github.com/ocicl/cl-readline/blob/master/README.org)

**ocicl registry names:** `cl-readline`

---


## clinenoise

**System Name:** `clinenoise`

**Purpose:** Linenoise line editing library bindings for Common Lisp.

**Why Use It:**
- **Line Editing**: Readline-like functionality
- **Lightweight**: Minimal alternative to readline
- **History**: Command history support
- **Cross-Platform**: Works across platforms

**Best For:** REPL applications, command-line tools, interactive programs.

**Note:** Bindings to linenoise library for line editing.

**ocicl recipes:** [clinenoise](https://github.com/ocicl/clinenoise/blob/master/README.org)

**ocicl registry names:** `clinenoise`

---


## prompt-for

**System Name:** `prompt-for`

**Purpose:** Type safe user input.

**Why Use It:**
- **Type-Safe Input**: `prompt-for` re-prompts until user input matches the requested type, such as `integer`
- **Predicate Checks**: If the first argument is a function, it validates input with that function
- **Any Lisp Type**: Supports any Lisp types and interacts through `query-io`
- **Secret Input**: Secret input is supported on SBCL with a Unix OS only

**Best For:** Best for command-line Lisp programs that need validated interactive user input.

**Upstream:** [Project source](https://github.com/hyotang666/prompt-for)

**ocicl recipes:** [prompt-for](https://github.com/ocicl/prompt-for/blob/master/README.org)

**ocicl registry names:** `prompt-for`

---


## prompter

**System Name:** `prompter`

**Purpose:** Live-narrowing, fuzzy-matching, extensible prompt framework.

**Why Use It:**
- **Backend Only**: Heavily inspired by Emacs' minibuffer and Helm, and deals only with the backend, not display
- **Prompts And Sources**: A prompt holds one or more sources, each populated by suggestions
- **Marks And Actions**: Sources support marks and actions on return, on marks change and on current-suggestion change

**Best For:** Best for building Helm-style interactive selection interfaces on top of your own display layer.

**Upstream:** [Project source](https://github.com/atlas-engineer/prompter)

**ocicl recipes:** [prompter](https://github.com/ocicl/prompter/blob/master/README.org)

**ocicl registry names:** `prompter`

---
