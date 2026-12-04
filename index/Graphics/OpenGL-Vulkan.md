# Graphics: OpenGL-Vulkan

10 libraries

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

**Why Use It:**
- **GLFW Wrapper**: Thin wrapper over GLFW for OS abstraction and GL/Vulkan context handling
- **Two Packages**: `%glfw` holds all wrapped functions and `glfw` has minimally lispified wrappers and utilities
- **Runnable Example**: Lispified GLFW example runs with `(glfw.example:run)`

**Best For:** Creating windows and GL contexts in the bodge ecosystem.

**Note:** Targets x86_64/i686 GNU/Linux, macOS or Windows; load with `glfw-blob`.

**Upstream:** [Project source](https://github.com/borodust/bodge-glfw)

**ocicl recipes:** [bodge-glfw](https://github.com/ocicl/bodge-glfw/blob/master/README.org)

---


## cepl

**System Name:** `cepl`

**Purpose:** Code Evaluate Play Loop - A REPL-friendly Common Lisp graphics library.

**Why Use It:**
- **REPL-friendly OpenGL**: Lispy library for working with OpenGL from the REPL
- **Long-lived Session**: Start it at the beginning of a session and treat its window as another output
- **GPU Programming**: Aims to make GPU programming feel like part of the language
- **Examples**: Examples live in the cepl.examples repository

**Best For:** Interactive graphics programming with OpenGL from the REPL.

**Note:** CEPL is in beta; use the `release-quicklisp` branch if cloning.

**Upstream:** [Project source](https://github.com/cbaggers/cepl)

**ocicl recipes:** [cepl](https://github.com/ocicl/cepl/blob/master/README.org)

---


## cepl.skitter

**System Name:** `cepl.skitter`

**Purpose:** Skitter input handling integration for CEPL.

**Why Use It:**
- **Input Plumbing**: Connects skitter.sdl2 input handling with CEPL
- **SDL2 Only**: Currently provides only `cepl.skitter.sdl2`

**Best For:** Handling SDL2 input in CEPL programs through skitter.

**Note:** More systems are planned when more CEPL hosts are added.

**Upstream:** [Project source](https://github.com/cbaggers/cepl.skitter)

**ocicl recipes:** [cepl.skitter](https://github.com/ocicl/cepl.skitter/blob/master/README.org)

---


## glad-blob

**System Name:** `glad-blob`

**Purpose:** Precompiled GLAD OpenGL loader binaries.

**Why Use It:**
- **Prebuilt GLAD**: ASDF system holding compiled GLAD libraries for the `bodge-glad` wrapper
- **Platform Coverage**: Includes x86_64 and i686 builds for GNU/Linux, macOS and Windows

**Best For:** Projects using bodge-glad that want bundled binaries instead of building GLAD.

**Upstream:** [Project source](https://github.com/borodust/glad-blob)

**ocicl recipes:** [glad-blob](https://github.com/ocicl/glad-blob/blob/master/README.org)

**ocicl registry names:** `glad-blob`

---


## glfw-blob

**System Name:** `glfw-blob`

**Purpose:** Precompiled GLFW library binaries.

**Why Use It:**
- **Prebuilt GLFW**: ASDF system holding compiled GLFW libraries for the `bodge-glfw` wrapper
- **Platform Coverage**: Includes x86_64 and i686 builds for GNU/Linux, macOS and Windows

**Best For:** Projects using bodge-glfw that want bundled binaries instead of building GLFW.

**Upstream:** [Project source](https://github.com/borodust/glfw-blob)

**ocicl recipes:** [glfw-blob](https://github.com/ocicl/glfw-blob/blob/master/README.org)

**ocicl registry names:** `glfw-blob`

---


## vk

**System Name:** `vk`

**Purpose:** Common Lisp/CFFI bindings for the Vulkan API.

**Why Use It:**
- **Vulkan Bindings**: Autogenerated Common Lisp/CFFI bindings for the Vulkan API
- **CLOS Wrappers**: Layer of wrappers over the CFFI bindings that removes redundant struct members and output parameters
- **Lispy Calls**: `vk:enumerate-physical-devices` returns devices in one call instead of the C++ two-step

**Best For:** Best for Vulkan programming that feels Lispy without heavy abstraction.

**Note:** Mostly tested on SBCL.

**Upstream:** [Project source](https://github.com/JolifantoBambla/vk)

**ocicl recipes:** [vk](https://github.com/ocicl/vk/blob/master/README.org)

**ocicl registry names:** `vk`

---
