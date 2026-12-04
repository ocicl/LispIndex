# Web: Middleware

11 libraries

---

## clack-cors

**System Name:** `clack-cors`

**Purpose:** Clack middleware for CORS HTTP headers.

**Why Use It:**
- **CORS Support**: Handle Cross-Origin Resource Sharing
- **Middleware**: Easy Clack middleware integration
- **Configurable**: Configure allowed origins, headers, methods
- **Modern Web Apps**: Essential for frontend-backend separation

**Best For:** Clack web applications needing CORS support.

**ocicl recipes:** [clack-cors](https://github.com/ocicl/clack-cors/blob/master/README.org)

**ocicl registry names:** `clack-cors`

---


## clack-errors

**System Name:** `clack-errors`

**Purpose:** Better error pages for Clack (clone of better_errors).

**Why Use It:**
- **Debug Mode**: Detailed error pages during development
- **Production Mode**: Safe error pages for production
- **Stack Traces**: Full stack trace display
- **Variable Inspection**: Inspect variables at error point
- **Custom Pages**: Optional custom error page support

**Best For:** Clack web applications needing better error handling.

**ocicl recipes:** [clack-errors](https://github.com/ocicl/clack-errors/blob/master/README.org)

**ocicl registry names:** `clack-errors`

---


## clack-pretend

**System Name:** `clack-pretend`

**Purpose:** Testing and debugging tool for Clack (capture and replay requests).

**Why Use It:**
- **Request Capture**: Record web requests
- **REPL Testing**: Replay requests from REPL
- **Debugging**: Test middleware without browser
- **Session Support**: Works with cookies and sessions
- **Development Speed**: Faster development cycle

**Best For:** Clack application development and debugging.

**ocicl recipes:** [clack-pretend](https://github.com/ocicl/clack-pretend/blob/master/README.org)

**ocicl registry names:** `clack-pretend`

---


## clack-prometheus

**System Name:** `clack-prometheus`

**Purpose:** Clack middleware to serve stats in Prometheus format.

**Why Use It:**
- **Prometheus Metrics**: Export metrics for Prometheus
- **System Metrics**: CPU, memory, GC stats
- **SBCL GC**: Special SBCL garbage collection metrics
- **Microservices**: Great for monitoring JSON-RPC services
- **40ants Ecosystem**: Part of 40ants suite

**Best For:** Clack applications requiring Prometheus monitoring.

**ocicl recipes:** [clack-prometheus](https://github.com/ocicl/clack-prometheus/blob/master/README.org)

**ocicl registry names:** `clack-prometheus`

---


## lack

**System Name:** `lack`

**Purpose:** Core of Clack - modular web application construction.

**Why Use It:**
- **Middleware**: Composable middleware system
- **Clack Core**: Foundation of Clack web framework
- **Builder Macro**: Easy middleware composition
- **Standard Environment**: WSGI-like environment plist
- **Performance**: Designed for speed and simplicity
- **Widely Used**: Powers Clack v2+

**Best For:** Building modular web applications with middleware.

**Note:** Used with Clack for web applications.

**ocicl recipes:** [lack](https://github.com/ocicl/lack/blob/master/README.org)

**Additional ASDF systems:** `lack-util`, `lack-request`, `lack-response`, `lack-middleware-backtrace`, `lack-component`, `lack-middleware-mount`

**ocicl registry names:** `lack`, `lack-component`, `lack-middleware-backtrace`, `lack-middleware-mount`, `lack-request`, `lack-response`, `lack-util`

---


## clack-static-asset-middleware

**System Name:** `clack-static-asset-middleware`

**Purpose:** Cache-busting static asset middleware for Clack web applications.

**Why Use It:**
- **Cache Busting**: Generates versioned filenames that force browsers to download updated assets
- **Maximum Cache Headers**: Serves files with far-future expires headers for optimal caching
- **Djula Integration**: Helper package provides template tags for asset paths and stylesheet links
- **Customizable Functions**: Override cache-buster, unbuster, and filter functions
- **Hash-Based Naming**: Default uses cryptographic hashes in filenames for reliable cache invalidation

**Best For:** Production web applications needing efficient static asset delivery, CDN integration, and automatic browser cache invalidation when assets change.

**Note:** MIT license. Not optimized for direct file serving - use behind nginx or CDN. Works with Clack/Hunchentoot. Includes Djula template helpers in separate system.

**ocicl recipes:** [clack-static-asset-middleware](https://github.com/ocicl/clack-static-asset-middleware/blob/master/README.org)

**ocicl registry names:** `clack-static-asset-middleware`

---


## compression-cache

**System Name:** `compression-cache`

**Purpose:** Simple protocol for caching compressed files for web servers.

**Why Use It:**
- **Static File Compression**: Automatically compress and cache static files
- **Gzip Support**: Built-in gzip compression algorithm
- **Simple API**: Two-function interface for initialization and retrieval
- **Web Server Optimization**: Reduce bandwidth and improve response times

**Best For:** Web servers serving static files, content delivery optimization, bandwidth reduction.

**Note:** Simple cache initialization with ensure-path-to-compressed-file function.

**ocicl recipes:** [compression-cache](https://github.com/ocicl/compression-cache/blob/master/README.org)

**ocicl registry names:** `compression-cache`

---


## lack-compression-cache

**System Name:** `lack-compression-cache`

**Purpose:** Lack middleware for caching compressed responses.

**Why Use It:**
- **Response Compression**: Automatically compress HTTP responses
- **Caching**: Cache compressed responses to avoid repeated compression
- **Performance**: Reduce bandwidth and improve response times
- **Lack Integration**: Seamless integration with Lack web framework

**Best For:** Web applications, bandwidth optimization, Lack-based servers.

**Note:** Part of the Lack ecosystem.

**ocicl recipes:** [lack-compression-cache](https://github.com/ocicl/lack-compression-cache/blob/master/README.org)

**ocicl registry names:** `lack-compression-cache`

---


## lack-reroute

**System Name:** `lack-rerouter`

**Purpose:** Lack middleware for routing requests to different applications.

**Why Use It:**
- **Request Routing**: Route requests based on rules to different Lack applications
- **URL Rewriting**: Change request paths before processing
- **Multi-App**: Combine multiple Lack applications
- **Flexible Routing**: Time-based and rule-based routing

**Best For:** Multi-tenant applications, URL routing, Lack middleware stacks.

**Note:** MIT license.

---


## lack-rerouter

**System Name:** `lack-rerouter`

**Purpose:** Lack middleware component for request rerouting.

**Why Use It:**
- **Request Routing**: Advanced routing capabilities
- **Lack Integration**: Works with Lack middleware stack
- **File Serving**: Integrates lack-app-file
- **Time Utilities**: Local-time support

**Best For:** Web application routing, middleware development, static file serving.

**Note:** Licensed under MIT. Author: Daniel Nussenbaum. Version 0.1.0.

---


## hunchentoot-errors

**System Name:** `hunchentoot-errors`

**Purpose:** Augments Hunchentoot error pages and logs with request and session information.

**Why Use It:**
- **Enhanced Error Pages**: Detailed error information in browser
- **Request Context**: Includes request parameters in error logs
- **Session Data**: Shows session info during errors
- **Error Tracing**: Trace acceptor for detailed debugging
- **HTTP Error Handling**: Custom error page generation
- **Production Debugging**: Better error visibility

**Best For:** Web application debugging, production error tracking, development.

**Note:** Licensed under MIT. Author: Mariano Montone. Depends on Hunchentoot, string-case, parse-number, cl-mimeparse.

**ocicl recipes:** [hunchentoot-errors](https://github.com/ocicl/hunchentoot-errors/blob/master/README.org)

**ocicl registry names:** `hunchentoot-errors`

---
