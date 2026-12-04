# Game-Dev: Physics

7 libraries

---

## 3d-spaces

**System Name:** `3d-spaces`, package `org.shirakumo.fraf.trial.space`

**Purpose:** Spatial data structures and collision detection for 3D graphics and game development.

**Why Use It:**
- **Spatial Indexing**: Implements various spatial data structures for efficient collision detection and queries
- **Bounding Volumes**: Support for bounding boxes, oriented bounding boxes, and bounding spheres
- **Collision Detection**: Box-box, sphere-box, and ray-box intersection tests
- **Geometry Groups**: Organize geometric primitives into hierarchical structures
- **Game Engine Integration**: Part of the Trial game engine ecosystem

**Best For:** Game developers and 3D applications requiring efficient spatial queries and collision detection.

**ocicl recipes:** [3d-spaces](https://github.com/ocicl/3d-spaces/blob/master/README.org)

**ocicl registry names:** `3d-spaces`

---


## bodge-chipmunk

**System Names:** `bodge-chipmunk`, `bodge-chipmunk-bindings`

**Purpose:** Thin wrapper over the Chipmunk 2D physics library.

**Why Use It:**
- **Chipmunk Wrapper**: Thin wrapper over the Chipmunk 2D physics library
- **Separate Blob**: Compiled library comes from `chipmunk-blob`, so loading the wrapper alone does not load a shared library
- **Own Library**: You can point `cffi` at your own compiled Chipmunk instead

**Best For:** 2D physics in Common Lisp through a thin Chipmunk binding.

**Note:** Targets x86_64/i686 GNU/Linux, macOS or Windows.

**Upstream:** [Project source](https://github.com/borodust/bodge-chipmunk)

**ocicl recipes:** [bodge-chipmunk](https://github.com/ocicl/bodge-chipmunk/blob/master/README.org)

**ocicl registry names:** `bodge-chipmunk`, `bodge-chipmunk-bindings`

---


## bodge-ode

**System Name:** `bodge-ode`

**Purpose:** Open Dynamics Engine (ODE) bindings for Common Lisp.

**Why Use It:**
- **ODE Wrapper**: Thin wrapper over the Open Dynamics Engine
- **Two Packages**: `%ode` holds all wrapped functions and `ode` has minimally lispified wrappers and utilities
- **Runnable Example**: Bouncing sphere example runs with `(ode.example:run)`

**Best For:** Physics simulation with ODE from Common Lisp.

**Note:** Load with `ode-blob`; targets x86_64/i686 GNU/Linux, macOS or Windows.

**Upstream:** [Project source](https://github.com/borodust/bodge-ode)

**ocicl recipes:** [bodge-ode](https://github.com/ocicl/bodge-ode/blob/master/README.org)

**ocicl registry names:** `bodge-ode`

---


## chipmunk-blob

**System Name:** `chipmunk-blob`

**Purpose:** Precompiled Chipmunk 2D physics library binaries.

**Why Use It:**
- **Prebuilt Library**: ASDF system holding compiled Chipmunk libraries for `bodge-chipmunk`
- **Platforms**: Includes `x86_64` and `i686` builds for GNU/Linux, macOS and Windows

**Best For:** Supplying the compiled Chipmunk library to `bodge-chipmunk`.

**Upstream:** [Project source](https://github.com/borodust/chipmunk-blob)

**ocicl recipes:** [chipmunk-blob](https://github.com/ocicl/chipmunk-blob/blob/master/README.org)

**ocicl registry names:** `chipmunk-blob`

---


## cl-ode

**System Name:** `cl-ode`

**Purpose:** Common Lisp CFFI wrappers to the ODE physics engine.

**Upstream:** [Project source](https://github.com/BradWBeer/cl-ode)

**ocicl recipes:** [cl-ode](https://github.com/ocicl/cl-ode/blob/master/README.org)

---


## ode-blob

**System Name:** `ode-blob`

**Purpose:** Foreign library collection for bodge-ode.

**Why Use It:**
- **Prebuilt Libraries**: ASDF system containing compiled loadable foreign libraries of ODE for the `bodge-ode` wrapper
- **Platforms**: Includes `x86_64` and `i686` builds for GNU/Linux, macOS and Windows
- **Simple Loading**: Load with `(ql:quickload :ode-blob)`

**Best For:** Best for projects using `bodge-ode` that need ODE binaries without compiling them.

**Upstream:** [Project source](https://github.com/borodust/ode-blob)

**ocicl recipes:** [ode-blob](https://github.com/ocicl/ode-blob/blob/master/README.org)

---


## verlet

**System Name:** `verlet`

**Purpose:** A particle-and-spring physics engine based on Verlet integration.

**Why Use It:**
- **Verlet Physics**: Physics library in the `verlet` package
- **Particles and Springs**: Includes particles and linear, area and volume springs
- **Gravity**: Global, mutual and field gravity
- **Constraints**: Plane, sphere and triangle constraints
- **Friction**: Global, field and constraint friction

**Best For:** Best for particle and spring simulations using Verlet integration.

**Note:** The README says the project has migrated to Codeberg.

**Upstream:** [Project source](https://gitlab.com/Aksej/verlet)

**ocicl recipes:** [verlet](https://github.com/ocicl/verlet/blob/master/README.org)

---
