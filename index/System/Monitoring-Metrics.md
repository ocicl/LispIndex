# System: Monitoring-Metrics

8 libraries

---

## cl-opentelemetry

**System Name:** `cl-opentelemetry`

**Purpose:** OpenTelemetry tracing implementation for distributed observability.

**Why Use It:**
- **HTTP/JSON**: Send traces to OpenTelemetry collectors
- **Context-Based**: Structured trace and span management
- **Condition Handling**: Automatic error capture in traces
- **Background Sending**: Optional async trace submission
- **Customizable**: Extensible protocol for specialized behavior
- **Uptrace Tested**: Verified with Uptrace collector

**Best For:** Distributed tracing, microservices monitoring, application observability.

**Note:** MIT License. Tested with Uptrace, requires HTTP client and JSON encoder.

**ocicl recipes:** [cl-opentelemetry](https://github.com/ocicl/cl-opentelemetry/blob/master/README.org)

**ocicl registry names:** `cl-opentelemetry`

---


## cl-statsd

**System Name:** `cl-statsd`

**Purpose:** StatsD client for sending metrics to StatsD servers.

**Why Use It:**
- **Metric Types**: Counter, timing, gauge, set operations
- **Fast**: High-throughput metric sending
- **Client Types**: Sync, async, capture, null clients
- **Pipelining**: Batch metrics for efficiency
- **Error Handling**: Configurable error strategies
- **Throttling**: Async client with queue threshold protection

**Best For:** Application monitoring, performance metrics, observability, production systems.

**Note:** MIT License. Compatible with Graphite/StatsD ecosystem.

**ocicl recipes:** [cl-statsd](https://github.com/ocicl/cl-statsd/blob/master/README.org)

**ocicl registry names:** `cl-statsd`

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
- **Health Monitoring**: Monitor application health in deployment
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

**Why Use It:**
- **Condition-based Events**: `emit` is a thin wrapper around `cl:signal` that carries structured events
- **Library Side**: Libraries depend only on `opsis/conditions`, which has zero external dependencies
- **Application Sinks**: Applications choose sinks with `with-observability` to format, filter and route events
- **Correlation IDs**: `with-correlation` gives all events in a scope the same ID
- **Rich Payloads**: Event data is a plist of arbitrary Lisp objects, not pre-formatted strings

**Best For:** Library authors who want to signal observability events and leave output decisions to the application.

**Upstream:** [Project source](https://github.com/quasi/opsis)

**ocicl recipes:** [Opsis](https://github.com/ocicl/Opsis/blob/main/README.org)

**ocicl registry names:** `opsis`, `opsis/conditions`, `opsis/vigil`

---


## reblocks-prometheus

**System Name:** `reblocks-prometheus`

**Purpose:** Prometheus metrics integration for the Reblocks web framework.

**Why Use It:**
- **Prometheus Metrics**: Gathers application metrics in Prometheus format
- **Metrics Route**: The `reblocks-prometheus:metrics` macro defines a route you add to the app's route list

**Best For:** Reblocks applications that need to expose metrics to Prometheus.

**Upstream:** [Project source](https://github.com/40ants/reblocks-prometheus)

**ocicl recipes:** [reblocks-prometheus](https://github.com/ocicl/reblocks-prometheus/blob/master/README.org)

**ocicl registry names:** `reblocks-prometheus`

---


## ryeboy

**System Name:** `ryeboy`

**Purpose:** A Common Lisp Riemann client - https://github.com/aphyr/riemann.

**Why Use It:**
- **Riemann Client**: Common Lisp client to Riemann
- **Sending Events**: `send-event` and `send-events` send events with tags, attrs, service and state
- **Querying**: `query` runs Riemann queries on a connection

**Best For:** Sending events to and querying a Riemann monitoring server from Lisp.

**Upstream:** [Project source](https://github.com/AeroNotix/ryeboy)

**ocicl recipes:** [ryeboy](https://github.com/ocicl/ryeboy/blob/master/README.org)

---
