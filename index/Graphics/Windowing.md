# Graphics: Windowing

12 libraries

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


## glfw

**System Name:** `org.shirakumo.fraf.glfw`

**Purpose:** Up-to-date GLFW bindings for OpenGL/Vulkan window and context management.

**Why Use It:**
- **Modern GLFW**: Latest GLFW sources
- **Precompiled Binaries**: Ships with binaries
- **Lispified API**: Full coverage with convenient wrappers
- **Documented**: Actually has documentation
- **OpenGL & Vulkan**: Support for both graphics APIs
- **Event Handling**: Key, mouse, window events
- **Monitors**: Query available monitors and video modes
- **Game Loop**: with-game-loop macro for quick tests
- **Low-level Access**: Raw CFFI API also available

**Best For:** Modern OpenGL/Vulkan applications, game windows, graphics contexts.

**Note:** By Shinmera. Superior to cl-glfw, cl-glfw3, bodge-glfw.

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
- **GL 3.x**: Support for modern OpenGL contexts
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


## cl-wayland

**System Name:** `cl-wayland`

**Purpose:** CFFI bindings to libwayland for Wayland compositor protocol.

**Why Use It:**
- **Wayland Support**: Build Wayland compositors in Lisp
- **Server Protocol**: Full wayland-server bindings
- **XDG Shell**: Modern desktop shell protocol support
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

**Upstream:** [Project source](https://github.com/cbaggers/cepl.glop)

**ocicl recipes:** [cepl.glop](https://github.com/ocicl/cepl.glop/blob/master/README.org)

---


## cepl.sdl2

**System Name:** `cepl.sdl2`

**Purpose:** SDL2 backend for CEPL window management.

**Upstream:** [Project source](https://github.com/cbaggers/cepl.sdl2)

**ocicl recipes:** [cepl.sdl2](https://github.com/ocicl/cepl.sdl2/blob/master/README.org)

---


## stumpwm

**System Name:** `stumpwm`

**Purpose:** The Stump Window Manager.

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


## ulubis-drm-gbm

**System Name:** `ulubis-drm-gbm`

**Purpose:** DRM/GBM backend for Ulubis.

**Upstream:** [Project source](https://github.com/malcolmstill/ulubis-drm-gbm)

**ocicl recipes:** [ulubis-drm-gbm](https://github.com/ocicl/ulubis-drm-gbm/blob/master/README.org)

---


## wayflan

**System Names:** `wayflan`, `wayflan-client`

**Purpose:** From-scratch Wayland client implementation.

**Upstream:** [Project source](https://git.sr.ht/~shunter/wayflan)

**ocicl recipes:** [wayflan](https://github.com/ocicl/wayflan/blob/master/README.org)

**ocicl registry names:** `wayflan`, `wayflan-client`

---
