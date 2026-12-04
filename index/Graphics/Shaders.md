# Graphics: Shaders

9 libraries

---

## 3bgl-shader

**System Name:** `3bgl-shader`, `3bgl-shaders`

**Purpose:** A Common Lisp DSL (Domain Specific Language) for generating GLSL shaders.

**Why Use It:**
- **Lisp-like Syntax**: Write OpenGL shaders using familiar Common Lisp syntax instead of raw GLSL
- **Type Inference**: Automatic type inference reduces boilerplate and catches type errors early
- **Interactive Development**: Hot-reload shaders during development with automatic recompilation of dependent functions
- **Automatic Overloading**: Functions can work with multiple types without manual overload definitions
- **REPL Integration**: Recompile shaders from your REPL (e.g., Emacs/SLIME with C-c C-c)
- **Modern GLSL Support**: Supports GLSL 4.50 features including compute shaders, SSBOs, and more
- **Reduced Context Switching**: Stay in Lisp while developing graphics applications

**Best For:** Graphics programmers and game developers using OpenGL who want the productivity of interactive Lisp development for shader programming.

**ocicl recipes:** [3bgl-shader](https://github.com/ocicl/3bgl-shader/blob/master/README.org)

**ocicl registry names:** `3bgl-shader`

---


## glsl-toolkit

**System Name:** `glsl-toolkit`

**Purpose:** Parse, serialize, walk, and merge GLSL shader source files.

**Why Use It:**
- **GLSL Parser**: Lex and parse GLSL into AST
- **Serialization**: Convert AST back to GLSL source
- **Code Walking**: Transform shaders programmatically
- **Shader Merging**: Combine multiple shaders, unify/rename globals
- **GLSL 4.5**: Written for GLSL 4.5, works with other versions
- **Semantic Preservation**: Transforms preserve meaning
- **Refactoring**: Programmatically modify shader code
- **Predicates**: global-identifier-p and other analysis functions

**Best For:** Shader composition, shader generation, GLSL tooling, effect chaining.

**Note:** By Shinmera. Normalizes code while preserving semantics.

**ocicl recipes:** [glsl-toolkit](https://github.com/ocicl/glsl-toolkit/blob/master/README.org)

**ocicl registry names:** `glsl-toolkit`

---


## glsl-metadata

**System Name:** `glsl-metadata`

**Purpose:** A computer-readable representation of all versions of the OpenGL Shader Language specifications.

**Why Use It:**
- **GLSL Reference**: Computer-readable GLSL specification data
- **All Versions**: Covers all versions of OpenGL Shader Language
- **Shader Development**: Reference for GLSL syntax and features by version
- **Tool Building**: Foundation for building GLSL tools, validators, or code generators
- **No Dependencies**: Pure data, no external dependencies

**Best For:** Building GLSL development tools, shader validators, code generators, or any application needing GLSL specification data.

---


## glsl-packing

**System Name:** `glsl-packing`

**Purpose:** calculate std140/std430 layout for a glsl UBO/SSBO.

**Why Use It:**
- **Memory Layout**: Calculate proper memory layout for GLSL uniform buffer objects (UBO) and shader storage buffer objects (SSBO)
- **std140/std430**: Support for both std140 and std430 layout rules
- **GPU Interop**: Ensure correct data alignment when passing data to GPU shaders
- **OpenGL Development**: Essential for modern OpenGL rendering with uniform buffers
- **Alignment Rules**: Automatically handle complex alignment and padding requirements

**Best For:** OpenGL/Vulkan graphics programming where you need to pack data for uniform buffers or shader storage buffers.

---


## glsl-spec

**System Name:** `glsl-spec`

**Purpose:** The GLSL Spec as a datastructure.

**Why Use It:**
- **Spec As Data**: All GLSL functions and variables as data, as s-expressions and JSON
- **Type Shorthand**: Created because man pages use inconsistent Khronos type shorthand like gvec and GenType
- **Correctable**: Some entries were resolved by hand or affected by man-page errors, so bugs are expected

**Best For:** Tools that need machine-readable GLSL function and variable signatures.

**Note:** Contains known inaccuracies inherited from the GLSL man pages.

**Upstream:** [Project source](https://github.com/cbaggers/glsl-spec)

**ocicl recipes:** [glsl-spec](https://github.com/ocicl/glsl-spec/blob/master/README.org)

**ocicl registry names:** `glsl-spec`

---


## shadercl

**System Name:** `shaderc`

**Purpose:** Common Lisp bindings to libshaderc for Vulkan shader compilation.

**Why Use It:**
- **shaderc Bindings**: Common Lisp/CFFI bindings for shaderc
- **Runtime Compilation**: Compiles GLSL and HLSL shaders to SPIR-V at runtime from the REPL
- **Implementations**: Known to work on SBCL, CCL, ABCL and ECL

**Best For:** Compiling shaders to SPIR-V from the Lisp REPL for Vulkan work.

**Note:** Needs the external shaderc library, and is not on Quicklisp yet.

**Upstream:** [Project source](https://github.com/JolifantoBambla/shadercl)

**ocicl recipes:** [shadercl](https://github.com/ocicl/shadercl/blob/master/README.org)

---


## shadow

**System Name:** `shadow`

**Purpose:** Mirror of https://git.mfiano.net/mfiano/shadow.

**Upstream:** [Project source](https://github.com/mfiano/shadow)

**ocicl recipes:** [shadow](https://github.com/ocicl/shadow/blob/master/README.org)

---


## umbra

**System Name:** `umbra`

**Purpose:** Mirror of https://git.mfiano.net/mfiano/umbra.

**Upstream:** [Project source](https://github.com/mfiano/umbra)

**ocicl recipes:** [umbra](https://github.com/ocicl/umbra/blob/master/README.org)

---


## varjo

**System Name:** `varjo`

**Purpose:** Common Lisp to GLSL Compiler.

**Why Use It:**
- **Lisp to GLSL**: Compiler from a Lisp dialect (Vari) to GLSL
- **No OpenGL Dependency**: Designed to be integrated into other projects, such as CEPL
- **Macros**: Supports `defmacro`, `macrolet`, `symbol-macrolet` and compiler macros
- **Shared Structs**: `defstruct` can be used across multiple shaders
- **Type Checking**: Type checks within and across shader stages

**Best For:** Best for writing GLSL shaders in a Common Lisp-like syntax.

**Note:** Marked BETA; Vari is statically typed, so it differs from Common Lisp.

**Upstream:** [Project source](https://github.com/cbaggers/varjo)

**ocicl recipes:** [varjo](https://github.com/ocicl/varjo/blob/master/README.org)

---
