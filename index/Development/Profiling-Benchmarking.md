# Development: Profiling-Benchmarking

8 libraries

---

## cl-flamegraph

**System Name:** `flamegraph`

**Purpose:** Generate flamegraph profiling data for performance analysis.

**Why Use It:**
- **Performance Visualization**: Find hotspots in code through flamegraph diagrams
- **Multiple Outputs**: Generate text format for flamegraph.pl or upload to Speedscope
- **SBCL Integration**: Uses SBCL's statistical profiler for sampling

**Best For:** Performance profiling, optimization, bottleneck identification.

**Note:** No explicit license in README.

**ocicl recipes:** [cl-flamegraph](https://github.com/ocicl/cl-flamegraph/blob/master/README.org)

**ocicl registry names:** `flamegraph`

---


## cl-performance-tuning-helper

**System Name:** `cl-performance-tuning-helper`

**Purpose:** Simple performance tuning helper toolbox for Common Lisp.

**Why Use It:**
- **CLOAD**: Compile and load files conveniently
- **ASMOUT**: Save disassembly output to files
- **PERFORMANCE**: Repeat execution with timing
- **Debugger Control**: Optional debugger invocation on errors
- **Loop Access**: Access iteration count in performance tests
- **Simple API**: Easy-to-use helper functions

**Best For:** Performance optimization, benchmarking, profiling, debugging.

**Note:** MIT License. Simple but effective tuning utilities.

**ocicl recipes:** [cl-performance-tuning-helper](https://github.com/ocicl/cl-performance-tuning-helper/blob/master/README.org)

**ocicl registry names:** `cl-performance-tuning-helper`

---


## lparallel-bench

**System Name:** `lparallel-bench`

**Purpose:** Benchmarks for lparallel.

**Why Use It:**
- **Performance Testing**: Benchmark lparallel performance
- **Comparison Tool**: Compare parallel vs sequential performance
- **Optimization**: Identify performance characteristics
- **Profiling**: SBCL-specific profiling support

**Best For:** Performance analysis, benchmarking parallel code, optimization tuning.

**Note:** BSD license.

---


## metering

**System Name:** `metering`

**Purpose:** Portable Code Profiling Tool.

**Why Use It:**
- **Profiling**: Profile function execution time
- **Performance**: Measure code performance
- **Portable**: Works across implementations
- **Function Metering**: Monitor specific functions
- **Time Measurement**: Accurate timing measurements
- **Call Counting**: Count function invocations
- **No Dependencies**: Pure Common Lisp

**Best For:** Performance profiling, identifying bottlenecks, optimization work, or understanding code execution patterns.

**ocicl recipes:** [metering](https://github.com/ocicl/metering/blob/master/README.org)

**ocicl registry names:** `metering`

---


## the-cost-of-nothing

**System Name:** `the-cost-of-nothing`

**Purpose:** Determine the cost of things in Common Lisp.

**Why Use It:**
- **Benchmarking**: Macros and functions for measuring run time of Common Lisp code
- **Execution Time**: `benchmark` returns the execution time of an expression in seconds as a double-float
- **Lightweight Monitoring**: Also provides lightweight monitoring
- **Predefined Benchmarks**: Measures the cost of certain actions on a given platform and implementation

**Best For:** Measuring how long Lisp expressions take and what basic operations cost on your implementation.

**Upstream:** [Project source](https://github.com/marcoheisig/the-cost-of-nothing)

**ocicl recipes:** [the-cost-of-nothing](https://github.com/ocicl/the-cost-of-nothing/blob/master/README.org)

**ocicl registry names:** `the-cost-of-nothing`

---


## tracer

**System Name:** `tracer`

**Purpose:** Tracing profiler for Common Lisp.

**Why Use It:**
- **Tracing Profiler**: Records actual call sequences, optionally with input and output arguments
- **Chrome Viewer**: Output suitable for Chrome's Tracing Viewer at chrome://tracing
- **Drop-In**: No changes to the profiled project's code are needed
- **With-Tracing**: `with-tracing` takes a list of functions or package names to trace and a body
- **All Threads**: Collects traces from all running threads

**Best For:** Profiling the call sequences of an SBCL program and viewing them in Chrome's trace viewer.

**Note:** Works only on SBCL, was tested only on SBCL 1.5.0, and the interface is unstable.

**Upstream:** [Project source](https://github.com/TeMPOraL/tracer)

**ocicl recipes:** [tracer](https://github.com/ocicl/tracer/blob/master/README.org)

**ocicl registry names:** `tracer`

---


## trivial-benchmark

**System Name:** `trivial-benchmark`

**Purpose:** Tiny Common Lisp library to do some quick benchmark tests.

**Upstream:** [Project source](https://codeberg.org/shinmera/trivial-benchmark)

**ocicl recipes:** [trivial-benchmark](https://github.com/ocicl/trivial-benchmark/blob/master/README.org)

**ocicl registry names:** `trivial-benchmark`

---


## trivial-time

**System Name:** `trivial-time`

**Purpose:** Portable timing and benchmarking for CL code.

**Why Use It:**
- **Portable Timing**: Gets timing stats for a piece of code portably
- **with-time Macro**: Exposes stats through `with-time` so you can write your own `time`
- **Benchmark Macro**: `benchmark` supports quick benchmarking of a code fragment
- **Readable Output**: Prints `time` results in a format the author finds prettier than implementation listings

**Best For:** Best for timing and benchmarking code consistently across Lisp implementations.

**Upstream:** [Project source](https://github.com/aartaka/trivial-time)

**ocicl recipes:** [trivial-time](https://github.com/ocicl/trivial-time/blob/master/README.org)

**ocicl registry names:** `trivial-time`

---
