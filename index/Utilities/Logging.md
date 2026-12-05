# Utilities: Logging

19 libraries

---

## a-cl-logger

**System Name:** `a-cl-logger`

**Purpose:** Context-sensitive logging library with structured logging support.

**Why Use It:**
- **Structured Logging**: Log more than just strings - JSON, objects, etc.
- **Context Sensitive**: Use dynamic context to enrich log data
- **Logstash Integration**: Native support for node-logstash
- **SLIME Integration**: Objects printed as inspectable presentations in REPL
- **Robust Error Handling**: Errors in logging don't cause application errors
- **Multiple Outputs**: Log to local files, streams, or remote services

**Best For:** Applications requiring structured logging, especially those integrating with log aggregation services like Logstash.

**ocicl recipes:** [a-cl-logger](https://github.com/ocicl/a-cl-logger/blob/master/README.org)

**ocicl registry names:** `a-cl-logger`

---


## cl-syslog

**System Name:** `cl-syslog`

**Purpose:** Interface to local and remote syslog facilities.

**Why Use It:**
- **Local Syslog**: FFI-based local syslog logging
- **Remote Syslog**: UDP-based remote syslog
- **RFC5424**: Optional complete RFC5424 support
- **Standard Logging**: Integrate with system logging
- **Priorities/Facilities**: Full syslog priority and facility support

**Best For:** Unix/Linux applications requiring system logging integration.

**ocicl recipes:** [cl-syslog](https://github.com/ocicl/cl-syslog/blob/master/README.org)

**ocicl registry names:** `cl-syslog`

---


## log4cl

**System Name:** `log4cl`

**Purpose:** Logging framework inspired by Log4J.

**Why Use It:**
- **Log4J-Style**: Familiar logging for Java developers
- **Multiple Appenders**: Console, file, syslog, etc.
- **Log Levels**: Debug, info, warn, error, fatal
- **Log4Slime/Log4Sly**: Emacs/SLIME/Sly integration
- **Hierarchical Loggers**: Package-based logger hierarchy
- **Pattern Layouts**: Flexible log formatting

**Best For:** Applications requiring structured logging.

**Note:** Emacs integration via Log4Slime (SLIME) or Log4Sly (Sly).

**ocicl recipes:** [log4cl](https://github.com/ocicl/log4cl/blob/main/README.org)

**ocicl registry names:** `log4cl`

---


## vom

**System Name:** `vom`

**Purpose:** Tiny logging library for Common Lisp.

**Why Use It:**
- **Lightweight**: Small codebase, easy to understand
- **Log Levels**: emerg, alert, crit, error, warn, notice, info, debug (1-4)
- **Format-like**: Same syntax as `format` for messages
- **Simple Configuration**: Global and per-package log levels
- **No Dependencies**: Minimal external requirements
- **Fast**: Low overhead logging
- **Color Output**: Optional colored terminal output

**Best For:** Simple logging needs, applications where log4cl is too heavy.

**Note:** Good alternative to log4cl for minimalist logging.

**ocicl recipes:** [vom](https://github.com/ocicl/vom/blob/main/README.org)

**ocicl registry names:** `vom`

---


## log4cl-extras

**System Name:** `log4cl-extras`

**Purpose:** Addons for log4cl: JSON appender, context fields, error logging, secret filtering.

**Why Use It:**
- **JSON Logging**: Output logs as JSON for Elasticsearch/Datadog/Papertrail
- **Context Fields**: with-fields macro for structured logging
- **Error Tracebacks**: with-log-unhandled for automatic error logging with backtraces
- **Secret Filtering**: Keep passwords/tokens out of logs
- **Stable Appenders**: Don't disable on errors
- **Plain Layout**: Clean REPL output
- **Configuration**: Simple setup function

**Best For:** Production logging, structured logging, web apps, error tracking.

**Note:** Works with secret-values library to automatically redact secrets from backtraces.

**ocicl recipes:** [log4cl-extras](https://github.com/ocicl/log4cl-extras/blob/master/README.org)

**ocicl registry names:** `log4cl-extras`

---


## cl-fluent-logger

**System Name:** `cl-fluent-logger`

**Purpose:** Structured logger for Fluentd log aggregation system.

**Why Use It:**
- **Structured Logging**: Send alist-based structured logs to Fluentd
- **Level Support**: Log levels from trace to fatal with filtering
- **Broadcasting**: Send to multiple loggers (Fluentd + console) simultaneously

**Best For:** Log aggregation, distributed logging, observability, production monitoring.

**Note:** BSD 3-Clause License.

**ocicl recipes:** [cl-fluent-logger](https://github.com/ocicl/cl-fluent-logger/blob/master/README.org)

**ocicl registry names:** `cl-fluent-logger`

---


## cl-graylog

**System Name:** `cl-graylog`

**Purpose:** Graylog Common Lisp client for centralized logging.

**Why Use It:**
- **GELF Protocol**: Native Graylog Extended Log Format support
- **Log5 Integration**: Works with Log5 logging framework
- **Structured Logging**: Send structured log messages
- **Network Logging**: UDP-based log shipping

**Best For:** Centralized logging, log aggregation, production monitoring.

**Note:** Supports Graylog server for log collection and analysis.

**ocicl recipes:** [cl-graylog](https://github.com/ocicl/cl-graylog/blob/master/README.org)

**Additional ASDF systems:** `graylog`

**ocicl registry names:** `graylog`

---


## cl-grip

**System Name:** `cl-grip`

**Purpose:** High-level logging system for Common Lisp with flexible backends.

**Why Use It:**
- **Structured Logging**: Rich structured message support
- **Multiple Outputs**: Stream, merged, buffered journal types
- **Extensible**: Easy to add custom output targets
- **Level-Based**: Standard log levels from trace to emergency

**Best For:** Application logging, production systems, extensible logging.

**Note:** Supports JSON formatting, batching, and custom formatters. Apache v2 license.

**ocicl recipes:** [cl-grip](https://github.com/ocicl/cl-grip/blob/master/README.org)

**ocicl registry names:** `cl-grip`

---


## cl-log

**System Name:** `cl-log`

**Purpose:** General purpose logging utility.

**Why Use It:**
- **Flexible Logging**: Configurable logging categories and levels
- **Multiple Outputs**: Log to files, streams, or custom destinations
- **Simple API**: Easy-to-use logging interface
- **Lightweight**: Minimal overhead and dependencies

**Best For:** Adding logging capabilities to applications and libraries.

**Note:** Licensed under Public Domain. Author: Nick Levine.

**ocicl recipes:** [cl-log](https://github.com/ocicl/cl-log/blob/master/README.org)

**ocicl registry names:** `cl-log`

---


## cl-llog

**System Name:** `llog`

**Purpose:** High-performance structured logging framework for Common Lisp.

**Why Use It:**
- **Dual API**: Ergonomic sugared API and zero-allocation typed API
- **Structured Logging**: First-class support for key-value fields with type preservation
- **Multiple Encoders**: JSON, S-expressions, colored console output, and pattern layouts
- **High Performance**: Buffer pool with 92% allocation reduction in typed API
- **Async Logging**: Background worker threads for non-blocking I/O
- **Rich Features**: Contextual logging, sampling, rate limiting, hooks, and hierarchical loggers
- **Condition System Integration**: Automatic backtrace capture and condition chain logging

**Best For:** Production applications requiring high-performance, structured logging with rich diagnostic capabilities.

**Note:** Licensed under MIT. Author: Anthony Green.

**ocicl recipes:** [cl-llog](https://github.com/ocicl/cl-llog/blob/master/README.org)

**ocicl registry names:** `llog`

---


## journal

**System Name:** `journal`

**Purpose:** Library built around explicit execution traces for logging, tracing, testing and persistence.

**Why Use It:**
- **Execution Traces**: Explicit execution trace tracking
- **Multi-Purpose**: Logging, tracing, testing, and persistence
- **Thread Support**: Bordeaux-threads integration
- **Documentation**: MGL-PAX documented

**Best For:** Advanced logging, execution tracing, test persistence, debugging workflows.

**Note:** Licensed under MIT. Author: Gábor Melis. Version 0.1.0.

**ocicl recipes:** [journal](https://github.com/ocicl/journal/blob/master/README.org)

**ocicl registry names:** `journal`

---


## lisp-sentry

**System Name:** `lisp-sentry`

**Purpose:** A full-featured Common Lisp client library for Sentry application monitoring software.

**Why Use It:**
- **Application Monitoring**: Integrate with Sentry error tracking service
- **Exception Tracking**: Automatic exception capturing and reporting
- **Breadcrumbs**: Track user actions leading to errors
- **Context Information**: Send detailed context (device, OS, runtime, GPU)
- **Stack Traces**: Detailed stack trace reporting
- **Source Code**: Source code context in error reports
- **Attachments**: Send file attachments with error reports
- **Thread-Safe**: Uses bordeaux-threads for concurrent operation
- **GPU Context**: Optional GPU state reporting via framebuffers

**Best For:** Production Common Lisp applications requiring professional error monitoring, crash reporting, and application health tracking with Sentry.

**ocicl recipes:** [lisp-sentry](https://github.com/ocicl/lisp-sentry/blob/master/README.org)

**ocicl registry names:** `lisp-sentry`

---


## log5

**System Name:** `log5`

**Purpose:** Common Lisp logging library.

**Why Use It:**
- **Logging**: Comprehensive logging framework
- **Categories**: Organize logs by category
- **Senders**: Multiple output destinations (console, file, network)
- **Filtering**: Flexible log filtering by category and level
- **Configuration**: Runtime logging configuration
- **Performance**: Minimal overhead when logging disabled
- **Formatting**: Customizable log message formatting

**Best For:** Application logging, debugging, production monitoring, or any project requiring flexible logging capabilities.

**ocicl recipes:** [log5](https://github.com/ocicl/log5/blob/master/README.org)

**ocicl registry names:** `log5`

---


## logv

**System Name:** `logv`

**Purpose:** Simple logging for CL applications.

**Why Use It:**
- **Simple Logging**: Lightweight logging utility
- **Thread-Safe**: Bordeaux-threads for concurrent logging
- **UTF-8**: UTF-8 support via trivial-utf-8
- **LispWorks Support**: Special support for LispWorks
- **File Output**: Log to files with proper encoding
- **Minimal Dependencies**: Lightweight with few dependencies

**Best For:** Simple logging needs, lightweight applications, or projects wanting minimal logging overhead.

**ocicl recipes:** [logv](https://github.com/ocicl/logv/blob/master/README.org)

**ocicl registry names:** `logv`

---


## verbose

**System Name:** `verbose`

**Purpose:** A logging framework using the piping library.

**Why Use It:**
- **Logging Framework**: Comprehensive logging system
- **Piping Architecture**: Uses piping for message flow
- **Multiple Outputs**: Log to multiple destinations
- **Thread-Safe**: Bordeaux-threads integration
- **Condition Integration**: Log conditions and stack traces with Dissect
- **Muffling Support**: Control log verbosity
- **zlib License**: Permissive licensing

**Best For:** Applications requiring sophisticated logging with flexible output routing and thread safety.

**ocicl recipes:** [verbose](https://github.com/ocicl/verbose/blob/master/README.org)

**ocicl registry names:** `verbose`

---


## cl-sentry-client

**System Names:** `sentry-client`, `sentry-client.async`, `sentry-client.hunchentoot`

**Purpose:** Sentry client for Common Lisp.

**Why Use It:**
- **Error Reporting**: `capture-exception` sends conditions to Sentry
- **Error Handler Macro**: `with-sentry-error-handler` wraps code to report errors
- **Hunchentoot Support**: `sentry-client.hunchentoot` system adds a Hunchentoot handler
- **Async Client**: Optional async client sends HTTP requests in the background using simple-tasks

**Best For:** Reporting Lisp application errors to Sentry.

**Note:** README marks it as WIP.

**Upstream:** [Project source](https://github.com/mmontone/cl-sentry-client)

**ocicl recipes:** [cl-sentry-client](https://github.com/ocicl/cl-sentry-client/blob/master/README.org)

**ocicl registry names:** `sentry-client`, `sentry-client.async`, `sentry-client.hunchentoot`

---


## hu.dwim.logger

**System Name:** `hu.dwim.logger`

**Purpose:** Logging framework for Common Lisp.

**Upstream:** [Project source](https://github.com/hu-dwim/hu.dwim.logger)

**ocicl recipes:** [hu.dwim.logger](https://github.com/ocicl/hu.dwim.logger/blob/master/README.org)

**ocicl registry names:** `hu.dwim.logger`

---


## pero

**System Name:** `pero`

**Purpose:** A logging library for Common Lisp.

**Why Use It:**
- **Template Logging**: Configure log templates with `create-template` and write entries by calling `write-log` with a template key
- **Log Directory**: `logger-setup` sets the directory where logs are written
- **Text File Operations**: Described as a logging and text file operations library

**Best For:** Best for simple template-based file logging.

**Note:** README usage section is marked as to be updated.

**Upstream:** [Project source](https://github.com/walpurgisnatch/pero)

**ocicl recipes:** [pero](https://github.com/ocicl/pero/blob/master/README.org)

**ocicl registry names:** `pero`

---


## vom-json

**System Name:** `vom-json`

**Purpose:** A logger for vom in the style of lambda-log.

**Why Use It:**
- **JSON Logging**: Outputs vom log messages in JSON format
- **Searchable Logs**: Makes log data more searchable in environments like AWS insights
- **Scoped Use**: `with-json-logging` wraps a program body
- **Global Use**: Can also be enabled globally

**Best For:** Best for programs using vom that need structured JSON logs.

**Upstream:** [Project source](https://github.com/fisxoj/vom-json)

**ocicl recipes:** [vom-json](https://github.com/ocicl/vom-json/blob/master/README.org)

**ocicl registry names:** `vom-json`

---
