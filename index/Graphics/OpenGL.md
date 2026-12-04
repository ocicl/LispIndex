# Graphics: OpenGL

12 libraries

---

## cl-opengl

**System Name:** `cl-opengl`

**Purpose:** Common Lisp bindings to OpenGL.

**Why Use It:**
- **OpenGL Access**: Complete OpenGL API bindings
- **CFFI-based**: Uses CFFI for bindings
- **Modern OpenGL**: Supports recent OpenGL versions
- **Cross-platform**: Works on multiple platforms
- **BSD License**: Permissive licensing
- **Well-maintained**: Active development
- **Documentation**: Good API coverage

**Best For:** 3D graphics, game development, visualization.

**Note:** Standard OpenGL bindings for Common Lisp.

**ocicl recipes:** [cl-opengl](https://github.com/ocicl/cl-opengl/blob/master/README.org)

**Additional ASDF systems:** `cl-glu`, `cl-glut`

**ocicl registry names:** `cl-glu`, `cl-glut`, `cl-opengl`

---


## glkit

**System Name:** `glkit`

**Purpose:** Utility kit for OpenGL providing shaders, VAOs, and math utilities.

**Why Use It:**
- **Shader Dictionary**: Compile and manage shader programs symbolically
- **VAO Interface**: Easy Vertex Array Object management
- **Math Utilities**: Re-exports sb-cga and mathkit
- **Program-Oriented**: Shader management mimics GL workflow
- **Extensible**: Custom shader source handling
- **Multiple Layouts**: Separate, interleaved, block VBO layouts
- **Named Programs**: Symbolic program and uniform names

**Best For:** Modern OpenGL applications, shader management, VAO handling.

**Note:** Originally from sdl2kit. Part of lispgames suite.

**ocicl recipes:** [glkit](https://github.com/ocicl/glkit/blob/master/README.org)

**ocicl registry names:** `glkit`

---


## cl-egl

**System Name:** `cl-egl`

**Purpose:** Common Lisp wrapper for LibEGL (OpenGL/platform interface).

**Why Use It:**
- **OpenGL Bridge**: Interface between OpenGL and windowing systems
- **Cross-Platform**: Platform-independent OpenGL setup
- **No X Required**: Use OpenGL without X on Linux
- **ES Support**: OpenGL ES support

**Best For:** OpenGL applications, Wayland compositors, embedded OpenGL.

**Note:** Developed for ulubis Wayland compositor. Linux focused.

**ocicl recipes:** [cl-egl](https://github.com/ocicl/cl-egl/blob/master/README.org)

**ocicl registry names:** `cl-egl`

---


## cl-oju

**System Name:** `cl-oju`

**Purpose:** Common Lisp equivalents of core Clojure functions.

**Why Use It:**
- **Clojure-Style**: Familiar API for Clojure developers
- **Sequence Operations**: Rich set of sequence manipulation functions
- **Functional Programming**: Clojure-inspired functional utilities
- **Easy Transition**: Help Clojure developers work in Common Lisp

**Best For:** Functional programming with Clojure-style sequence operations.

**Note:** Licensed under MIT. Author: John Jacobsen.

**ocicl recipes:** [cl-oju](https://github.com/ocicl/cl-oju/blob/master/README.org)

**ocicl registry names:** `cl-oju`

---


## bodge-glad

**System Name:** `bodge-glad`

**Purpose:** OpenGL loader bindings for Common Lisp using GLAD.

**Upstream:** [Project source](https://github.com/borodust/bodge-glad)

**ocicl recipes:** [bodge-glad](https://github.com/ocicl/bodge-glad/blob/master/README.org)

**ocicl registry names:** `bodge-glad`

---


## bodge-glfw

**System Names:** `bodge-glfw`, `bodge-glfw-bindings`

**Purpose:** Thin wrapper over GLFW library.

**Upstream:** [Project source](https://github.com/borodust/bodge-glfw)

**ocicl recipes:** [bodge-glfw](https://github.com/ocicl/bodge-glfw/blob/master/README.org)

---


## cepl

**System Name:** `cepl`

**Purpose:** Code Evaluate Play Loop - A REPL-friendly Common Lisp graphics library.

**Upstream:** [Project source](https://github.com/cbaggers/cepl)

**ocicl recipes:** [cepl](https://github.com/ocicl/cepl/blob/master/README.org)

---


## cepl.skitter

**System Name:** `cepl.skitter`

**Purpose:** Skitter input handling integration for CEPL.

**Upstream:** [Project source](https://github.com/cbaggers/cepl.skitter)

**ocicl recipes:** [cepl.skitter](https://github.com/ocicl/cepl.skitter/blob/master/README.org)

---


## glad-blob

**System Name:** `glad-blob`

**Purpose:** Precompiled GLAD OpenGL loader binaries.

**Upstream:** [Project source](https://github.com/borodust/glad-blob)

**ocicl recipes:** [glad-blob](https://github.com/ocicl/glad-blob/blob/master/README.org)

**ocicl registry names:** `glad-blob`

---


## glfw-blob

**System Name:** `glfw-blob`

**Purpose:** Precompiled GLFW library binaries.

**Upstream:** [Project source](https://github.com/borodust/glfw-blob)

**ocicl recipes:** [glfw-blob](https://github.com/ocicl/glfw-blob/blob/master/README.org)

**ocicl registry names:** `glfw-blob`

---


## rectangle-packing

**System Name:** `rectangle-packing`

**Purpose:** Simple rectangle packing code, useful for creating textures for OpenGL.

**Upstream:** [Project source](https://github.com/woudshoo/rectangle-packing)

**ocicl recipes:** [rectangle-packing](https://github.com/ocicl/rectangle-packing/blob/master/README.org)

**ocicl registry names:** `rectangle-packing`

---


## vk

**System Name:** `vk`

**Purpose:** Common Lisp/CFFI bindings for the Vulkan API.

**Upstream:** [Project source](https://github.com/JolifantoBambla/vk)

**ocicl recipes:** [vk](https://github.com/ocicl/vk/blob/master/README.org)

**ocicl registry names:** `vk`

---
