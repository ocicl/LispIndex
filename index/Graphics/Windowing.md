# Graphics: Windowing

15 libraries

---

## cl-glfw3

**System Name:** `cl-glfw3`

**Purpose:** Bindings for GLFW 3.x (windowing and OpenGL context library).

**Why Use It:**
- **GLFW 3.x**: Create windows and OpenGL contexts
- **Enhanced Bindings**: Conveniences beyond raw GLFW
- **Examples**: Includes OpenGL examples
- **Cross-Platform**: Works on OSX, Linux, Windows

**Best For:** OpenGL applications requiring window management and input handling.

**Note:** Requires GLFW 3.x and libffi.

**ocicl recipes:** [cl-glfw3](https://github.com/ocicl/cl-glfw3/blob/master/README.org)

**ocicl registry names:** `cl-glfw3`

---


## clx

**System Name:** `clx`

**Purpose:** X11 client library for Common Lisp.

**Why Use It:**
- **X11 Integration**: Create X11 GUI applications
- **Extensions**: SHAPE, XFREE86-VIDMODE, RENDER extension support
- **SSH Forwarding**: X authority support with SSH
- **Manual**: Documentation in texinfo format
- **Broad Support**: Works on CCL, CLISP, CMUCL, ECL, SBCL
- **Demos**: Includes demo applications

**Best For:** X11 window system GUI applications on Unix/Linux.

**Note:** Allegro CL users should use Franz's fork.

**ocicl recipes:** [clx](https://github.com/ocicl/clx/blob/master/README.org)

**ocicl registry names:** `clx`

---


## glfw

**System Name:** `org.shirakumo.fraf.glfw`

**Purpose:** Up-to-date GLFW bindings for OpenGL/Vulkan window and context management.

**Why Use It:**
- **Current GLFW**: Latest GLFW sources
- **Precompiled Binaries**: Ships with binaries
- **Lispified API**: Full coverage with convenient wrappers
- **Documented**: Actually has documentation
- **OpenGL & Vulkan**: Support for both graphics APIs
- **Event Handling**: Key, mouse, window events
- **Monitors**: Query available monitors and video modes
- **Game Loop**: with-game-loop macro for quick tests
- **Low-level Access**: Raw CFFI API also available

**Best For:** OpenGL/Vulkan applications, game windows, graphics contexts.

**Note:** By Shinmera. Alternative to cl-glfw, cl-glfw3, bodge-glfw.

**ocicl recipes:** [glfw](https://github.com/ocicl/glfw/blob/master/README.org)

**Additional ASDF systems:** `glfw`

**ocicl registry names:** `glfw`

---


## glop

**System Name:** `glop`

**Purpose:** Simple OpenGL window and context manipulation with input handling.

**Why Use It:**
- **Direct FFI**: No third-party C libraries needed
- **Window Management**: Create, destroy, fullscreen windows
- **Input Handling**: Mouse and keyboard events
- **Multiple Contexts**: Support for multiple OpenGL contexts
- **Event Dispatch**: on-key, on-button, on-mouse-motion, on-resize
- **Cross-Platform**: Win32, X11, OSX (experimental)
- **GL 3.x**: Support for GL 3.x contexts
- **Custom Events**: Can bypass glop's event system

**Best For:** OpenGL window creation, game loops, simple graphics applications.

**Note:** OSX support experimental. Works with SBCL, CCL, CLISP, ECL.

**ocicl recipes:** [glop](https://github.com/ocicl/glop/blob/master/README.org)

**ocicl registry names:** `glop`

---


## cl-glfw

**System Name:** `cl-glfw`

**Purpose:** Common Lisp bindings for GLFW windowing library.

**Why Use It:**
- **OpenGL Windows**: Create windows and OpenGL contexts
- **Input Handling**: Keyboard, mouse, and joystick input
- **Cross-Platform**: Works on Windows, macOS, Linux

**Best For:** OpenGL applications, game development, graphics programming.

**Note:** Public Domain by William Robinson.

**ocicl recipes:** [cl-glfw](https://github.com/ocicl/cl-glfw/blob/master/README.org)

**Additional ASDF systems:** `cl-glfw-opengl-core`

**ocicl registry names:** `cl-glfw`, `cl-glfw-opengl-core`

---


## cl-drm

**System Name:** `cl-drm`

**Purpose:** Common Lisp wrapper for LibDRM (Direct Rendering Manager).

**Why Use It:**
- **Mode Setting**: Direct access to DRM mode setting API
- **Linux Graphics**: Low-level Linux graphics interface
- **No X Required**: Graphics without X Window System
- **Display Control**: Direct display hardware access

**Best For:** Wayland compositors, embedded graphics, custom display managers.

**Note:** Developed for ulubis Wayland compositor. Linux only.

**ocicl recipes:** [cl-drm](https://github.com/ocicl/cl-drm/blob/master/README.org)

**ocicl registry names:** `cl-drm`

---


## cl-gbm

**System Name:** `cl-gbm`

**Purpose:** Common Lisp wrapper for LibGBM (Generic Buffer Manager).

**Why Use It:**
- **Buffer Management**: Linux GBM for GPU buffers
- **EGL Integration**: Works with EGL and DRM
- **OpenGL Buffers**: Allocate buffers for OpenGL rendering
- **Wayland Support**: Developed in support of the ulubis Wayland compositor

**Best For:** Wayland compositors, OpenGL on Linux, direct rendering.

**Note:** Developed for ulubis Wayland compositor. Linux only.

**ocicl recipes:** [cl-gbm](https://github.com/ocicl/cl-gbm/blob/master/README.org)

**ocicl registry names:** `cl-gbm`

---


## cl-wayland

**System Name:** `cl-wayland`

**Purpose:** CFFI bindings to libwayland for Wayland compositor protocol.

**Why Use It:**
- **Wayland Support**: Build Wayland compositors in Lisp
- **Server Protocol**: Full wayland-server bindings
- **XDG Shell**: Desktop shell protocol support
- **Direct Control**: Low-level Wayland access

**Best For:** Wayland compositors, window managers, display servers.

**Note:** BSD 3-Clause license. Requires libwayland. For advanced Wayland development.

**ocicl recipes:** [cl-wayland](https://github.com/ocicl/cl-wayland/blob/master/README.org)

**ocicl registry names:** `cl-wayland`

---


## cepl.drm-gbm

**System Name:** `cepl.drm-gbm`

**Purpose:** CEPL backend targetting Linux DRM/GBM.

**Upstream:** [Project source](https://github.com/malcolmstill/cepl.drm-gbm)

**ocicl recipes:** [cepl.drm-gbm](https://github.com/ocicl/cepl.drm-gbm/blob/master/README.org)

---


## cepl.glop

**System Name:** `cepl.glop`

**Purpose:** Glop backend for CEPL window management.

**Why Use It:**
- **CEPL Host**: Lets GLOP act as a host for CEPL
- **Host Role**: Hosts create the GL context, interact with the window manager and handle input sources

**Best For:** Running CEPL with GLOP for window and context creation.

**Upstream:** [Project source](https://github.com/cbaggers/cepl.glop)

**ocicl recipes:** [cepl.glop](https://github.com/ocicl/cepl.glop/blob/master/README.org)

---


## cepl.sdl2

**System Name:** `cepl.sdl2`

**Purpose:** SDL2 backend for CEPL window management.

**Upstream:** [Project source](https://github.com/cbaggers/cepl.sdl2)

**ocicl recipes:** [cepl.sdl2](https://github.com/ocicl/cepl.sdl2/blob/master/README.org)

---


## clx-xembed

**System Name:** `xembed`

**Purpose:** Cl(x) xembed protocol implementation.

**Upstream:** [Project source](https://github.com/laynor/clx-xembed)

**ocicl recipes:** [clx-xembed](https://github.com/ocicl/clx-xembed/blob/master/README.org)

**ocicl registry names:** `xembed`

---


## clx-xkeyboard

**System Name:** `xkeyboard`

**Purpose:** X11 XKeyboard extension for common lisp x client (clx).

**Why Use It:**
- **XKB Extension**: Implements a small part of the XKeyboard extension for CLX, per the XKB protocol spec
- **StumpWM Layouts**: Includes a script to store keyboard layout per window in StumpWM via `enable-per-window-layout`

**Best For:** CLX and StumpWM users who need XKeyboard access, such as per-window keyboard layouts.

**Upstream:** [Project source](https://github.com/filonenko-mikhail/clx-xkeyboard)

**ocicl recipes:** [clx-xkeyboard](https://github.com/ocicl/clx-xkeyboard/blob/master/README.org)

**ocicl registry names:** `xkeyboard`

---


## ulubis-drm-gbm

**System Name:** `ulubis-drm-gbm`

**Purpose:** DRM/GBM backend for Ulubis.

**Why Use It:**
- **Ulubis Backend**: Backend for the ulubis window compositor
- **Runs Without X**: Lets ulubis run without an X server
- **Build Scripts**: Scripts in ulubis's `build` directory download it automatically

**Best For:** Best for running the ulubis compositor directly on DRM/GBM without X.

**Note:** Requires cffi, osicat, cepl.drm-gbm and cl-libinput.

**Upstream:** [Project source](https://github.com/malcolmstill/ulubis-drm-gbm)

**ocicl recipes:** [ulubis-drm-gbm](https://github.com/ocicl/ulubis-drm-gbm/blob/master/README.org)

---


## wayflan

**System Names:** `wayflan`, `wayflan-client`

**Purpose:** From-scratch Wayland client implementation.

**Why Use It:**
- **Wayland Protocol**: Re-implementation of the Wayland protocol from scratch, not a libwayland binding
- **Lispier Interface**: Avoids per-proxy manual memory allocation and toplevel-only C callbacks
- **libwayland Compatibility**: Mimics libwayland behavior where the Wayland spec is silent
- **Protocol XML**: Parses Wayland protocol XML documents and exchanges messages with other processes

**Best For:** Best for writing Wayland clients in Common Lisp without libwayland.

**Note:** It is neither a compositor nor a GUI toolkit.

**Upstream:** [Project source](https://git.sr.ht/~shunter/wayflan)

**ocicl recipes:** [wayflan](https://github.com/ocicl/wayflan/blob/master/README.org)

**ocicl registry names:** `wayflan`, `wayflan-client`

---
