# Graphics: Generative-Art

5 libraries

---

## auxin

**System Name:** `auxin`

**Purpose:** Utilities for generative art and algorithmic art creation.

**Why Use It:**
- **Random Utilities**: Enhanced random number generation (normal distribution, ranges, etc.)
- **Geometric Sampling**: Points in circles, rectangles, lines
- **Generative Art**: Tools specifically for generative/algorithmic art
- **Randomness**: Extensive random sampling functions

**Best For:** Generative art, creative coding, and algorithmic art projects.

**Note:** Code likely to change; not for production use.

**ocicl recipes:** [auxin](https://github.com/ocicl/auxin/blob/master/README.org)

**ocicl registry names:** `auxin`

---


## cl-aristid

**System Name:** `cl-aristid`

**Purpose:** Draw Lindenmayer Systems (L-systems) and fractals.

**Why Use It:**
- **Fractals**: Generate L-system fractals like Dragon Curve and Fractal Plant
- **SVG Output**: Export drawings as SVG files
- **Stochastic Rules**: Support probabilistic production rules
- **Colors**: Add colors including rainbow gradients

**Best For:** Generative art, fractal visualization, algorithmic art.

**Note:** Named after Aristid Lindenmayer who invented L-systems.

**ocicl recipes:** [cl-aristid](https://github.com/ocicl/cl-aristid/blob/master/README.org)

**ocicl registry names:** `cl-aristid`

---


## l-system

**System Name:** `l-system`

**Purpose:** L-system or Lindenmayer system on lists.

**Why Use It:**
- **L-Systems**: Formal grammar system for modeling
- **Generative**: Create complex structures from simple rules
- **List-Based**: Works on Common Lisp lists
- **Iteration**: Uses iterate library

**Best For:** Procedural generation, plant modeling, fractal generation, algorithmic art.

**Note:** Licensed under GPLv3+. Author: Bruno Cichon. Uses iterate.

**ocicl recipes:** [l-system](https://github.com/ocicl/l-system/blob/master/README.org)

**ocicl registry names:** `l-system`

---


## sketch

**System Names:** `sketch`, `sketch-examples`

**Purpose:** A framework for creative coding, including visual design, interactive graphics, and game prototyping.

**Why Use It:**
- **Creative Coding**: Environment for electronic art, visual design, game prototyping and computer graphics
- **Processing-Inspired**: Inspired by the Processing language
- **Platform Reach**: Should be compatible with the implementations and operating systems cl-sdl2 runs on

**Best For:** Making visual art and graphical prototypes in Common Lisp.

**Upstream:** [Project source](https://github.com/vydd/sketch/archive/refs/tags/2023-11.tar.gz)

**ocicl recipes:** [sketch](https://github.com/ocicl/sketch/blob/master/README.org)

**ocicl registry names:** `sketch`, `sketch-examples`

---


## weird

**System Name:** `weird`

**Purpose:** Generative art in Common Lisp.

**Why Use It:**
- **Generative Art**: System for creating art with generative algorithms
- **Vector Math**: 2D/3D vector mathematics via cl-veq
- **Graph Structure**: Simple undirected graph called `weir`, manipulated directly or via alterations

**Best For:** Best for the author's generative-art workflows.

**Note:** The author says it will probably not be updated, pointing to auxin and cl-grph; it requires a specific cl-veq version.

**Upstream:** [Project source](https://github.com/inconvergent/weird)

**ocicl recipes:** [weird](https://github.com/ocicl/weird/blob/master/README.org)

---
