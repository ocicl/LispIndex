# Game-Dev: Frameworks

15 libraries

---

## cl-sdl2

**System Name:** `sdl2`

**Purpose:** Common Lisp bindings to SDL 2.0 C library (games and multimedia).

**Why Use It:**
- **Game Development**: Cross-platform game development library
- **Graphics/Audio**: Window management, graphics, audio, input
- **Widely Used**: Standard library for CL game development
- **Active Maintenance**: Well-maintained with many contributors
- **Cross-Platform**: Linux, macOS, Windows support

**Best For:** 2D/3D game development and multimedia applications.

**Note:** Requires SDL2 C library installed.

**ocicl recipes:** [cl-sdl2](https://github.com/ocicl/cl-sdl2/blob/master/README.org)

**ocicl registry names:** `sdl2`

---


## glaw

**System Name:** `glaw`

**Purpose:** Collection of basic game development functionalities for Common Lisp.

**Why Use It:**
- **Game Dev**: Sprites, GUI, particles, text, pathfinding
- **OpenGL**: Built on cl-opengl
- **Audio**: OpenAL support via cl-openal
- **Asset Loading**: Images via imago or lispbuilder-sdl
- **Examples**: Many included examples (breakout, asteroids)
- **Tilemap**: Tile-based map support
- **Skeletons**: Skeletal animation
- **Console**: In-game console

**Best For:** 2D game development, game prototyping, learning game programming.

**Note:** Works with glop or lispbuilder-sdl for windowing.

**ocicl recipes:** [glaw](https://github.com/ocicl/glaw/blob/master/README.org)

**ocicl registry names:** `glaw`

---


## cl-liballegro

**System Name:** `cl-liballegro`

**Purpose:** Common Lisp bindings to Allegro 5 game programming library.

**Why Use It:**
- **Game Development**: Complete 2D game library
- **Graphics**: Rendering, sprites, animations
- **Input/Audio**: Keyboard, mouse, joystick, sound

**Best For:** 2D game development, multimedia applications, interactive graphics.

**Note:** Bindings to Allegro 5 via CFFI.

**ocicl recipes:** [cl-liballegro](https://github.com/ocicl/cl-liballegro/blob/master/README.org)

**ocicl registry names:** `cl-liballegro`

---


## cl-raylib

**System Name:** `cl-raylib`

**Purpose:** Common Lisp binding for raylib game development library.

**Why Use It:**
- **Complete Raylib**: Full access to raylib's game development features
- **CFFI-based**: Uses CFFI for library loading
- **Graphics**: 2D/3D rendering capabilities
- **Input Handling**: Keyboard, mouse, gamepad support
- **Audio**: Sound and music playback

**Best For:** Game development, graphics programming, interactive applications, multimedia projects.

**Note:** Requires raylib dynamic library installed separately. Examples provided.

**ocicl recipes:** [cl-raylib](https://github.com/ocicl/cl-raylib/blob/master/README.org)

**ocicl registry names:** `cl-raylib`

---


## lispbuilder

**System Name:** `lispbuilder-sdl`

**Purpose:** Wrapper and tools for SDL 1.2.14 for cross-platform game development.

**Why Use It:**
- **SDL Bindings**: CFFI-based SDL 1.2 bindings for portability
- **Graphics**: Comprehensive 2D graphics primitives
- **Events**: Keyboard, mouse, and joystick input handling
- **Surfaces**: Image loading and surface manipulation
- **Fonts**: Multiple font rendering systems (bitmap, TTF, GFX)
- **Audio**: Sound and music playback support
- **OpenGL**: Optional OpenGL integration
- **Cross-Platform**: Works across Lisp implementations via CFFI
- **Game Utilities**: FPS management, color handling, rectangles
- **Extensions**: Additional packages for SDL_gfx, SDL_image, SDL_mixer, SDL_ttf

**Best For:** Cross-platform 2D game development, multimedia applications, interactive graphics applications, or learning game programming in Common Lisp.

**ocicl recipes:** [lispbuilder](https://github.com/ocicl/lispbuilder/blob/master/README.org)

**ocicl registry names:** `lispbuilder-sdl`

---


## bodge-concurrency

**System Name:** `bodge-concurrency`

**Purpose:** Concurrency utilities for the bodge game engine ecosystem.

**Upstream:** [Project source](https://github.com/borodust/bodge-concurrency)

**ocicl recipes:** [bodge-concurrency](https://github.com/ocicl/bodge-concurrency/blob/master/README.org)

---


## bodge-host

**System Name:** `bodge-host`

**Purpose:** Host system utilities for the bodge game engine ecosystem.

**Upstream:** [Project source](https://github.com/borodust/bodge-host)

**ocicl recipes:** [bodge-host](https://github.com/ocicl/bodge-host/blob/master/README.org)

---


## cl-battlesnake

**System Names:** `cl-battlesnake`, `cl-battlesnake/examples`

**Purpose:** A Common Lisp framework for writing Battlesnake AIs, with move safety checks and pathfinding helpers.

**Why Use It:**
- **Battlesnake Framework**: Framework for writing Battlesnake AIs, distilled from the author's own snake code
- **defsnake**: `defsnake` defines a snake with a name, color and `:move` handler, and `start-server` serves it
- **Safety Checks**: `safe-moves` returns non-lethal moves and `safe-moves-avoiding-heads` also dodges bigger snakes
- **Pathfinding**: `nearest-food`, `direction-toward`, `manhattan-distance` and `reachable-area` flood fill

**Best For:** Writing Battlesnake bots in Common Lisp.

**Upstream:** [Project source](https://github.com/ispringle/cl-battlesnake)

**ocicl recipes:** [cl-battlesnake](https://github.com/ocicl/cl-battlesnake/blob/main/README.org)

**ocicl registry names:** `cl-battlesnake`, `cl-battlesnake/examples`

---


## cl-bodge

**System Name:** `cl-bodge`

**Purpose:** Feature-rich game framework for Common Lisp.

**Why Use It:**
- **Game Framework**: Experimental game engine written in Common Lisp
- **Modular**: Modules cover foundations, host, resources, graphics, audio, physics, text, 2D GUI and distribution
- **Graphics**: OpenGL-driven rendering with shared shader libraries, vertex array objects, GPU buffers and framebuffers
- **Physics**: 2D and 3D rigid body physics with collision detection
- **Distribution**: Utilities for dumping images, creating executables and packing assets and foreign dependencies

**Best For:** Building games in Common Lisp on the bodge framework.

**Note:** Described as experimental.

**Upstream:** [Project source](https://github.com/borodust/cl-bodge)

**ocicl recipes:** [cl-bodge](https://github.com/ocicl/cl-bodge/blob/master/README.org)

---


## claw-raylib

**System Name:** `claw-raylib`

**Purpose:** Fully auto-generated Common Lisp bindings to Raylib and Raygui using claw and cffi-object.

**Why Use It:**
- **Generated Bindings**: Fully auto-generated bindings to Raylib, Raymath, Rlgl and Raygui using claw and cffi-object
- **Prebuild Branch**: A `prebuild` branch lets you skip the first two build steps
- **Build Control**: Ships no prebuilt binaries; you build the adapters against your installed Raylib, Raygui and a C compiler

**Best For:** Lisp developers who want to use Raylib and Raygui through generated bindings.

**Note:** Not in Quicklisp; cffi-object and cffi-ops must be cloned into local-projects, and binding generation uses Clozure CL.

**Upstream:** [Project source](https://github.com/bohonghuang/claw-raylib)

**ocicl recipes:** [claw-raylib](https://github.com/ocicl/claw-raylib/blob/master/README.org)

---


## pal

**System Name:** `pal`

**Purpose:** A Common Lisp multimedia and game programming library.

**Upstream:** [Project source](https://gitlab.common-lisp.net/pal/pal)

**ocicl recipes:** [pal](https://github.com/ocicl/pal/blob/master/README.org)

---


## sucle

**System Name:** `sucle`

**Purpose:** Common Lisp Voxel Game Engine.

**Upstream:** [Project source](https://github.com/terminal625/sucle)

**ocicl recipes:** [sucle](https://github.com/ocicl/sucle/blob/master/README.org)

---


## trial

**System Names:** `trial`, `trial-workbench`

**Purpose:** A fully-fledged Common Lisp game engine.

**Upstream:** [Project source](https://codeberg.org/shirakumo/trial)

**ocicl recipes:** [trial](https://github.com/ocicl/trial/blob/master/README.org)

**ocicl registry names:** `trial`, `trial-workbench`

---


## trial-assets

**System Name:** `trial-assets`

**Purpose:** Assets for the trial game engine.

**Upstream:** [Project source](https://codeberg.org/shirakumo/trial-assets.git)

**ocicl recipes:** [trial-assets](https://github.com/ocicl/trial-assets/blob/master/README.org)

**ocicl registry names:** `trial-assets`

---


## trivial-gamekit

**System Name:** `trivial-gamekit`

**Purpose:** Simple framework for making 2D games.

**Why Use It:**
- **Gamedev Entry**: Library for getting into gamedev with a very simple interface to graphics, audio and input
- **OpenGL Modes**: Works in OpenGL 3.3 mode by default, with OpenGL 2.1 via `:bodge-gl2`
- **Platforms**: 64-bit Windows, GNU/Linux or macOS

**Best For:** Beginners making 2D-style games in Common Lisp.

**Note:** Requires x86_64 SBCL or CCL.

**Upstream:** [Project source](https://github.com/borodust/trivial-gamekit)

**ocicl recipes:** [trivial-gamekit](https://github.com/ocicl/trivial-gamekit/blob/master/README.org)

---
