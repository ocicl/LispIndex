# Graphics: Plotting

10 libraries

---

## eazy-gnuplot

**System Name:** `eazy-gnuplot`

**Purpose:** Lispy interface to Gnuplot for plotting.

**Why Use It:**
- **Structure-less**: No CFFI, CLOS, or structures
- **Stream-based**: Prints data to streams for gnuplot
- **Lispy Syntax**: Keywords and lists for gnuplot options
- **Auto-detection**: Guesses terminal from pathname
- **Multiplot Support**: Multiple plots in one figure
- **Fitting**: Function fitting capabilities
- **Flexible**: Any gnuplot command can be printed
- **Well-Documented**: Cookbook with examples

**Best For:** Creating plots and charts from Lisp data.

**Note:** Modern, idiomatic Lisp interface to gnuplot.

**ocicl recipes:** [eazy-gnuplot](https://github.com/ocicl/eazy-gnuplot/blob/master/README.org)

**ocicl registry names:** `eazy-gnuplot`

---


## vgplot

**System Name:** `vgplot`

**Purpose:** Interface to gnuplot for plotting and visualization.

**Why Use It:**
- **Gnuplot Backend**: Uses gnuplot for rendering
- **Interactive**: Display plots interactively
- **2D and 3D**: Support for both 2D and 3D plots
- **Multiple Formats**: Export to various image formats
- **GPL License**: Free software
- **LTK Integration**: Uses LTK for some features

**Best For:** Quick plotting and data visualization.

**Note:** Alternative gnuplot interface; compare with eazy-gnuplot.

**ocicl recipes:** [vgplot](https://github.com/ocicl/vgplot/blob/master/README.org)

**ocicl registry names:** `vgplot`

---


## clgplot

**System Name:** `clgplot`

**Purpose:** Gnuplot front-end for Common Lisp plotting and visualization.

**Why Use It:**
- **Easy Plotting**: Simple interface for 2D and 3D plots
- **Multiple Formats**: Output to PNG, PDF, EPS formats
- **Rich Features**: Histograms, surface plots, multiplots
- **Gnuplot Power**: Full Gnuplot capabilities from Lisp

**Best For:** Data visualization, scientific plotting, graph generation.

**Note:** Requires Gnuplot 4 or higher installed. MIT license.

**ocicl recipes:** [clgplot](https://github.com/ocicl/clgplot/blob/master/README.org)

**ocicl registry names:** `clgplot`

---


## clnuplot

**System Name:** `clnuplot`

**Purpose:** Common Lisp interface to GNUPlot for plotting and visualization.

**Why Use It:**
- **GNUPlot Integration**: Control GNUPlot from Common Lisp
- **Plotting**: Generate 2D and 3D plots programmatically
- **ROC Curves**: Built-in support for ROC curve generation
- **Data Visualization**: Visualize mathematical and statistical data
- **Shell Interface**: Uses trivial-shell to communicate with GNUPlot

**Best For:** Scientific computing, data visualization, statistics, mathematical plotting.

**Note:** MIT License.

**ocicl recipes:** [clnuplot](https://github.com/ocicl/clnuplot/blob/master/README.org)

**ocicl registry names:** `clnuplot`

---


## clog-plotly

**System Name:** `clog-plotly`

**Purpose:** Plotly plugin for CLOG.

**Why Use It:**
- **Data Visualization**: Interactive charts and plots in CLOG applications
- **Plotly.js Integration**: Full Plotly charting library capabilities
- **Web-Based**: Browser-rendered visualizations
- **Interactive**: Dynamic and responsive chart updates

**Best For:** Adding data visualization and charting to CLOG web applications.

**Note:** Licensed under BSD.

**ocicl recipes:** [clog-plotly](https://github.com/ocicl/clog-plotly/blob/master/README.org)

**ocicl registry names:** `clog-plotly`

---


## mra-wavelet-plot

**System Name:** `mra-wavelet-plot`

**Purpose:** Plot MRA-based wavelets with given dilation equation coefficients.

**Why Use It:**
- **Wavelet Plotting**: Visualize scaling functions and mother wavelets
- **MRA Support**: Multi-resolution analysis wavelets
- **Dilation Equations**: Work with wavelet coefficients
- **Scientific Computing**: Signal processing visualization

**Best For:** Signal processing and wavelet analysis applications needing to visualize wavelet functions.

**ocicl recipes:** [mra-wavelet-plot](https://github.com/ocicl/mra-wavelet-plot/blob/master/README.org)

**ocicl registry names:** `mra-wavelet-plot`

---


## cl-plplot

**System Name:** `cl-plplot`

**Purpose:** A CFFI based interface to the PLplot scientific plotting library.

**Why Use It:**
- **PLplot Interface**: CFFI-based interface to the PLplot scientific plotting library
- **Plot Objects**: Source files for axis, bar-graph, contour-plot and other plot objects
- **GUI Examples**: Examples combine it with cl-cffi-gtk and CommonQt
- **Updated Examples**: Lisp examples updated to match PLplot v5.11 examples

**Best For:** Scientific plotting from Lisp using PLplot.

**Upstream:** [Project source](https://github.com/HazenBabcock/cl-plplot)

**ocicl recipes:** [cl-plplot](https://github.com/ocicl/cl-plplot/blob/master/README.org)

---


## cl-vega-lite

**System Name:** `vega-lite-wip`

**Purpose:** A Common Lisp interface to Vega-Lite for data visualization.

**Why Use It:**
- **Vega-Lite Interface**: Common Lisp interface for plotting with Vega-Lite
- **Browser Rendering**: Uses the browser with hunchensocket to obtain svg and png files
- **Three API Levels**: Low-level plot specification, mid-level CLOS classes and higher-level plotting
- **Early Checks**: Uses Lisp types and assertions to check specifications before the JSON reaches the browser

**Best For:** Experimenting with grammar-of-graphics plots from Lisp.

**Note:** README describes it as work in progress and experimental.

**Upstream:** [Project source](https://github.com/digikar99/cl-vega-lite)

**ocicl recipes:** [cl-vega-lite](https://github.com/ocicl/cl-vega-lite/blob/main/README.org)

---


## plot

**System Name:** `plot`

**Purpose:** A vega-lite DSL for Common Lisp.

**Why Use It:**
- **REPL Plotting**: Text-based plotting that works in the REPL
- **Vega Output**: JavaScript visualizations rendered through Vega and Vega-Lite, built with `make-plot`
- **Data-Frame Integration**: Integrates with `data-frame`, and can also be used independently
- **Authoring Packages**: Public `geom` and `gg` packages provide high-level fragments merged into a plot specification

**Best For:** Best for visualizing data from Common Lisp, especially alongside the Lisp-Stat data-frame.

**Upstream:** [Project source](https://github.com/Lisp-Stat/plot)

**ocicl recipes:** [plot](https://github.com/ocicl/plot/blob/master/README.org)

**ocicl registry names:** `plot`

---


## quick-plot

**System Name:** `quick-plot`

**Purpose:** A Grammar of Graphics plotting library for Common Lisp.

**Upstream:** [Project source](https://github.com/Lisp-Stat/quick-plot)

**ocicl recipes:** [quick-plot](https://github.com/ocicl/quick-plot/blob/main/README.org)

---
