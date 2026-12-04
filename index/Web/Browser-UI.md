# Web: Browser-UI

8 libraries

---

## clog

**System Name:** `clog` (Common Lisp Omnificent GUI)

**Purpose:** Web-based GUI framework using websockets for local or remote UIs.

**Why Use It:**
- **Modern GUIs**: Create graphical interfaces using web technology
- **Cross-Platform**: Works locally or remotely
- **CLOG Builder**: Full-featured IDE for CL and web development
- **GUI Builder**: Visual GUI builder included
- **Stable API**: 4+ years of API stability
- **Commercial Use**: Used in production since 2013
- **Active Development**: Regularly updated and extended
- **Pure Lisp**: 100% portable Common Lisp

**Best For:** Building modern cross-platform GUI applications without traditional GUI frameworks.

**Note:** Version 2.3 released. Used in commercial products.

**ocicl recipes:** [clog](https://github.com/ocicl/clog/blob/master/README.org)

**Additional ASDF systems:** `clog/tools`

**ocicl registry names:** `clog`, `clog_slash_tools`

---


## ceramic

**System Name:** `ceramic`

**Purpose:** Bundle Common Lisp web apps into distributable desktop applications with dedicated windows.

**Why Use It:**
- **Desktop Deployment**: Package web apps as native desktop executables
- **Embedded Server**: Bundle Lisp web server with application
- **Native Feel**: Apps run in dedicated windows like regular desktop applications
- **Cross-Platform**: Support for major desktop operating systems
- **Simple API**: Minimal changes needed to existing web apps

**Best For:** Distributing web-based tools as desktop apps, internal business applications, or when users need offline access to web UIs.

**Note:** MIT license. See documentation at ceramic.github.io. Requires understanding of both web development and desktop deployment considerations.

**ocicl recipes:** [ceramic](https://github.com/ocicl/ceramic/blob/master/README.org)

**ocicl registry names:** `ceramic`

---


## cl-electron

**System Name:** `cl-electron`

**Purpose:** Electron framework bindings for Common Lisp.

**Why Use It:**
- **Desktop Apps**: Build desktop applications with web technologies
- **Electron Integration**: Use Electron from Common Lisp
- **Cross-Platform**: Windows, macOS, Linux support
- **Web Stack**: Leverage HTML/CSS/JavaScript for UI

**Best For:** Desktop applications, GUI development, web-based UIs.

**Note:** BSD license. Requires Node.js and Electron installed.

**ocicl recipes:** [cl-electron](https://github.com/ocicl/cl-electron/blob/master/README.org)

**ocicl registry names:** `cl-electron`

---


## omglib

**System Name:** `omg`

**Purpose:** Build fully dynamic web interfaces with WebSocket-based reactive UI.

**Why Use It:**
- **Reactive WebSocket UI**: Real-time bidirectional communication
- **Image Support**: Built-in PNG, JPEG, GIF rendering via pngload, cl-jpeg, skippy
- **Widget System**: Pre-built UI components with omgwidgets
- **JSCL Integration**: Embedded JavaScript from Common Lisp transpiler
- **Clack Backend**: Uses Clack and websocket-driver-server
- **Media Type Handling**: Automatic content type detection

**Best For:** Real-time dashboards, live data visualization, reactive web apps, admin panels.

**Note:** GPLv3 by Pavel Kaygorodov. Version 0.2.0. Depends on clack, websocket-driver-server, bordeaux-threads, hunchentoot.

---


## clog-ace

**System Name:** `clog-ace`

**Purpose:** CLOG Ace Editor Plugin.

**Why Use It:**
- **Code Editor**: Integrate Ace code editor into CLOG web applications
- **CLOG Integration**: Seamless integration with Common Lisp Omnificent GUI
- **Web-Based**: Browser-based code editing capabilities
- **Tool Support**: Additional tools subsystem for enhanced functionality

**Best For:** Adding code editing capabilities to CLOG web applications.

**Note:** Licensed under BSD.

**ocicl recipes:** [clog-ace](https://github.com/ocicl/clog-ace/blob/master/README.org)

**ocicl registry names:** `clog-ace`

---


## clog-collection

**System Name:** `clog-collection`

**Purpose:** A set of CLOG Plugins.

**Why Use It:**
- **Plugin Collection**: Multiple useful CLOG extensions in one package
- **Literate Programming**: Uses literate-lisp for documentation
- **JSON Support**: Yason integration for JSON handling
- **Regular Expressions**: CL-PPCRE support for pattern matching

**Best For:** Extending CLOG applications with additional widget and utility plugins.

**Note:** Licensed under MIT. Author: Jingtao Xu.

**ocicl recipes:** [clog-collection](https://github.com/ocicl/clog-collection/blob/master/README.org)

**ocicl registry names:** `clog-collection`

---


## clog-dsp-widgets

**System Name:** `clog-dsp-widgets`

**Purpose:** DSP (Digital Signal Processing) widgets for CLOG.

**Why Use It:**
- **DSP Interface**: Web-based controls for digital signal processing
- **Incudine Integration**: Works with Incudine real-time audio synthesis
- **Reactive References**: Uses cl-refs for reactive state management
- **Real-Time Control**: Interactive widgets for audio parameter manipulation

**Best For:** Building web-based interfaces for audio DSP applications using Incudine.

**Note:** Licensed under GPL 2.0 or later. Author: Orm Finnendahl.

**ocicl recipes:** [clog-dsp-widgets](https://github.com/ocicl/clog-dsp-widgets/blob/master/README.org)

**ocicl registry names:** `clog-dsp-widgets`

---


## electron-tools

**System Name:** `electron-tools`

**Purpose:** Download, extract, and run Electron binaries.

**Why Use It:**
- **Automated Downloads**: Automatically download Electron binaries using trivial-download
- **Archive Extraction**: Extract downloaded Electron archives with trivial-extract
- **Cross-Platform**: Works on Windows, macOS, and Linux with platform-specific handling
- **File Permissions**: Uses osicat on Unix systems for setting executable permissions
- **Process Launching**: Launch Electron apps with trivial-exe
- **Desktop Apps**: Foundation for building desktop applications with Common Lisp and Electron

**Best For:** Developers building desktop applications using Common Lisp with Electron as the GUI framework (used by Ceramic).

---
