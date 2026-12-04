# AI: Machine-Learning

12 libraries

---

## clml

**System Name:** `clml` (CL Machine Learning)

**Purpose:** Machine learning library for Common Lisp.

**Why Use It:**
- **Machine Learning**: Comprehensive ML algorithms
- **Data Analysis**: Statistical and data analysis tools
- **Algorithms**: Various ML algorithms implemented
- **Sample Data**: Includes sample datasets
- **Documentation**: Well-documented API

**Best For:** Machine learning and data science projects in Common Lisp.

**ocicl recipes:** [clml](https://github.com/ocicl/clml/blob/master/README.org)

**Additional ASDF systems:** `fork-future`, `future`, `clml.association-rule`, `clml.blas`, `f2cl-lib`, `clml.classifiers`, `clml.clustering`, `clml.data`, `clml.data.r-datasets`, `clml.decision-tree`, `clml.graph`, `clml.hjs`, `clml.lapack`, `clml.nearest-search`, `clml.nonparametric`, `clml.numeric`, `clml.pca`, `clml.som`, `clml.statistics`, `clml.statistics.rand`, `clml.svm`, `clml.text`, `clml.time-series`, `clml.utility`

**ocicl registry names:** `clml`, `clml.association-rule`, `clml.blas`, `clml.classifiers`, `clml.clustering`, `clml.data`, `clml.data.r-datasets`, `clml.decision-tree`, `clml.graph`, `clml.hjs`, `clml.lapack`, `clml.nearest-search`, `clml.nonparametric`, `clml.numeric`, `clml.pca`, `clml.som`, `clml.statistics`, `clml.statistics.rand`, `clml.svm`, `clml.text`, `clml.time-series`, `clml.utility`, `f2cl-lib`, `fork-future`, `future`

---


## cl-association-rules

**System Name:** `cl-association-rules`

**Purpose:** Implementation of the Apriori algorithm for mining association rules from transaction datasets.

**Why Use It:**
- **Apriori Algorithm**: Classic association rule mining with configurable support and confidence
- **Simple API**: Single function takes dataset and returns mined rules
- **Customizable Equality**: Use any equality operator (default equalp) for comparing items
- **Rule Structures**: Returns rules with pretuple, posttuple, support, and confidence fields
- **Portable**: Works on SBCL, ECL, CCL, ABCL, and CLISP

**Best For:** Market basket analysis, recommendation systems, pattern discovery in transaction data, and data mining applications.

**Note:** MIT license. Depends only on standard CL. Test framework uses prove. Future plans include FP-Growth algorithm.

**ocicl recipes:** [cl-association-rules](https://github.com/ocicl/cl-association-rules/blob/master/README.org)

**ocicl registry names:** `cl-association-rules`

---


## cl-bayesnet

**System Name:** `cl-bayesnet`

**Purpose:** Bayesian Network inference engine with join-tree and arithmetic circuit compilation.

**Why Use It:**
- **Two Compilation Methods**: Join-tree for quick compile or arithmetic circuit for fast execution
- **Extreme Performance**: Arithmetic circuits 70x faster than message passing when interpreted, 20x faster when compiled to C
- **C Code Generation**: Compile to standalone embeddable C functions with minimal footprint
- **Multiple Formats**: Load from DNE, ACE, and XMLBIF formats
- **No Dependencies**: Generated C code has zero library dependencies
- **Simple Query API**: Easy probability calculation given evidence

**Best For:** Embedded systems needing probabilistic reasoning, high-performance inference engines, and deploying Bayesian networks with minimal footprint.

**Note:** LLGPL license. Compilation to C/Java/pure Lisp possible. Depends on S-XML, trivial-shell, and CFFI (optional). Slower compilation but much faster execution than alternatives.

**ocicl recipes:** [cl-bayesnet](https://github.com/ocicl/cl-bayesnet/blob/master/README.org)

**ocicl registry names:** `cl-bayesnet`

---


## cl-libsvm

**System Name:** `cl-libsvm`

**Purpose:** Common Lisp wrapper for LIBSVM support vector machine library.

**Why Use It:**
- **Machine Learning**: SVM classification and regression
- **Training**: Train SVM models on datasets
- **Prediction**: Make predictions with trained models

**Best For:** Machine learning, classification, pattern recognition.

**Note:** Interface to LIBSVM library.

**ocicl recipes:** [cl-libsvm](https://github.com/ocicl/cl-libsvm/blob/master/README.org)

---


## cl-id3

**System Name:** `cl-id3`

**Purpose:** ID3 machine learning algorithm implementation for decision trees.

**Why Use It:**
- **Decision Trees**: Generate decision trees from examples
- **Classifier Generation**: Build classification functions
- **Discrete Variables**: Works with discrete-valued attributes
- **Training & Prediction**: Both tree building and classification

**Best For:** Machine learning, classification, decision trees, AI.

**Note:** Classic ID3 algorithm by R. Quinlan. Handles missing variables.

**ocicl recipes:** [cl-id3](https://github.com/ocicl/cl-id3/blob/master/README.org)

**ocicl registry names:** `cl-id3`

---


## cl-mlep

**System Name:** `mlep`

**Purpose:** Common Lisp Machine Learning library for Educational Purposes.

**Why Use It:**
- **Educational Focus**: Tutorial-style documentation for learning ML concepts
- **Implementation Independent**: Works across different Common Lisp implementations
- **Easy to Use**: Simple API for intermediate programmers
- **Minimal Dependencies**: Core library runs with just ASDF
- **Extended Algorithms**: mlep-add package provides additional algorithms with dependencies

**Best For:** Learning machine learning, educational projects, simple ML experiments.

**Note:** MIT License.

**ocicl recipes:** [cl-mlep](https://github.com/ocicl/cl-mlep/blob/master/README.org)

**Additional ASDF systems:** `mlep-add`

**ocicl registry names:** `mlep`, `mlep-add`

---


## cl-svm

**System Name:** `cl-svm`

**Purpose:** Support Vector Machine implementation.

**Why Use It:**
- **Machine Learning**: SVM classifier implementation
- **Binary Classification**: Two-class classification problems
- **Kernel Methods**: Support for different kernel functions
- **Training**: Train SVM models from data
- **Prediction**: Classify new data points

**Best For:** Machine learning, classification problems, pattern recognition, data mining.

**Note:** Communist License. By Red Daly.

**ocicl recipes:** [cl-svm](https://github.com/ocicl/cl-svm/blob/master/README.org)

**ocicl registry names:** `cl-svm`

---


## cl-online-learning

**System Name:** `cl-online-learning`

**Purpose:** Collection of machine learning algorithms for online linear classification.

**Why Use It:**
- **Multiple Algorithms**: Perceptron, AROW, SCW-I, Logistic Regression
- **Multiclass Support**: One-vs-rest and one-vs-one strategies
- **Sparse Data**: Efficient handling of high-dimensional sparse features
- **Command Line Tools**: Roswell scripts for standalone use
- **Model Persistence**: Save and restore trained models
- **LIBSVM Compatible**: Read LIBSVM format datasets

**Best For:** Online learning, text classification, incremental training, streaming data.

**Note:** MIT License. Well-tested with comprehensive examples.

**ocicl recipes:** [cl-online-learning](https://github.com/ocicl/cl-online-learning/blob/master/README.org)

**ocicl registry names:** `cl-online-learning`

---


## cl-random-forest

**System Name:** `cl-random-forest`

**Purpose:** Implementation of Random Forest for multiclass classification and univariate regression.

**Why Use It:**
- **High Performance**: Faster than scikit-learn and ranger on benchmarks
- **Global Refinement**: Implements CVPR2015 Random Forest refinement
- **Parallel Processing**: Supports parallelized training and prediction
- **Global Pruning**: Compact model generation
- **Excellent Accuracy**: 98.29% on MNIST, outperforming Python/R implementations

**Best For:** Machine learning classification, regression tasks, high-accuracy predictions, large datasets.

**Note:** Requires cl-online-learning. Superior performance to major implementations in speed and accuracy.

**ocicl recipes:** [cl-random-forest](https://github.com/ocicl/cl-random-forest/blob/master/README.org)

**ocicl registry names:** `cl-random-forest`

---


## clusters

**System Name:** `clusters`

**Purpose:** Clustering algorithms including K-means, PAM, and CLARANS.

**Why Use It:**
- **Multiple Algorithms**: K-means, PAM (k-medoids), CLARANS
- **Parallel Processing**: Uses lparallel for performance
- **Flexible Metrics**: Euclidean and custom distance functions
- **Well-documented**: Comprehensive documentation

**Best For:** Machine learning, data analysis, pattern recognition, unsupervised learning.

**Note:** BSD simplified license. Modern clustering library for CL.

**ocicl recipes:** [clusters](https://github.com/ocicl/clusters/blob/master/README.org)

**ocicl registry names:** `clusters`

---


## libsvm

**System Name:** `cl-libsvm-format`

**Purpose:** Fast LibSVM data format reader for machine learning datasets.

**Why Use It:**
- **LibSVM Format**: Parse LibSVM sparse format data files
- **Fast Reading**: Optimized parser for large datasets
- **Machine Learning**: Read SVM training/test data
- **Sparse Data**: Efficient handling of sparse feature vectors

**Best For:** Machine learning, SVM applications, sparse data processing.

**Note:** MIT license.

---


## mgl

**System Name:** `mgl`

**Purpose:** Machine learning library for neural networks, Boltzmann machines, Gaussian processes.

**Why Use It:**
- **Neural Networks**: Backpropagation neural networks, deep learning
- **Boltzmann Machines**: RBMs, deep belief networks
- **Gaussian Processes**: GP regression and classification
- **Optimization**: Gradient descent, conjugate gradient
- **NLP Support**: Natural language processing utilities
- **CUDA Support**: GPU acceleration via mgl-mat
- **Documentation**: Extensive PAX documentation

**Best For:** Machine learning research, deep learning, statistical modeling.

**ocicl recipes:** [mgl](https://github.com/ocicl/mgl/blob/master/README.org)

**ocicl registry names:** `mgl`

---
