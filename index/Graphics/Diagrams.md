# Graphics: Diagrams

5 libraries

---

## cl-dot

**System Name:** `cl-dot`

**Purpose:** Generate GraphViz dot format output from Lisp data.

**Why Use It:**
- **GraphViz Integration**: Generate .dot files for graph visualization
- **Arbitrary Data**: Convert any Lisp data to graphs
- **Simple API**: Easy graph generation from Lisp structures
- **Visualization**: Create diagrams and visualizations programmatically

**Best For:** Generating graph visualizations from program data structures.

**ocicl recipes:** [cl-dot](https://github.com/ocicl/cl-dot/blob/master/README.org)

**ocicl registry names:** `cl-dot`

---


## dml

**System Name:** `dml`

**Purpose:** Diagram Make Language for Common Lisp.

**Why Use It:**
- **Diagram Generation**: Create diagrams programmatically
- **Graph Support**: Node and edge graph structures
- **Sequence Diagrams**: Generate sequence diagrams
- **Cairo Backend**: Uses cl-cairo2 for rendering
- **DSL**: Domain-specific language for diagrams

**Best For:** UML diagrams, sequence diagrams, graph visualization, documentation.

**Note:** MIT License. By cuic. Uses donuts and cl-cairo2.

**ocicl recipes:** [dml](https://github.com/ocicl/dml/blob/master/README.org)

**ocicl registry names:** `dml`

---


## donuts

**System Name:** `donuts`

**Purpose:** Graph DSL and Graphviz interface for Common Lisp.

**Why Use It:**
- **Graphviz Interface**: Generate Graphviz DOT format
- **Graph DSL**: Domain-specific language for graphs
- **Nodes & Edges**: Programmatic graph construction
- **HTML-Like Labels**: Support for complex labels
- **Shell Integration**: Execute Graphviz commands
- **DOT Output**: Generate DOT files for visualization

**Best For:** Graph visualization, network diagrams, flowcharts, DOT generation.

**Note:** MIT License. By Takaya OCHIAI. Requires Graphviz system installed.

**ocicl recipes:** [donuts](https://github.com/ocicl/donuts/blob/master/README.org)

**ocicl registry names:** `donuts`

---


## s-dot2

**System Name:** `s-dot2`

**Purpose:** Generates Graphviz DOT graphs from Lisp data.

**Upstream:** [Project source](https://notabug.org/cage/s-dot2)

**ocicl recipes:** [s-dot2](https://github.com/ocicl/s-dot2/blob/master/README.org)

**ocicl registry names:** `s-dot2`

---


## s-graphviz

**System Name:** `s-graphviz`

**Purpose:** An s-expression representation of GraphViz DOT Language.

**Why Use It:**
- **S-Expression DOT**: S-expression presentation of the GraphViz DOT language
- **Full DOT Compatibility**: Aims for full compatibility with original DOT syntax
- **Two Functions**: `format-graph` and `render-graph` are the exported functions

**Best For:** Generating GraphViz graphs from Lisp data instead of writing DOT text.

**Upstream:** [Project source](https://github.com/jingtaozf/s-graphviz)

**ocicl recipes:** [s-graphviz](https://github.com/ocicl/s-graphviz/blob/master/README.org)

**ocicl registry names:** `s-graphviz`

---
