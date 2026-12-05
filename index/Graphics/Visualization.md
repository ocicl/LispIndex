# Graphics: Visualization

4 libraries

---

## draw-cons-tree

**System Name:** `draw-cons-tree`

**Purpose:** Draw cons trees in ASCII-art style.

**Why Use It:**
- **Visualization**: Visualize cons tree structures
- **ASCII Art**: ASCII art output of cons trees
- **Structure Sharing**: Detects sharing with `*print-circle*`
- **Configurable**: Adjust width, prefix, drawing mode
- **Debugging**: Draws data structures for inspection

**Best For:** Visualizing and understanding cons tree structures.

**ocicl recipes:** [draw-cons-tree](https://github.com/ocicl/draw-cons-tree/blob/master/README.org)

**ocicl registry names:** `draw-cons-tree`

---


## cl-tulip-graph

**System Name:** `cl-tulip-graph`

**Purpose:** Graph generator producing files for Tulip graph visualizer.

**Why Use It:**
- **Graph Export**: Generate Tulip-format graph files
- **Visualization**: Prepare graphs for Tulip visualizer
- **Graph Data**: Create nodes and edges programmatically
- **Format Support**: Tulip file format output

**Best For:** Graph visualization, network analysis, data visualization, graph research.

**Note:** LLGPL license. By Eugene Zaikonnikov. Outputs graphs for Tulip visualization tool.

**ocicl recipes:** [cl-tulip-graph](https://github.com/ocicl/cl-tulip-graph/blob/master/README.org)

**ocicl registry names:** `cl-tulip-graph`

---


## cytoscape-clj

**System Name:** `cytoscape-clj`

**Purpose:** A cytoscape widget for Common Lisp Jupyter.

**Why Use It:**
- **Graph Visualization**: Interactive network graphs in Jupyter notebooks
- **Cytoscape.js**: Full Cytoscape.js graph library in Jupyter
- **Jupyter Integration**: Designed for common-lisp-jupyter
- **Layout Algorithms**: Multiple graph layout options
- **Context Menus**: Interactive graph manipulation

**Best For:** Visualizing networks and graphs in Jupyter notebooks.

**Note:** Licensed under MIT. Author: Tarn W. Burton.

**ocicl recipes:** [cytoscape-clj](https://github.com/ocicl/cytoscape-clj/blob/master/README.org)

**ocicl registry names:** `cytoscape-clj`

---


## mandelascii

**System Name:** `mandelascii`

**Purpose:** A fast, multithreaded ascii art mandelbrot zoomer in common lisp.

**Why Use It:**
- **Realtime Zoomer**: A realtime ASCII Mandelbrot zoomer in Common Lisp for SBCL
- **Multithreaded**: Spawns n threads per frame and joins them
- **Typed Fast Paths**: README describes selective type declarations for raw speed on SBCL

**Best For:** Exploring the Mandelbrot set in a terminal or studying SBCL performance tuning.

**Note:** Targets SBCL.

**Upstream:** [Project source](https://github.com/bonkzwonil/mandelascii)

**ocicl recipes:** [mandelascii](https://github.com/ocicl/mandelascii/blob/main/README.org)

**ocicl registry names:** `mandelascii`

---
