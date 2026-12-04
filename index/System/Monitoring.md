# System: Monitoring

5 libraries

---

## machine-state

**System Name:** `machine-state`

**Purpose:** Retrieve machine state information like CPU time, memory usage, system stats.

**Why Use It:**
- **Cross-Platform**: Works on Windows, macOS, Linux, BSD
- **System Metrics**: CPU, memory, process stats
- **Real-Time**: Monitor live system state

**Best For:** System monitoring, performance profiling, resource tracking.

**Note:** By Yukari Hafner. Optional OpenGL extension. zlib license.

**ocicl recipes:** [machine-state](https://github.com/ocicl/machine-state/blob/master/README.org)

**Additional ASDF systems:** `machine-state/opengl`

**ocicl registry names:** `machine-state`

---


## prometheus-gc

**System Name:** `prometheus-gc`

**Purpose:** Prometheus collector for Common Lisp implementation garbage collector.

**Why Use It:**
- **GC Metrics**: Export garbage collection statistics to Prometheus
- **Monitoring**: Track memory and GC performance in production
- **SBCL Support**: Implementation-specific GC metrics
- **Prometheus Integration**: Standard Prometheus exposition format
- **40ants System**: Part of the 40ants ecosystem
- **Production Ready**: Monitor application health in deployment
- **Unlicense**: Public domain dedication

**Best For:** Production applications using Prometheus for monitoring, performance analysis, or debugging memory issues in deployed systems.

**ocicl recipes:** [prometheus-gc](https://github.com/ocicl/prometheus-gc/blob/master/README.org)

**ocicl registry names:** `prometheus-gc`

---


## prometheus.cl

**System Name:** `prometheus`

**Purpose:** Prometheus.io Client.

**Why Use It:**
- **Metrics Export**: Standard Prometheus metrics (counter, gauge, histogram, summary)
- **Thread-Safe**: Concurrent metric updates via bordeaux-threads
- **Quantile Estimation**: Built-in quantile estimator for summaries
- **Registry System**: Organize metrics with registries
- **Timing Support**: Built-in timing utilities
- **Labels**: Full support for metric labels
- **Buckets**: Configurable histogram buckets
- **MIT License**: Permissive licensing

**Best For:** Applications requiring Prometheus monitoring, microservices, or any production system needing observability and metrics collection.

**ocicl recipes:** [prometheus.cl](https://github.com/ocicl/prometheus.cl/blob/master/README.org)

**Additional ASDF systems:** `prometheus.formats.text`, `prometheus.exposers.hunchentoot`, `prometheus.collectors.sbcl`, `prometheus.collectors.process`, `prometheus.pushgateway`

**ocicl registry names:** `prometheus`, `prometheus.collectors.process`, `prometheus.collectors.sbcl`, `prometheus.exposers.hunchentoot`, `prometheus.formats.text`, `prometheus.pushgateway`

---


## Opsis

**System Names:** `opsis`, `opsis/conditions`, `opsis/vigil`

**Purpose:** Condition-based observability for Common Lisp. Libraries signal structured events. Applications decide what to do with them.

**Upstream:** [Project source](https://github.com/quasi/opsis)

**ocicl recipes:** [Opsis](https://github.com/ocicl/Opsis/blob/main/README.org)

**ocicl registry names:** `opsis`, `opsis/conditions`, `opsis/vigil`

---


## ryeboy

**System Name:** `ryeboy`

**Purpose:** A Common Lisp Riemann client - https://github.com/aphyr/riemann.

**Upstream:** [Project source](https://github.com/AeroNotix/ryeboy)

**ocicl recipes:** [ryeboy](https://github.com/ocicl/ryeboy/blob/master/README.org)

---
