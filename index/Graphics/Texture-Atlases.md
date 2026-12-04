# Graphics: Texture-Atlases

4 libraries

---

## binpack

**System Name:** `binpack`

**Purpose:** Rectangle packer for sprite and texture atlases.

**Why Use It:**
- **Multiple Algorithms**: Includes MaxRects and Chazelle packing algorithms
- **Texture Atlas Generation**: Optimizes sprite sheet and texture atlas layouts
- **Space Efficient**: Minimizes wasted space in rectangular packing
- **New API Available**: System binpack/2 provides improved interface
- **Graphics Optimized**: Designed specifically for game and graphics asset packing

**Best For:** Game development, texture atlas creation, sprite sheet optimization, 2D graphics asset management.

**Note:** MIT License. Multiple authors including Bart Botta, Pavel Korolev, and Michael Fiano.

**ocicl recipes:** [binpack](https://github.com/ocicl/binpack/blob/master/README.org)

**ocicl registry names:** `binpack`

---


## dirt

**System Name:** `dirt`

**Purpose:** Utilities for working with textures in CEPL.

**Upstream:** [Project source](https://github.com/cbaggers/dirt)

**ocicl recipes:** [dirt](https://github.com/ocicl/dirt/blob/master/README.org)

---


## patchwork

**System Name:** `patchwork`

**Purpose:** Mirror of https://git.mfiano.net/mfiano/patchwork.

**Upstream:** [Project source](https://github.com/mfiano/patchwork)

**ocicl recipes:** [patchwork](https://github.com/ocicl/patchwork/blob/master/README.org)

---


## rectangle-packing

**System Name:** `rectangle-packing`

**Purpose:** Simple rectangle packing code, useful for creating textures for OpenGL.

**Why Use It:**
- **Rectangle Packing**: Packs a set of rectangles into a target square or rectangle
- **Placement List**: `pack-rectangles` returns placements of the form `(x y orientation rectangle)`
- **Tree Output**: `pack-rectangles-tree` returns a tree representation, mostly useful as an intermediate form
- **Texture Packing**: Written to pack multiple graphics into an OpenGL texture

**Best For:** Packing multiple images or rectangles into a single texture or area.

**Upstream:** [Project source](https://github.com/woudshoo/rectangle-packing)

**ocicl recipes:** [rectangle-packing](https://github.com/ocicl/rectangle-packing/blob/master/README.org)

**ocicl registry names:** `rectangle-packing`

---
