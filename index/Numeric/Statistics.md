# Numeric: Statistics

14 libraries

---

## cl-mathstats

**System Name:** `cl-mathstats`

**Purpose:** Collection of mathematical and statistical routines.

**Why Use It:**
- **Math Utilities**: Various mathematical routines
- **Statistics**: Statistical computation functions

**Best For:** Mathematical and statistical computation when you need specific routines.

**Note:** Unmaintained. Consider modern alternatives for new projects.

**ocicl recipes:** [cl-mathstats](https://github.com/ocicl/cl-mathstats/blob/master/README.org)

**ocicl registry names:** `cl-mathstats`

---


## cl-ana

**System Name:** `cl-ana`

**Purpose:** Data analysis framework for small and large datasets.

**Why Use It:**
- **Data Tables**: HDF5, CSV, ntuple, plist table support
- **Binned Analysis**: Histogram and binned data analysis
- **Visualization**: Plotting and visualization tools
- **Dependency-Oriented**: Advanced programming model
- **Modular**: Reusable components
- **Generic Functions**: Extensible via CLOS
- **GPL License**: Free software
- **Scientific**: Designed for scientific computing

**Best For:** Scientific data analysis, physics, large dataset processing.

**Note:** Similar goals to Python's SciPy/pandas but for Common Lisp.

**ocicl recipes:** [cl-ana](https://github.com/ocicl/cl-ana/blob/master/README.org)

**Additional ASDF systems:** `cl-ana.array-utils`, `cl-ana.binary-tree`, `cl-ana.calculus`, `cl-ana.clos-utils`, `cl-ana.columnar-table`, `cl-ana.csv-table`, `cl-ana.error-propogation`, `cl-ana.file-utils`, `cl-ana.fitting`, `cl-ana.functional-utils`, `cl-ana.generic-math`, `cl-ana.gnuplot-interface`, `cl-ana.gsl-cffi`, `cl-ana.hash-table-utils`, `cl-ana.hdf-cffi`, `cl-ana.hdf-table`, `cl-ana.hdf-typespec`, `cl-ana.hdf-utils`, `cl-ana.histogram`, `cl-ana.int-char`, `cl-ana.linear-algebra`, `cl-ana.list-utils`, `cl-ana.lorentz`, `cl-ana.macro-utils`, `cl-ana.makeres`, `cl-ana.makeres-block`, `cl-ana.makeres-branch`, `cl-ana.makeres-graphviz`, `cl-ana.makeres-macro`, `cl-ana.makeres-progress`, `cl-ana.makeres-table`, `cl-ana.makeres-utils`, `cl-ana.map`, `cl-ana.math-functions`, `cl-ana.memoization`, `cl-ana.ntuple-table`, `cl-ana.package-utils`, `cl-ana.pathname-utils`, `cl-ana.plotting`, `cl-ana.quantity`, `cl-ana.reusable-table`, `cl-ana.serialization`, `cl-ana.spline`, `cl-ana.statistical-learning`, `cl-ana.statistics`, `cl-ana.string-utils`, `cl-ana.symbol-utils`, `cl-ana.table`, `cl-ana.table-utils`, `cl-ana.table-viewing`, `cl-ana.tensor`, `cl-ana.typed-table`, `cl-ana.typespec`

**ocicl registry names:** `cl-ana`, `cl-ana.array-utils`, `cl-ana.binary-tree`, `cl-ana.calculus`, `cl-ana.clos-utils`, `cl-ana.columnar-table`, `cl-ana.csv-table`, `cl-ana.error-propogation`, `cl-ana.file-utils`, `cl-ana.fitting`, `cl-ana.functional-utils`, `cl-ana.generic-math`, `cl-ana.gnuplot-interface`, `cl-ana.gsl-cffi`, `cl-ana.hash-table-utils`, `cl-ana.hdf-cffi`, `cl-ana.hdf-table`, `cl-ana.hdf-typespec`, `cl-ana.hdf-utils`, `cl-ana.histogram`, `cl-ana.int-char`, `cl-ana.linear-algebra`, `cl-ana.list-utils`, `cl-ana.lorentz`, `cl-ana.macro-utils`, `cl-ana.makeres`, `cl-ana.makeres-block`, `cl-ana.makeres-branch`, `cl-ana.makeres-graphviz`, `cl-ana.makeres-macro`, `cl-ana.makeres-progress`, `cl-ana.makeres-table`, `cl-ana.makeres-utils`, `cl-ana.map`, `cl-ana.math-functions`, `cl-ana.memoization`, `cl-ana.ntuple-table`, `cl-ana.package-utils`, `cl-ana.pathname-utils`, `cl-ana.plotting`, `cl-ana.quantity`, `cl-ana.reusable-table`, `cl-ana.serialization`, `cl-ana.spline`, `cl-ana.statistical-learning`, `cl-ana.statistics`, `cl-ana.string-utils`, `cl-ana.symbol-utils`, `cl-ana.table`, `cl-ana.table-utils`, `cl-ana.table-viewing`, `cl-ana.tensor`, `cl-ana.typed-table`, `cl-ana.typespec`

---


## cl-histogram

**System Name:** `cl-histogram`

**Purpose:** Create and manipulate statistical histograms.

**Why Use It:**
- **Data Analysis**: Binning and frequency distribution
- **Statistics**: Compute histogram statistics
- **Visualization**: Prepare data for plotting

**Best For:** Statistical analysis, data exploration, probability distributions.

**Note:** Histogram data structure and operations.

---


## cl-randist

**System Name:** `cl-randist`

**Purpose:** Random distributions library for Common Lisp.

**Why Use It:**
- **Statistical Distributions**: Various probability distributions
- **Random Sampling**: Generate random samples from distributions
- **Statistical Analysis**: Tools for probabilistic computations

**Best For:** Statistical computing, simulations, Monte Carlo methods, probabilistic algorithms.

**Note:** Provides common random distribution functions for scientific computing.

**ocicl recipes:** [cl-randist](https://github.com/ocicl/cl-randist/blob/master/README.org)

**ocicl registry names:** `cl-randist`

---


## cl-variates

**System Name:** `cl-variates`

**Purpose:** Portable random number generation with multiple distributions.

**Why Use It:**
- **Multiple Distributions**: Normal, uniform, exponential, and more
- **Portable**: Works across CL implementations
- **Reproducible**: Seedable random number generators
- **Statistical Quality**: High-quality random number generation

**Best For:** Statistical simulation, Monte Carlo methods, random testing, scientific computing.

**Note:** MIT license. Version 0.9.0. Production-ready random variate generation.

**ocicl recipes:** [cl-variates](https://github.com/ocicl/cl-variates/blob/master/README.org)

**ocicl registry names:** `cl-variates`

---


## distributions

**System Name:** `distributions`

**Purpose:** Collection of probabilistic distributions and related functions.

**Why Use It:**
- **Statistical Distributions**: Many probability distributions
- **Random Sampling**: Generate random variates from distributions
- **PDF/CDF**: Probability and cumulative distribution functions
- **Lisp-Stat Integration**: Part of Lisp-Stat ecosystem
- **Quantile Functions**: Inverse CDF functions

**Best For:** Statistical computing, probability theory, data science, simulations.

**Note:** MS-PL License. Part of Lisp-Stat project. Rich distribution collection.

**ocicl recipes:** [distributions](https://github.com/ocicl/distributions/blob/master/README.org)

**ocicl registry names:** `distributions`

---


## lisp-stat

**System Name:** `lisp-stat`

**Purpose:** Statistical computing environment for Common Lisp.

**Why Use It:**
- **Statistical Analysis**: Comprehensive statistical computing platform
- **Data Frames**: Built-in data frame support for data analysis
- **Distributions**: Statistical distributions and analysis functions
- **Ecosystem**: Integrates array-operations, num-utils, and more

**Best For:** Statistical analysis, data science, scientific computing, research applications.

**Note:** MS-PL license.

**ocicl recipes:** [lisp-stat](https://github.com/ocicl/lisp-stat/blob/master/README.org)

**ocicl registry names:** `lisp-stat`

---


## lhstats

**System Name:** `lhstats`

**Purpose:** Statistical functions by Larry Hunter and Jeff Shrager.

**Why Use It:**
- **Statistics**: Statistical analysis functions
- **Classic Library**: Well-established statistical tools
- **Research**: Used in computational research
- **Simple**: Straightforward statistical operations

**Best For:** Statistical analysis, data science, computational research.

**Note:** Licensed under GPLv2. Authors: Larry Hunter, Jeff Shrager. Maintainer: Matt Curtis. Version 1.01.1.

**ocicl recipes:** [lhstats](https://github.com/ocicl/lhstats/blob/master/README.org)

**ocicl registry names:** `lhstats`

---


## quantile-estimator.cl

**System Name:** `quantile-estimator`

**Purpose:** Implementation of Effective Computation of Biased Quantiles over Data Streams.

**Why Use It:**
- **Streaming Quantiles**: Compute quantiles without storing all data
- **Memory Efficient**: Approximate quantiles with bounded memory
- **Algorithm**: Based on Cormode & Muthukrishnan ICDE'05 paper
- **Statistics**: Essential for streaming analytics
- **Prometheus Support**: Used by prometheus.cl for summary metrics
- **MIT License**: Permissive licensing

**Best For:** Streaming data analysis, metrics collection, monitoring systems, or applications needing percentile calculations on large datasets.

**ocicl recipes:** [quantile-estimator.cl](https://github.com/ocicl/quantile-estimator.cl/blob/master/README.org)

**ocicl registry names:** `quantile-estimator`

---


## statistics

**System Name:** `statistics`

**Purpose:** Consolidated system of statistical functions for Common Lisp.

**Why Use It:**
- **Statistical Functions**: Comprehensive statistical operations
- **Multiple Sources**: Consolidates statistics from multiple libraries
- **Distributions**: Integration with distributions library
- **Lisp-Stat Ecosystem**: Part of Lisp-Stat project
- **Anaphoric Macros**: Convenient statistical computations
- **Num-Utils**: Numerical utilities integration
- **MS-PL License**: Microsoft Public License

**Best For:** Data analysis, statistical computing, and scientific applications requiring a comprehensive statistics library.

**ocicl recipes:** [statistics](https://github.com/ocicl/statistics/blob/master/README.org)

**ocicl registry names:** `statistics`

---


## cl-rmath

**System Name:** `cl-rmath`

**Purpose:** Common Lisp wrapper for libRmath.

**Why Use It:**
- **Autogenerated Bindings**: Simple foreign interface to the standalone R libRmath API
- **Building Block**: Meant as a base for a higher-level interface, with function names preserved
- **Package Qualifiers**: Refer to symbols with `cl-rmath` or `rmath` qualifiers rather than using the package

**Best For:** Calling R's standalone math library functions from Lisp.

**Note:** README marks it unsupported; needs libRmath installed, and random-number functions are not expected to work out of the box.

**Upstream:** [Project source](https://github.com/tpapp/cl-rmath)

**ocicl recipes:** [cl-rmath](https://github.com/ocicl/cl-rmath/blob/master/README.org)

---


## random-sampling

**System Name:** `random-sampling`

**Purpose:** Functions to generate random samples with various distributions.

**Upstream:** [Project source](https://codeberg.org/shinmera/random-sampling)

**ocicl recipes:** [random-sampling](https://github.com/ocicl/random-sampling/blob/master/README.org)

**ocicl registry names:** `random-sampling`

---


## smoothers

**System Name:** `smoothers`

**Purpose:** Statistical smoothing functions.

**Why Use It:**
- **Data Smoothers**: Provides data smoothers for Common Lisp as part of Lisp-Stat
- **Nonparametric Regression**: Targets nonparametric regression, balancing model fit against smoothing
- **Lisp-Stat Stack**: Built on lla, numerical-utilities, array-operations, alexandria and let-plus

**Best For:** Statistical work in Lisp-Stat that needs smoothing of observed data.

**Note:** Developed and tested with SBCL.

**Upstream:** [Project source](https://github.com/Lisp-Stat/smoothers)

**ocicl recipes:** [smoothers](https://github.com/ocicl/smoothers/blob/master/README.org)

**ocicl registry names:** `smoothers`

---


## stat-generics

**System Name:** `stat-generics`

**Purpose:** Generic function definitions for statistical operations.

**Upstream:** [Project source](https://github.com/Lisp-Stat/stat-generics)

**ocicl recipes:** [stat-generics](https://github.com/ocicl/stat-generics/blob/main/README.org)

**ocicl registry names:** `stat-generics`

---
