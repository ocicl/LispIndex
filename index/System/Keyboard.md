# System: Keyboard

3 libraries

---

## cl-xkb

**System Name:** `cl-xkb`

**Purpose:** Common Lisp wrapper for libxkbcommon keyboard library.

**Why Use It:**
- **Keyboard Handling**: Complete keyboard description and state management
- **Comprehensive API**: Keysyms, contexts, keymaps, state, compose keys
- **Modern X11**: libxkbcommon is the standard for Wayland and modern X11
- **Dead Keys**: Full compose and dead-keys support
- **Wayland Ready**: Built for modern compositors like ulubis

**Best For:** Wayland compositors, keyboard input handling, X11 applications, custom input systems.

**Note:** Requires libxkbcommon and libxkbcommon-dev. Designed for ulubis Wayland compositor.

**ocicl recipes:** [cl-xkb](https://github.com/ocicl/cl-xkb/blob/master/README.org)

**ocicl registry names:** `cl-xkb`

---


## cl-xkeysym

**System Name:** `cl-xkeysym`

**Purpose:** Convert between X11 keycodes and human-readable names.

**Why Use It:**
- **Keycode Conversion**: Translate keycodes to readable names and back
- **X11 Integration**: Essential for X11 keyboard handling
- **Simple API**: Straightforward conversion functions
- **Standard Names**: Uses standard X11 keysym names

**Best For:** X11 applications, keyboard shortcut systems, input handling, window managers.

**Note:** Minimal library focused on keycode/name conversion for X11 systems.

**ocicl recipes:** [cl-xkeysym](https://github.com/ocicl/cl-xkeysym/blob/master/README.org)

**ocicl registry names:** `cl-xkeysym`

---


## nkeymaps

**System Name:** `nkeymaps`

**Purpose:** General-purpose keymap management system inspired by Emacs.

**Why Use It:**
- **Prefix Keymaps**: Define keymaps with prefix keys (e.g., C-c prefix)
- **Multiple Keyschemes**: Switch between Emacs-style, VI-style bindings globally
- **Keycode Support**: Handle hardware keycodes and character values
- **Multiple Inheritance**: Compose keymaps from multiple parents
- **Translation Fallback**: Automatic fallback (e.g., shift-a to A)
- **Query Bindings**: List all bindings by prefix or command

**Best For:** Text editors, keyboard-driven applications, Emacs-like interfaces, Nyxt browser.

**Note:** BSD 3-Clause by Atlas Engineer LLC. Version 1.1.1. Inspired by Emacsy. Depends on alexandria, fset, trivial-package-local-nicknames, uiop, str.

**ocicl recipes:** [nkeymaps](https://github.com/ocicl/nkeymaps/blob/master/README.org)

**ocicl registry names:** `nkeymaps`

---
