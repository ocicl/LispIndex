# Graphics: GUI

31 libraries

---

## alloy

**System Name:** `alloy`

**Purpose:** UI toolkit and component system (part of Shinmera ecosystem).

**Why Use It:**
- **Retained Mode UI**: High-level UI component system
- **Backend Agnostic**: Abstract UI definition separate from rendering
- **Layout System**: Powerful constraint-based layout engine
- **Event Handling**: Comprehensive input and event handling
- **Game UI**: Designed for game development but usable elsewhere

**Best For:** Game development UI and applications requiring custom UI toolkits with flexible rendering backends.

**ocicl recipes:** [alloy](https://github.com/ocicl/alloy/blob/master/README.org)

**Additional ASDF systems:** `alloy-markless`, `alloy-windowing`, `alloy-animation`, `alloy-simple-presentations`, `alloy-simple`, `alloy-opengl-fond`, `alloy-opengl-msdf`, `alloy-opengl-png`, `alloy-opengl`, `alloy-constraint`, `alloy-examples`

**ocicl registry names:** `alloy`, `alloy-animation`, `alloy-constraint`, `alloy-examples`, `alloy-markless`, `alloy-opengl`, `alloy-opengl-fond`, `alloy-opengl-msdf`, `alloy-opengl-png`, `alloy-simple`, `alloy-simple-presentations`, `alloy-windowing`

---


## webview

**System Name:** `webview`

**Purpose:** Common Lisp bindings to webview for creating GUI windows with web content.

**Why Use It:**
- **Lightweight GUI**: Create GUI applications using HTML/CSS/JavaScript
- **Native Webview**: Uses platform's native webview (WebKit on macOS/Linux, Edge on Windows)
- **Simple API**: Minimal interface for creating and managing webview windows
- **Cross-Platform**: Works across major desktop platforms
- **No Browser Bundle**: Uses system webview, keeping application size small

**Best For:** Creating desktop applications with web-based UIs without embedding a full browser.

**Note:** Requires CFFI. Uses system webview for native integration.

**ocicl recipes:** [webview](https://github.com/ocicl/webview/blob/master/README.org)

**ocicl registry names:** `webview`

---


## cl-cffi-gtk

**System Name:** `cl-cffi-gtk`

**Purpose:** Comprehensive CFFI-based Lisp binding to GTK+ 3 for creating graphical user interfaces.

**Why Use It:**
- **Complete GTK+ 3 Binding**: Fairly complete binding based on cl-gtk2 by Kalyanov Dmitry
- **Well Documented**: Modified C documentation included in Lisp files with API docs online
- **Examples and Tutorial**: Includes gtk-demo and tutorial examples for learning
- **LGPL/LLGPL Licensed**: Clarified LGPL terms for Lisp programs
- **Multiple Implementations**: Tested on SBCL, CCL, and CLISP on Linux

**Best For:** Cross-platform GUI applications on Linux, desktop application development, porting GTK+ applications to Lisp, and projects requiring mature GTK+ 3 bindings.

**Note:** Requires GTK+ 3.4+ and GLIB 2.32+. Online docs at crategus.com/books/cl-cffi-gtk/. Tutorial at crategus.com/books/cl-gtk/gtk-tutorial.html. Windows 7 support has window movement freeze bug. Check GitHub wiki for development news.

**ocicl recipes:** [cl-cffi-gtk](https://github.com/ocicl/cl-cffi-gtk/blob/master/README.org)

**ocicl registry names:** `cl-cffi-gtk`

---


## cl-cffi-gtk3

**System Name:** `cl-cffi-gtk3`

**Purpose:** CFFI-based Common Lisp bindings to GTK+ 3 for creating graphical user interfaces.

**Why Use It:**
- **Comprehensive**: Full GTK 3 API coverage including widgets, containers, dialogs, and theming
- **Well-integrated**: Works seamlessly with cl-cffi-glib, cl-cffi-cairo, and cl-cffi-pango
- **Documented**: Extensive API documentation available at crategus.com/books/cl-cffi-gtk3

**Best For:** Building cross-platform desktop applications with modern GTK 3 UI components, forms, menus, and custom widgets.

**Note:** MIT license. Developed on SBCL/Ubuntu, runs on Windows. Separated from cl-cffi-gtk for independent GTK 3 support.

**ocicl recipes:** [cl-cffi-gtk3](https://github.com/ocicl/cl-cffi-gtk3/blob/master/README.org)

**ocicl registry names:** `cl-cffi-gtk3`

---


## cl-gtk4

**System Name:** `cl-gtk4`

**Purpose:** Common Lisp bindings for GTK 4 GUI toolkit.

**Why Use It:**
- **Modern GTK**: Use latest GTK 4 features
- **Native GUIs**: Create native-looking applications
- **Cross-Platform**: Works on Linux, Windows, macOS

**Best For:** Desktop application development, GUI programming, GNOME applications.

**Note:** GTK 4 bindings via GObject Introspection.

**ocicl recipes:** [cl-gtk4](https://github.com/ocicl/cl-gtk4/blob/master/README.org)

**Additional ASDF systems:** `cl-gdk4`, `cl-gtk4.adw`, `cl-gtk4.sourceview`, `cl-gtk4.webkit`

---


## cl-liballegro-nuklear

**System Name:** `cl-liballegro-nuklear`

**Purpose:** CFFI wrapper for Nuklear immediate-mode GUI library with Allegro backend.

**Why Use It:**
- **Immediate Mode GUI**: Minimal IM GUI toolkit for game development
- **Allegro Integration**: Works seamlessly with cl-liballegro
- **Auto-Build**: Automatically builds native library on load
- **Declarative Interface**: High-level declarative API via defwindow macro
- **Cross-Platform**: Tested on Windows, macOS, Linux, FreeBSD
- **Multiple Lisps**: Works on SBCL, CCL, ECL, ACL, LispWorks

**Best For:** Game development, interactive applications requiring lightweight GUI with Allegro graphics.

**ocicl recipes:** [cl-liballegro-nuklear](https://github.com/ocicl/cl-liballegro-nuklear/blob/master/README.org)

**ocicl registry names:** `cl-liballegro-nuklear`

---


## cl-xul

**System Name:** `cl-xul`

**Purpose:** Create Mozilla XUL user interfaces from Common Lisp.

**Why Use It:**
- **Component Architecture**: Widget-based GUI with standard components
- **WebSocket Communication**: Real-time client-server communication via clws
- **Automatic Updates**: View updates automatically on state changes
- **Lisp-Based UI**: Define interfaces directly in Lisp, no external XML
- **Rich Widgets**: Standard XUL widget support with server-side logic

**Best For:** Desktop applications with web technology, cross-platform GUIs, rapid UI development.

**Note:** Linux/SBCL only (IOlib limitation). Requires XULRunner. Similar to Phobos framework.

**ocicl recipes:** [cl-xul](https://github.com/ocicl/cl-xul/blob/master/README.org)

**ocicl registry names:** `cl-xul`

---


## cl-tk

**System Name:** `cl-tk`

**Purpose:** Minimal bridge to Tcl/Tk for GUI programming.

**Why Use It:**
- **Tcl/Tk GUI**: Access Tcl/Tk windowing toolkit
- **Minimal Bridge**: Lightweight interface
- **CFFI/FFI**: Foreign function interface support
- **Cross-platform**: Tk's portability

**Best For:** Quick GUIs, prototyping, simple windowed applications, Tk integration.

**Note:** BSD License. Minimal but functional Tk bridge. Supports CFFI and Allegro.

**ocicl recipes:** [cl-tk](https://github.com/ocicl/cl-tk/blob/master/README.org)

**ocicl registry names:** `cl-tk`

---


## libui

**System Name:** `libui`

**Purpose:** CFFI bindings to libui cross-platform GUI library.

**Why Use It:**
- **Cross-Platform GUI**: Native-looking GUIs on Windows, macOS, Linux
- **Lightweight**: Simple, lightweight UI toolkit
- **Native Controls**: Uses native OS controls for authentic look
- **CFFI Bindings**: Direct access to libui C library

**Best For:** Simple cross-platform GUIs, native-looking interfaces, lightweight UI needs.

**Note:** Bindings to libui C library.

---


## ltk

**System Name:** `ltk`

**Purpose:** Lisp bindings for the Tk GUI toolkit.

**Why Use It:**
- **Cross-Platform GUI**: Works on Windows, macOS, Linux
- **Mature Toolkit**: Tk is stable and well-documented
- **Simple API**: Easy to create basic GUIs
- **Widget Library**: Complete set of standard GUI widgets

**Best For:** Quick GUI prototypes, simple desktop applications, educational projects.

**Note:** By Peter Herth. LGPL license.

**ocicl recipes:** [ltk](https://github.com/ocicl/ltk/blob/master/README.org)

**ocicl registry names:** `ltk`

---


## ltk-remote

**System Name:** `ltk-remote`

**Purpose:** Remote Lisp bindings for Tk toolkit - allows remote GUI connections.

**Why Use It:**
- **Remote GUI**: Create GUIs on remote machines
- **Network Support**: Built-in networking capabilities
- **Extends Ltk**: Based on ltk library

**Best For:** Remote applications, networked GUIs, distributed systems.

**Note:** Part of ltk project. By Peter Herth. LGPL license.

---


## mcclim

**System Name:** `mcclim`

**Purpose:** Free implementation of the Common Lisp Interface Manager (CLIM) specification.

**Why Use It:**
- **CLIM Implementation**: Complete implementation of CLIM 2 specification
- **Cross-Platform GUI**: Build portable graphical applications
- **Rich Widgets**: Extensive set of UI components and gadgets
- **Presentation System**: Powerful command and presentation framework
- **Multiple Backends**: Support for various graphics backends

**Best For:** Building sophisticated cross-platform GUI applications in Common Lisp.

**Note:** Licensed under LGPL. Large collaborative project with many contributors.

**ocicl recipes:** [McCLIM](https://github.com/ocicl/McCLIM/blob/master/README.org)

**Additional ASDF systems:** `clim-lisp`

**ocicl registry names:** `clim-lisp`, `mcclim`

---


## mcclim-clim-examples

**System Name:** `clim-examples`

**Purpose:** Example applications demonstrating McCLIM capabilities.

**Why Use It:**
- **Learning Resource**: Learn CLIM programming
- **Code Examples**: Practical CLIM usage patterns
- **Demo Browser**: Interactive example browser
- **Feature Showcase**: Demonstrates CLIM features

**Best For:** Learning CLIM, example code, McCLIM exploration.

**Note:** Part of McCLIM distribution.

---


## mcclim-desktop

**System Name:** `clim-desktop`

**Purpose:** Desktop environment features for McCLIM applications.

**Why Use It:**
- **Desktop Integration**: Integrate with desktop environment
- **Window Management**: Advanced window features
- **System Integration**: Desktop notification and features
- **McCLIM Extension**: Extends McCLIM capabilities

**Best For:** Desktop applications, system integration, window management.

**Note:** Part of McCLIM Extensions.

---


## mcclim-franz-inc-compatibility

**System Name:** `mcclim-franz`

**Purpose:** Franz Inc. CLIM compatibility layer for McCLIM.

**Why Use It:**
- **Franz Compatibility**: Run Franz CLIM applications
- **Legacy Support**: Support older CLIM code
- **Migration Aid**: Easier migration from Franz CLIM
- **API Bridge**: Compatible API extensions

**Best For:** Legacy application support, Franz CLIM migration, compatibility.

**Note:** Part of McCLIM Extensions.

---


## mcclim-freetype

**System Name:** `mcclim-freetype`

**Purpose:** FreeType font rendering backend for McCLIM.

**Why Use It:**
- **Font Rendering**: High-quality font rendering
- **FreeType Integration**: Use FreeType library
- **Typography**: Advanced text rendering
- **Multiple Formats**: Support various font formats

**Best For:** Professional typography, font rendering, text-heavy applications.

**Note:** Part of McCLIM Extensions.

---


## mcclim-layouts

**System Name:** `mcclim-layouts`

**Purpose:** Additional layout managers for McCLIM applications.

**Why Use It:**
- **Layout Options**: More layout management choices
- **UI Organization**: Better widget arrangement
- **Flexible Layouts**: Advanced layout algorithms
- **McCLIM Extension**: Extends layout capabilities

**Best For:** Complex UI layouts, advanced widget arrangement, UI design.

**Note:** Part of McCLIM Extensions.

---


## mcclim-looks

**System Name:** `mcclim-looks`

**Purpose:** Look-and-feel themes for McCLIM applications.

**Why Use It:**
- **Visual Themes**: Customize application appearance
- **Look-and-Feel**: Different visual styles
- **UI Aesthetics**: Improve application visuals
- **Customization**: Theme system for McCLIM

**Best For:** UI customization, visual theming, application branding.

**Note:** Part of McCLIM Extensions.

---


## mcclim-pdf-backend

**System Name:** `clim-pdf`

**Purpose:** PDF output backend for McCLIM applications.

**Why Use It:**
- **PDF Export**: Render CLIM output to PDF
- **Document Generation**: Create PDF documents
- **Print Support**: Professional printing
- **Vector Graphics**: High-quality PDF output

**Best For:** Document generation, PDF export, printing applications.

**Note:** Part of McCLIM Backends.

---


## mcclim-render

**System Name:** `mcclim-render`

**Purpose:** Advanced rendering engine for McCLIM.

**Why Use It:**
- **Enhanced Rendering**: Improved graphics rendering
- **Visual Quality**: Better visual output
- **Performance**: Optimized rendering pipeline
- **Modern Graphics**: Advanced rendering features

**Best For:** Graphics-intensive applications, visual quality, rendering performance.

**Note:** Part of McCLIM Extensions.

---


## nodgui

**System Name:** `nodgui`

**Purpose:** Lisp bindings for the Tk toolkit.

**Why Use It:**
- **Tk Bindings**: Complete Tk GUI toolkit bindings
- **Cross-Platform**: Works on Windows, macOS, Linux
- **Rich Widgets**: Buttons, menus, canvas, text, treeview, etc.
- **Unicode Support**: Full Unicode text handling
- **Event Handling**: Comprehensive event system
- **Image Support**: JPEG and other image formats
- **Plotting**: TkLib plotting widgets
- **Calendar Widgets**: Additional TkLib widgets
- **Thread-Safe**: Uses bordeaux-threads

**Best For:** Cross-platform GUI applications needing a mature, feature-rich toolkit with native look and feel.

**ocicl recipes:** [nodgui](https://github.com/ocicl/nodgui/blob/master/README.org)

**ocicl registry names:** `nodgui`

---


## bodge-nuklear

**System Name:** `bodge-nuklear`

**Purpose:** Nuklear immediate mode GUI bindings for Common Lisp.

**Why Use It:**
- **Nuklear Wrapper**: Thin wrapper over the Nuklear immediate mode GUI library
- **Two Packages**: `%nk` holds all wrapped functions and `nk` has minimally lispified wrappers and utilities
- **Higher Level Options**: The README points to `bodge-ui` and `bodge-ui-window` for a lispified system built on it

**Best For:** Immediate mode GUIs through a thin Nuklear binding.

**Note:** Load with `nuklear-blob`; targets x86_64/i686 GNU/Linux, macOS or Windows.

**Upstream:** [Project source](https://github.com/borodust/bodge-nuklear)

**ocicl recipes:** [bodge-nuklear](https://github.com/ocicl/bodge-nuklear/blob/master/README.org)

---


## cl-cffi-gtk4

**System Name:** `cl-cffi-gtk4`

**Purpose:** Cl-cffi-gtk4 is a Lisp binding to the GTK4 library.

**Why Use It:**
- **GTK 4 Binding**: Lisp binding to the GTK 4 GUI library
- **GTK 3 Replacement**: Replaces the deprecated `cl-cffi-gtk3`
- **Build Info**: `gtk:cl-cffi-gtk-build-info` reports library and system versions

**Best For:** Building GTK 4 graphical applications in Common Lisp.

**Note:** Developed with SBCL on Ubuntu; also reported to run on Windows.

**Upstream:** [Project source](https://github.com/crategus/cl-cffi-gtk4)

**ocicl recipes:** [cl-cffi-gtk4](https://github.com/ocicl/cl-cffi-gtk4/blob/master/README.org)

---


## cl-gtk2

**System Name:** `cl-gtk2-gtk`

**Purpose:** Common Lisp binding for Gtk+.

**Upstream:** [Project source](https://github.com/dmitryvk/cl-gtk2)

**ocicl recipes:** [cl-gtk2](https://github.com/ocicl/cl-gtk2/blob/master/README.org)

---


## commonqt

**System Names:** `qt`, `qt-tutorial`, `qt-repl`, `qt+libs`

**Purpose:** Common Lisp bindings for Qt.

**Upstream:** [Project source](https://github.com/commonqt/commonqt)

**ocicl recipes:** [commonqt](https://github.com/ocicl/commonqt/blob/master/README.org)

---


## gtk-tagged-streams

**System Name:** `gtk-tagged-streams`

**Purpose:** Tagged streams support for GTK in Common Lisp.

**Why Use It:**
- **Output Stream**: Adds an output stream to `gtk-text-buffer`
- **Tagged Text**: `with-tag` prints tagged runs of text with your usual Lisp printing functions
- **Input Streams**: Tagged text can be opened as streams for input
- **Styled Output**: Gives control of type and color beyond a terminal

**Best For:** Lisp programs wanting styled, clickable text output in a GTK window instead of a terminal.

**Note:** Built on cl-cffi-gtk; the README mentions uncovered memory leaks in it.

**Upstream:** [Project source](https://github.com/stacksmith/gtk-tagged-streams)

**ocicl recipes:** [gtk-tagged-streams](https://github.com/ocicl/gtk-tagged-streams/blob/master/README.org)

**ocicl registry names:** `gtk-tagged-streams`

---


## interact

**System Name:** `interact`

**Purpose:** CLIM library for interaction policies and input translation.

**Upstream:** [Project source](https://codeberg.org/contrapunctus/interact)

**ocicl recipes:** [interact](https://github.com/ocicl/interact/blob/master/README.org)

---


## nuklear-blob

**System Name:** `nuklear-blob`

**Purpose:** Precompiled Nuklear GUI library binaries.

**Why Use It:**
- **Prebuilt Libraries**: ASDF system containing compiled loadable foreign libraries of Nuklear for the `bodge-nuklear` wrapper
- **Platforms**: Includes `x86_64` and `i686` builds for GNU/Linux, macOS and Windows
- **Simple Loading**: Load with `(ql:quickload :nuklear-blob)`

**Best For:** Best for projects using `bodge-nuklear` that need Nuklear binaries without compiling them.

**Upstream:** [Project source](https://github.com/borodust/nuklear-blob)

**ocicl recipes:** [nuklear-blob](https://github.com/ocicl/nuklear-blob/blob/master/README.org)

**ocicl registry names:** `nuklear-blob`

---


## nuklear-renderer-blob

**System Name:** `nuklear-renderer-blob`

**Purpose:** Precompiled Nuklear renderer binaries.

**Why Use It:**
- **Prebuilt Libraries**: ASDF system containing compiled loadable foreign libraries for the `bodge-nuklear-renderer` wrapper
- **Platforms**: Includes `x86_64` and `i686` builds for GNU/Linux, macOS and Windows
- **Simple Loading**: Load with `(ql:quickload :nuklear-renderer-blob)`

**Best For:** Best for projects using `bodge-nuklear-renderer` that need the binaries without compiling them.

**Upstream:** [Project source](https://github.com/borodust/nuklear-renderer-blob)

**ocicl recipes:** [nuklear-renderer-blob](https://github.com/ocicl/nuklear-renderer-blob/blob/master/README.org)

**ocicl registry names:** `nuklear-renderer-blob`

---


## qt-libs

**System Name:** `qt-libs`

**Purpose:** Helper system to ensure the necessary library for CommonQt/Qtools development are available and deployable.

**Why Use It:**
- **Foreign Library Setup**: Ensures the SmokeQt libraries needed by CommonQt are either found on the system or built automatically
- **Drop-In Dependency**: Depend on `:qt-libs` instead of `:qt` and it handles foreign library concerns
- **Prebuilt Binaries**: By default uses prebuilt binaries from relatively recent, but not too recent, systems
- **Path Handling**: Stores libraries in an accessible location and makes CommonQt use the proper paths when loading them

**Best For:** Projects built on CommonQt or Qtools that need SmokeQt available without manual setup.

**Upstream:** [Project source](https://github.com/Shinmera/qt-libs)

**ocicl recipes:** [qt-libs](https://github.com/ocicl/qt-libs/blob/master/README.org)

**ocicl registry names:** `qt-libs`

---


## qtools

**System Name:** `qtools`

**Purpose:** Qtools is a collection of utilities to aid development with CommonQt.

**Why Use It:**
- **CommonQt Utilities**: Collection of tools to help development with CommonQt
- **Name Mapping**: Includes mapping between Lisp and Qt names
- **Garbage Handling**: Provides tools for managing garbage collection of Qt objects
- **Widget Definition**: Supports defining widget classes from Lisp

**Best For:** Lisp developers writing Qt GUI applications through CommonQt.

**Upstream:** [Project source](https://codeberg.org/Shinmera/qtools)

**ocicl recipes:** [qtools](https://github.com/ocicl/qtools/blob/master/README.org)

---
