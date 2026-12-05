# Graphics: Animation

3 libraries

---

## flare

**System Name:** `flare`

**Purpose:** Easy particle systems with fine grained control.

**Why Use It:**
- **Particle Management**: Manages the creation and movement of particle effects and does no display itself
- **Per-Particle Control**: Controls individual particles and their change over time instead of describing emitter states
- **Renderer Agnostic**: Hook it to any graphics system by subclassing `particle` and implementing `paint` and `call-with-translation`
- **Named Progressions**: `define-progression` creates globally named animation progressions

**Best For:** Adding fine-grained particle effects to an application that already has its own renderer.

**Upstream:** [Project source](https://codeberg.org/shinmera/flare)

**ocicl recipes:** [flare](https://github.com/ocicl/flare/blob/master/README.org)

**ocicl registry names:** `flare`

---


## easing

**System Name:** `easing`

**Purpose:** Easing functions.

**Why Use It:**
- **Animation**: Smooth transitions and animations
- **Multiple Functions**: Various easing curves (ease-in, ease-out, etc.)
- **Single-Float**: Optimized single-float implementation
- **Graphics**: Useful for UI animations and graphics interpolation

**Best For:** Animation and smooth value interpolation in graphics applications.

**Note:** Licensed under MIT. Author: Danilo Vidovic (vydd).

**ocicl recipes:** [easing](https://github.com/ocicl/easing/blob/master/README.org)

**ocicl registry names:** `easing`

---


## cl-universal-tween-engine

**System Name:** `universal-tween-engine`

**Purpose:** Common Lisp port of Universal Tween Engine for animation timelines.

**Why Use It:**
- **Port of Java Engine**: Common Lisp port of the Universal Tween Engine, with some bug fixes
- **Timelines**: Build sequences and parallel groups of tweens
- **Lispier API**: API adjusted from the Java version to fit Lisp conventions
- **Demos**: Includes demos with easing and timeline screenshots

**Best For:** Animating values with tweens and timelines.

**Upstream:** [Project source](https://github.com/bohonghuang/cl-universal-tween-engine)

**ocicl recipes:** [cl-universal-tween-engine](https://github.com/ocicl/cl-universal-tween-engine/blob/master/README.org)

**ocicl registry names:** `universal-tween-engine`

---
