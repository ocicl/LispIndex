# System: Desktop

9 libraries

---

## clip

**System Name:** `clip`

**Purpose:** Cross-platform clipboard library.

**Why Use It:**
- **Clipboard Access**: Read and write system clipboard
- **Cross-Platform**: Works across operating systems
- **Simple API**: Easy clipboard operations

**Best For:** Applications needing clipboard integration.

**Note:** Repository moved to Codeberg.

**ocicl recipes:** [clip](https://github.com/ocicl/clip/blob/master/README.org)

**ocicl registry names:** `clip`

---


## trivial-clipboard

**System Name:** `trivial-clipboard`

**Purpose:** Simple system clipboard access for reading and writing text.

**Why Use It:**
- **Simple API**: (text) to get, (text "string") to set clipboard
- **Cross-Platform**: Works on multiple operating systems
- **Minimal Dependencies**: CFFI only on Windows

**Best For:** Clipboard integration, copy/paste functionality, UI applications.

**Note:** Uses CFFI on Windows.

**ocicl recipes:** [trivial-clipboard](https://github.com/ocicl/trivial-clipboard/blob/master/README.org)

**ocicl registry names:** `trivial-clipboard`

---


## cari3s

**System Name:** `cari3s`

**Purpose:** Generator for the i3 status bar.

**Why Use It:**
- **Multiple Generators**: Built-in generators for battery, CPU, memory, network, disk, weather
- **Extensible**: Easy to create custom status generators
- **i3bar Protocol**: Native support for i3bar JSON protocol
- **Event Handling**: Responds to i3bar click events
- **Customizable**: Full control over formatting and display

**Best For:** i3 window manager users, custom status bar creation, system monitoring displays.

**Note:** zlib License. Repository migrated to Codeberg. Includes executable entry point.

**ocicl recipes:** [cari3s](https://github.com/ocicl/cari3s/blob/master/README.org)

**ocicl registry names:** `cari3s`

---


## clfswm

**System Name:** `clfswm`

**Purpose:** 100% Common Lisp fullscreen tiling window manager for X11.

**Why Use It:**
- **Dynamic Frames**: Create/delete frames on-the-fly with tree-based navigation
- **Multiple Views**: Windows can appear in multiple frames simultaneously
- **Keyboard/Mouse**: Dual-mode operation with minimal and extended key bindings

**Best For:** X11 window management, tiling WM workflows, Lisp-based desktop environments.

**Note:** No explicit license in README. Based on TinyWM and StumpWM.

**ocicl recipes:** [clfswm](https://github.com/ocicl/clfswm/blob/master/README.org)

**ocicl registry names:** `clfswm`

---


## cl-growl

**System Name:** `cl-growl`

**Purpose:** Common Lisp client library for Growl notification system.

**Why Use It:**
- **Cross-Platform**: Works on Mac, Windows, Linux
- **GNTP Protocol**: Native Growl Network Transport Protocol
- **Rich Notifications**: Icons, priorities, callbacks
- **Encryption**: Optional encryption and checksums

**Best For:** Desktop notifications, system alerts, user notifications.

**Note:** Supports registration and notification of multiple message types.

**ocicl recipes:** [cl-growl](https://github.com/ocicl/cl-growl/blob/master/README.org)

**ocicl registry names:** `cl-growl`

---


## cl-xdg

**System Name:** `cl-xdg`

**Purpose:** Access freedesktop.org desktop entry files on Linux/Unix.

**Why Use It:**
- **Desktop Integration**: Parse and query .desktop files
- **XDG Standards**: Implements freedesktop.org specifications
- **Locale Support**: Retrieve localized strings based on LC_MESSAGES
- **Multiple Types**: String, string list, boolean, and number keys
- **File Discovery**: Find desktop files by ID across XDG data directories

**Best For:** Linux desktop integration, application launchers, file associations, menu systems.

**Note:** Essential for desktop application integration on Linux/Unix systems following XDG standards.

**ocicl recipes:** [cl-xdg](https://github.com/ocicl/cl-xdg/blob/master/README.org)

**ocicl registry names:** `cl-xdg`

---


## open-with

**System Name:** `open-with`

**Purpose:** Open a file in a suitable external program.

**Why Use It:**
- **File Opening**: Launch files with appropriate applications
- **Platform Support**: Cross-platform file opening
- **UIOP Integration**: Uses UIOP for portability
- **External Programs**: Find and launch system applications
- **MIME Type Support**: Determine appropriate programs by file type
- **Documentation**: Uses documentation-utils
- **Platform Detection**: Uses trivial-features for platform-specific behavior

**Best For:** Opening files with system-default or appropriate external applications from Common Lisp programs.

**ocicl recipes:** [open-with](https://github.com/ocicl/open-with/blob/master/README.org)

**ocicl registry names:** `open-with`

---


## stumpwm

**System Name:** `stumpwm`

**Purpose:** The Stump Window Manager.

**Why Use It:**
- **Lisp Window Manager**: Window manager written entirely in Common Lisp
- **Keyboard Driven**: Relies entirely on the keyboard, with no buttons, icons, title bars or tool bars
- **Customizable**: Designed to be highly customizable and hackable
- **Broad Scope**: Described as the Emacs of window managers, not minimalist or narrow in scope

**Best For:** Lisp users who want a keyboard-driven, hackable window manager.

**Upstream:** [Project source](https://github.com/stumpwm/stumpwm)

**ocicl recipes:** [stumpwm](https://github.com/ocicl/stumpwm/blob/master/README.org)

**ocicl registry names:** `stumpwm`

---


## stumpwm-dynamic-float

**System Name:** `stumpwm-dynamic-float`

**Purpose:** An extension to StumpWM providing floating windows with dynamic tiling.

**Upstream:** [Project source](https://github.com/jcguu95/stumpwm-dynamic-float)

**ocicl recipes:** [stumpwm-dynamic-float](https://github.com/ocicl/stumpwm-dynamic-float/blob/master/README.org)

**ocicl registry names:** `stumpwm-dynamic-float`

---
