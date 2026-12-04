# Data-Structures: Spatial-Indexing

3 libraries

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

**Upstream:** [Project source](https://github.com/shamazmazum/vp-trees)

**ocicl recipes:** [vp-trees](https://github.com/ocicl/vp-trees/blob/master/README.org)

**ocicl registry names:** `vp-trees`

---
