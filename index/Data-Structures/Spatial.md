# Data-Structures: Spatial

4 libraries

---

## grid-formation

**System Name:** `grid-formation`

**Purpose:** Simple cellular grid formations and algorithms.

**Why Use It:**
- **Grid Data Structures**: Pre-built cellular grid representations
- **Grid Algorithms**: Common operations on grid-based data
- **Game Development**: Foundation for tile-based games and simulations
- **Pathfinding Ready**: Suitable for A* and other grid-based pathfinding

**Best For:** Tile-based games, cellular automata, grid-based simulations, roguelikes.

**Note:** MIT license.

**ocicl recipes:** [grid-formation](https://github.com/ocicl/grid-formation/blob/master/README.org)

**ocicl registry names:** `grid-formation`

---


## kdtree-jk

**System Name:** `kdtree-jk`

**Purpose:** Efficient K-D tree implementation for N-dimensional spatial search.

**Why Use It:**
- **Block Arrays**: Uses block arrays instead of linked structures for minimal consing
- **Fast Partitioning**: In-place balancing with Wirth's median partition method
- **O(log N) Operations**: Logarithmic insertion and search time
- **No Dependencies**: Pure Common Lisp implementation
- **Lat/Lon Support**: Includes KDTREE-JK/LATLON for geographic coordinates
- **Configurable Precision**: Default double-float, easily customizable

**Best For:** Spatial indexing, nearest-neighbor search, geographic data, point cloud processing.

**Note:** Pure Common Lisp, no dependencies.

**ocicl recipes:** [kdtree-jk](https://github.com/ocicl/kdtree-jk/blob/master/README.org)

**ocicl registry names:** `kdtree-jk`

---


## quad-tree

**System Name:** `quad-tree`

**Purpose:** Mirror of https://git.mfiano.net/mfiano/quad-tree.

**Upstream:** [Project source](https://github.com/mfiano/quad-tree)

**ocicl recipes:** [quad-tree](https://github.com/ocicl/quad-tree/blob/master/README.org)

**ocicl registry names:** `quad-tree`

---


## vp-trees

**System Name:** `vp-trees`

**Purpose:** Vantage point trees for Common Lisp.

**Why Use It:**
- **Vantage Point Trees**: Implements the vantage point tree data structure
- **Near Neighbors**: Fixed-radius near neighbor searches in a metric space
- **Custom Metric**: `make-vp-tree` takes your points and a distance function
- **Search Speed**: O(log N) in the best case per the README

**Best For:** Best for radius searches over points in any metric space.

**Upstream:** [Project source](https://github.com/shamazmazum/vp-trees)

**ocicl recipes:** [vp-trees](https://github.com/ocicl/vp-trees/blob/master/README.org)

**ocicl registry names:** `vp-trees`

---
