# Graphics: 3D-Math

16 libraries

---

## 3d-math

**System Name:** `3d-math`

**Purpose:** Comprehensive 3D math library with vectors, matrices, quaternions, dual quaternions, and transforms.

**Why Use It:**
- **Complete Solution**: All-in-one package for 3D mathematics including vectors, matrices, quaternions, dual quaternions, and transforms
- **Type System**: Uses type templates to support multiple numeric types (f32, f64, i32, u32)
- **Performance**: Optimized for game development and graphics applications
- **Unified API**: Consistent interface across all math types
- **Modern Design**: Newer, more comprehensive design than the older separate 3d-vectors/3d-matrices/3d-quaternions libraries

**Best For:** New 3D graphics or game development projects that need a complete, modern 3D math library. Prefer this over the older separate 3d-vectors/3d-matrices/3d-quaternions libraries for new projects.

**Note:** Requires at least 4GB of dynamic space to compile on SBCL.

**ocicl recipes:** [3d-math](https://github.com/ocicl/3d-math/blob/master/README.org)

**ocicl registry names:** `3d-math`

---


## 3d-matrices

**System Name:** `3d-matrices`

**Purpose:** Library for 2D, 3D, and 4D matrix operations.

**Why Use It:**
- **Matrix Operations**: Comprehensive set of operations including multiplication, inversion, transpose, determinant, decomposition
- **Graphics Transformations**: Built-in functions for translation, scaling, rotation, lookAt, perspective, orthographic projections
- **Multiple Sizes**: Support for 2x2, 3x3, 4x4, and arbitrary NxN matrices
- **Fast Macros**: `with-fast-matref` and related macros for performance-critical code
- **Decomposition**: LU decomposition, QR decomposition, eigenvalue computation
- **Norms and Analysis**: Support for various matrix norms and analysis operations

**Best For:** Graphics programming requiring matrix operations, particularly 3D transformations and camera projections. Part of the older Shinmera 3D math suite.

**Note:** For new projects, consider using the newer `3d-math` library instead, which includes this functionality.

**ocicl recipes:** [3d-matrices](https://github.com/ocicl/3d-matrices/blob/master/README.org)

**Additional ASDF systems:** `3d-matrices-test`

**ocicl registry names:** `3d-matrices`

---


## 3d-quaternions

**System Name:** `3d-quaternions`, package `org.shirakumo.flare.quaternion`

**Purpose:** Quaternion library for representing and manipulating 3D rotations.

**Why Use It:**
- **Rotation Representation**: Superior to Euler angles for representing 3D rotations (no gimbal lock)
- **Smooth Interpolation**: SLERP (spherical linear interpolation) and NLERP for smooth rotation interpolation
- **Dual Quaternions**: Support for dual quaternions for rigid transformations (rotation + translation)
- **Matrix Conversion**: Convert between quaternions and rotation matrices
- **Axis-Angle**: Create quaternions from axis-angle representation and vice versa
- **LookAt**: Generate quaternions for lookAt-style orientation

**Best For:** 3D graphics and game development requiring robust rotation handling, animation blending, and smooth camera movements.

**Note:** For new projects, consider using the newer `3d-math` library instead, which includes this functionality.

**ocicl recipes:** [3d-quaternions](https://github.com/ocicl/3d-quaternions/blob/master/README.org)

**Additional ASDF systems:** `3d-quaternions-test`

**ocicl registry names:** `3d-quaternions`

---


## 3d-transforms

**System Name:** `3d-transforms`

**Purpose:** 3D transformation composition and manipulation library (part of older Shinmera 3D suite).

**Why Use It:**
- **Transform Composition**: Combine translation, rotation, and scaling operations
- **Transformation Hierarchies**: Build parent-child transform relationships
- **Matrix-free Interface**: Work with transforms without directly manipulating matrices
- **Scene Graphs**: Essential for building 3D scene graphs with hierarchical transformations

**Best For:** Building 3D scene graphs and managing hierarchical transformations in graphics applications. Part of the older Shinmera 3D math suite.

**Note:** For new projects, consider using the newer `3d-math` library which includes this functionality.

**ocicl recipes:** [3d-transforms](https://github.com/ocicl/3d-transforms/blob/master/README.org)

**Additional ASDF systems:** `3d-transforms-test`

**ocicl registry names:** `3d-transforms`

---


## 3d-vectors

**System Name:** `3d-vectors` (note: directory name has typo "vectos")

**Purpose:** Vector math library for 2D, 3D, and 4D vectors.

**Why Use It:**
- **Complete Vector Operations**: Dot product, cross product, normalization, distance, and more
- **Swizzling**: GLSL-style component swizzling for flexible vector manipulation
- **Modifying and Non-Modifying**: Both pure and destructive operation variants (prefixed with `n`)
- **Performance**: Optimized for single-float operations (no boxing on most systems)
- **FASL Dumpable**: Vectors can be literals in compiled code
- **Type-Specific Access**: Optimized accessors like `vx2`, `vx3`, `vx4` when type is known

**Best For:** Any 3D graphics, game development, or scientific computing requiring vector mathematics.

**Note:** Despite the name, supports 2D and 4D vectors as well. For new projects, consider using the newer `3d-math` library.

**ocicl recipes:** [3d-vectors](https://github.com/ocicl/3d-vectors/blob/main/README.org)

**ocicl registry names:** `3d-vectors`

---


## gfxmath

**System Name:** `gfxmath`

**Purpose:** Math library for graphics and game development with vectors, matrices, and quaternions.

**Why Use It:**
- **Graphics Math**: Matrices, vectors, quaternions for 3D graphics
- **Dual Precision**: Double precision for computation, single for GPU upload
- **Extensible**: Generic function protocol
- **2D/3D/4D**: Support for 2x2, 3x3, 4x4 matrices and vectors
- **OpenGL Ready**: Designed for graphics pipelines
- **Correctness First**: Prioritizes correctness over raw performance
- **Well Documented**: Auto-generated docs via define-op macro
- **900+ Tests**: Comprehensive test suite

**Best For:** Game development, 3D graphics, OpenGL/Vulkan applications.

**Note:** MIT licensed. Opinionated design addressing precision issues in graphics chains.

**ocicl recipes:** [gfxmath](https://github.com/ocicl/gfxmath/blob/master/README.org)

**ocicl registry names:** `gfxmath`

---


## cl-cffi-graphene

**System Name:** `cl-cffi-graphene`

**Purpose:** Lisp binding to Graphene library for 3D graphics mathematics and geometric primitives.

**Why Use It:**
- **3D Mathematics**: Comprehensive support for points, vectors, matrices, quaternions, and Euler angles
- **Geometric Primitives**: Box, plane, triangle, sphere, frustum, quad, and ray structures
- **Rectangle Operations**: 2D and 3D rectangle manipulation with size support
- **Transformation Support**: Matrix operations for 3D transformations
- **Well Tested**: Complete test suite covering all geometric types
- **GTK 4 Integration**: Supports modern GTK 4 graphics pipeline

**Best For:** 3D graphics applications, game development mathematics, geometric computations, GTK 4 graphics programming, and applications requiring efficient 3D math primitives.

**Note:** MIT licensed by Dieter Kaiser. Version 0.4.0. Requires cffi and iterate. Test with FiveAM framework. Comprehensive test coverage for all geometric types. Used with cl-cffi-gtk4.

**ocicl recipes:** [cl-cffi-graphene](https://github.com/ocicl/cl-cffi-graphene/blob/master/README.org)

**ocicl registry names:** `cl-cffi-graphene`

---


## cl-veq

**System Name:** `veq`

**Purpose:** DSL and utilities for vector mathematics with code generation.

**Why Use It:**
- **Vector DSL**: Specialized syntax for vector operations
- **SIMD Support**: Optional SIMD acceleration on SBCL
- **Type Specialization**: Generates optimized code per vector size
- **Ergonomic Macros**: Clean syntax for vector math

**Best For:** Graphics programming, game development, scientific computing, simulations.

**Note:** MIT license. Version 5.1.1. Advanced vector math library.

**ocicl recipes:** [cl-veq](https://github.com/ocicl/cl-veq/blob/master/README.org)

**ocicl registry names:** `veq`

---


## cl-tuples

**System Name:** `cl-tuples`

**Purpose:** Fast, type-specialized tuple operations via code generation macros.

**Why Use It:**
- **Optimized Math**: Auto-generated fast vector/tuple operations
- **Type Specialization**: Specialized for element types (float, double, etc.)
- **Reader Syntax**: #[vector2d 1.0 2.0] literals
- **Value Returns**: Both array and multiple-value representations
- **Zero Overhead**: Compiled to efficient native code
- **Vector Math**: Generated arithmetic, dot, cross, etc.

**Best For:** Game math, 3D graphics, physics, high-performance numerics.

**Note:** Macro-based tuple type generation. Creates optimized struct and function suites.

**ocicl recipes:** [cl-tuples](https://github.com/ocicl/cl-tuples/blob/master/README.org)

**ocicl registry names:** `cl-tuples`

---


## origin

**System Name:** `origin`

**Purpose:** Native Lisp graphics math library with emphasis on performance and correctness.

**Why Use It:**
- **Vector Math**: Vec2, Vec3, Vec4 operations (single and double precision)
- **Matrix Math**: Mat2, Mat3, Mat4 operations (single and double precision)
- **Quaternions**: Quaternion math for rotations
- **Geometric Primitives**: Points, lines, circles, spheres, planes, triangles, AABBs, OBBs
- **Collision Detection**: Intersection testing and raycasting
- **Shaping Functions**: Easing and interpolation
- **Performance**: Optimized for graphics applications
- **Correctness**: Emphasis on mathematical correctness

**Best For:** Game development, 3D graphics, physics simulations, and any application requiring fast, correct geometric math.

**ocicl recipes:** [origin](https://github.com/ocicl/origin/blob/master/README.org)

**ocicl registry names:** `origin`

---


## sb-cga

**System Name:** `sb-cga`

**Purpose:** Computer Graphics Algebra library for Common Lisp with optimizations.

**Why Use It:**
- **Graphics Math**: Vectors, matrices, and computer graphics operations
- **Performance**: Optimized implementations with compiler integration
- **Multiple Implementations**: Support for SBCL, CCL, ABCL, ACL, ECL
- **Implementation-Specific**: Optimized backends for different Lisps
- **MIT License**: Permissive licensing
- **Quaternions and Roots**: Advanced math for graphics programming

**Best For:** Graphics programming, game development, and any application requiring fast vector and matrix operations.

**ocicl recipes:** [sb-cga](https://github.com/ocicl/sb-cga/blob/master/README.org)

**ocicl registry names:** `sb-cga`

---


## vector

**System Name:** `com.elbeno.vector`

**Purpose:** A simple package to do 2D vector math.

**Why Use It:**
- **2D Vectors**: Two-dimensional vector operations
- **Vector Math**: Addition, subtraction, scaling, dot product
- **Game Development**: Useful for 2D games
- **Graphics**: 2D graphics calculations
- **Simple API**: Straightforward vector operations
- **GPLv3 License**: Free software licensing

**Best For:** 2D games, graphics applications, physics simulations requiring 2D vector mathematics.

**ocicl recipes:** [vector](https://github.com/ocicl/vector/blob/master/README.org)

**ocicl registry names:** `com.elbeno.vector`

---


## cepl.camera

**System Name:** `cepl.camera`

**Purpose:** Camera utilities for CEPL.

**Why Use It:**
- **Camera Type**: Provides a camera type
- **CEPL Integration**: Works with CEPL's `space` type and other features

**Best For:** Adding a camera to CEPL programs.

**Note:** README is brief and only covers these two points.

**Upstream:** [Project source](https://github.com/cbaggers/cepl.camera)

**ocicl recipes:** [cepl.camera](https://github.com/ocicl/cepl.camera/blob/master/README.org)

---


## cepl.spaces

**System Name:** `cepl.spaces`

**Purpose:** Coordinate space utilities for CEPL.

**Why Use It:**
- **Space Graph**: Defines a graph of vector spaces
- **Transform Queries**: Gets the matrix4 for the transform between any two spaces
- **Shader Support**: Provides gpu-functions and macros for using spaces in shaders
- **Compile-time Checks**: Analysis ensures vectors from conflicting spaces are not added or multiplied together

**Best For:** CEPL programs that keep track of several coordinate spaces in shaders.

**Upstream:** [Project source](https://github.com/cbaggers/cepl.spaces)

**ocicl recipes:** [cepl.spaces](https://github.com/ocicl/cepl.spaces/blob/master/README.org)

---


## rtg-math

**System Name:** `rtg-math`

**Purpose:** Math routines for realtime graphics in Common Lisp.

**Why Use It:**
- **Vectors**: 2, 3 and 4 component vectors with arithmetic, dot and cross products, normalize, lerp, bezier and spline
- **Matrices**: 3x3 and 4x4 matrices with multiplication, transpose, determinant and inverse
- **Consing Choices**: Both consing and non-consing APIs, with an optional generic API
- **Graphics Focus**: Selection of math routines most commonly needed for realtime graphics

**Best For:** Realtime graphics and game code in Lisp that needs vector and matrix math.

**Upstream:** [Project source](https://github.com/cbaggers/rtg-math)

**ocicl recipes:** [rtg-math](https://github.com/ocicl/rtg-math/blob/master/README.org)

---


## vectors

**System Name:** `vectors`

**Purpose:** Simple list vector utilities.

**Why Use It:**
- **Constructors**: `vector-of` creates typed vectors and `slice` makes a subvector sharing entries
- **Destructuring**: `vector-bind` binds vector elements to variables
- **Mapping**: `mapvec`, `mapv` and `mapvs` map functions over vectors
- **Vector Math**: Provides addition, subtraction and other math on vectors, with in-place variants like `incv`

**Best For:** Best for small vector utilities and arithmetic in the `vec` package.

**Upstream:** [Project source](https://gitlab.com/porky11/vectors)

**ocicl recipes:** [vectors](https://github.com/ocicl/vectors/blob/master/README.org)

**ocicl registry names:** `vectors`

---
