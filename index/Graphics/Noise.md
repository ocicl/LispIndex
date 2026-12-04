# Graphics: Noise

4 libraries

---

## black-tie

**System Name:** `black-tie`

**Purpose:** Noise generation library providing Perlin, Simplex, and Voronoi noise algorithms for procedural content generation.

**Why Use It:**
- **Multiple Algorithms**: Perlin, Simplex, and Voronoi noise implementations
- **Dual Implementations**: Both heavily optimized and reference versions available
- **SBCL Optimized**: Performance-tuned for SBCL (portable to other implementations)
- **Texture Generation**: Ideal for creating procedural textures and patterns
- **Simple API**: Straightforward interface for common noise use cases

**Best For:** Game development, procedural terrain generation, texture synthesis, visual effects, or any application requiring coherent noise functions.

**Note:** BSD license. Still in early development with limited algorithm support. Uses safety 0 declarations that should be reviewed. See examples/textures.lisp for usage.

**ocicl recipes:** [black-tie](https://github.com/ocicl/black-tie/blob/master/README.org)

**ocicl registry names:** `black-tie`

---


## cricket

**System Name:** `cricket`

**Purpose:** Comprehensive suite of coherent noise algorithms and composable tools for procedural generation.

**Why Use It:**
- **Extensive Algorithms**: Perlin, Simplex, OpenSimplex, Value, Cellular noise in 1D-4D
- **Fractal Noise**: FBM, Billow, Multifractal, Hybrid Multifractal, Ridged Multifractal
- **Modifiers Pipeline**: 20+ modifiers for transforming and combining noise
- **Image Generation**: Built-in tools for rendering noise to images
- **Parallel Processing**: lparallel support for fast image generation
- **Seedable RNG**: Deterministic, portable noise generation across platforms
- **Arrow Macros**: Clean pipeline syntax for complex noise compositions

**Best For:** Procedural texture generation, terrain generation, game development, creative coding, generative art.

**Note:** MIT licensed. Well-documented with examples. Inspired by libnoise but with many improvements.

**ocicl recipes:** [cricket](https://github.com/ocicl/cricket/blob/master/README.org)

**ocicl registry names:** `cricket`

---


## noisy

**System Name:** `noisy`

**Purpose:** Perlin noise for arbitrary numbers of dimensions.

**Why Use It:**
- **Perlin Noise**: Generate Perlin noise
- **Multi-Dimensional**: Support arbitrary dimensions
- **Random State**: Uses random-state for seeding
- **Procedural Generation**: Terrain, textures, patterns

**Best For:** Games, procedural generation, and graphics applications needing multi-dimensional Perlin noise.

**ocicl recipes:** [noisy](https://github.com/ocicl/noisy/blob/master/README.org)

**ocicl registry names:** `noisy`

---


## random-noise

**System Name:** `random-noise`

**Purpose:** Functions to generate various types of noise such as Perlin or Value noise.

**Upstream:** [Project source](https://codeberg.org/shinmera/random-noise)

**ocicl recipes:** [random-noise](https://github.com/ocicl/random-noise/blob/master/README.org)

**ocicl registry names:** `random-noise`

---
