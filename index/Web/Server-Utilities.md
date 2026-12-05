# Web: Server-Utilities

12 libraries

---

## cosmo-pagination

**System Name:** `cosmo-pagination`

**Purpose:** Pagination helper for the Cosmo framework.

**Why Use It:**
- **Pagination Support**: Handle pagination logic for web applications
- **Cosmo Integration**: Designed for Cosmo framework
- **Simple API**: Easy-to-use pagination functions

**Best For:** Cosmo framework web applications, data pagination, list views.

**Note:** GPL3 licensed. Depends on str and serapeum.

**ocicl recipes:** [cosmo-pagination](https://github.com/ocicl/cosmo-pagination/blob/master/README.org)

**ocicl registry names:** `cosmo-pagination`

---


## cl-webdav

**System Name:** `cl-webdav`

**Purpose:** WebDAV server and protocol implementation by Edi Weitz.

**Why Use It:**
- **WebDAV Protocol**: Full WebDAV server support
- **Hunchentoot Integration**: Works with Hunchentoot web server
- **File Operations**: Remote file access and manipulation
- **Standards Compliant**: Follows WebDAV RFC

**Best For:** File sharing servers, remote storage, cloud storage backends.

**Note:** BSD license by Edi Weitz. Production-ready WebDAV implementation.

**ocicl recipes:** [cl-webdav](https://github.com/ocicl/cl-webdav/blob/master/README.org)

**ocicl registry names:** `cl-webdav`

---


## hunchentoot-cgi

**System Name:** `hunchentoot-cgi`

**Purpose:** CGI support for Hunchentoot web server.

**Why Use It:**
- **CGI Scripts**: Run CGI scripts from Hunchentoot
- **Legacy Support**: Integrate legacy CGI programs
- **Script Execution**: Execute external programs as CGI
- **Environment Variables**: Proper CGI environment setup
- **Request Handling**: Parse CGI requests and responses

**Best For:** Legacy CGI integration, external script execution, hybrid web apps.

**Note:** Licensed under BSD. Author: Cyrus Harmon. Depends on Hunchentoot and PURI.

**ocicl recipes:** [hunchentoot-cgi](https://github.com/ocicl/hunchentoot-cgi/blob/master/README.org)

**ocicl registry names:** `hunchentoot-cgi`

---


## hunchentoot-multi-acceptor

**System Name:** `hunchentoot-multi-acceptor`

**Purpose:** Multiple domain support under single Hunchentoot acceptor.

**Why Use It:**
- **Virtual Hosts**: Serve multiple domains from one acceptor
- **Port Sharing**: Multiple sites on same port
- **Domain Routing**: Route requests by domain name
- **Resource Efficiency**: Single acceptor for multiple apps
- **Flexible Configuration**: Per-domain configuration

**Best For:** Multi-tenant web apps, virtual hosting, shared hosting environments.

**Note:** Licensed under Apache 2.0. Author: Arnold Noronha. Modern Interpreters Inc.

**ocicl recipes:** [hunchentoot-multi-acceptor](https://github.com/ocicl/hunchentoot-multi-acceptor/blob/master/README.org)

**ocicl registry names:** `hunchentoot-multi-acceptor`

---


## hunchentoot-stuck-connection-monitor

**System Name:** `hunchentoot-stuck-connection-monitor`

**Purpose:** Monitors and manages stuck Hunchentoot connections.

**Why Use It:**
- **Connection Monitoring**: Track connection state over time
- **Stuck Detection**: Find connections inactive too long
- **Socket Management**: Prevent socket leaks
- **Thread Protection**: Avoid thread exhaustion
- **Automatic Cleanup**: Optional auto-close of stuck connections
- **Debugging Tool**: Identify slow/inactive clients
- **Production Stability**: Prevent resource exhaustion

**Best For:** Production servers, high-traffic sites, connection debugging.

**Note:** Licensed under BSD. Author: Anton Vodonosov. Addresses Hunchentoot issue #189.

**ocicl recipes:** [hunchentoot-stuck-connection-monitor](https://github.com/ocicl/hunchentoot-stuck-connection-monitor/blob/master/README.org)

**ocicl registry names:** `hunchentoot-stuck-connection-monitor`

---


## hunchenissr

**System Name:** `issr`

**Purpose:** Make Interactive-Server-Side-Rendered web pages with declaritive and recursive programming.

**Why Use It:**
- **Interactive SSR**: Server-side rendering with interactive updates
- **Declarative Programming**: Declarative approach to web UIs
- **Recursive Rendering**: Recursive component patterns
- **DOM Diffing**: Efficient DOM updates via diffing algorithm
- **WebSocket Support**: Real-time updates via WebSockets
- **Hunchentoot Integration**: Built on Hunchentoot web server
- **JSON Communication**: Uses Jonathan for efficient JSON handling
- **HTML Parsing**: Uses Plump for HTML manipulation

**Best For:** Building interactive web applications with server-side rendering and minimal client-side JavaScript.

**ocicl recipes:** [hunchenissr](https://github.com/ocicl/hunchenissr/blob/master/README.org)

**ocicl registry names:** `issr`

---


## hunchentools

**System Name:** `hunchentools`

**Purpose:** Hunchentoot utility library.

**Why Use It:**
- **Request Handling**: Utilities for handling HTTP requests
- **Dispatcher Utilities**: Enhanced dispatcher helpers
- **Session Management**: Session cookie utilities
- **User Sessions**: Session-based user tracking
- **CSRF Protection**: CSRF token generation and validation
- **String Escaping**: HTML/URL string escaping utilities
- **Abort Handling**: Request abort utilities
- **Security**: Uses ironclad for cryptographic operations

**Best For:** Hunchentoot web applications needing enhanced session management, CSRF protection, or request handling utilities.

**ocicl recipes:** [hunchentools](https://github.com/ocicl/hunchentools/blob/master/README.org)

**ocicl registry names:** `hunchentools`

---


## restas.file-publisher

**System Name:** `restas.file-publisher`

**Purpose:** A restas module which can publish static files.

**Why Use It:**
- **Static Files**: Serve static files through RESTAS
- **Module Integration**: Seamless RESTAS framework integration
- **Directory Support**: Uses cl-fad for file system operations
- **Simple Setup**: Easy to configure static file serving
- **MIT License**: Permissive licensing

**Best For:** RESTAS applications needing to serve static assets, CSS, JavaScript, images, or other static content.

**ocicl recipes:** [restas.file-publisher](https://github.com/ocicl/restas.file-publisher/blob/master/README.org)

**ocicl registry names:** `restas.file-publisher`

---


## lc-sse

**System Names:** `lc-sse`, `lc-sse/brotli`, `lc-sse/clack`, `lc-sse/core`, `lc-sse/doc`, `lc-sse/doc-ci`, `lc-sse/hunchentoot`, `lc-sse/registry`, `lc-sse/woo`

**Purpose:** Server-Sent Events library with Hunchentoot and Clack backends.

**Why Use It:**
- **SSE Streaming**: Thread-safe Server-Sent Events streaming with a clean generator lifecycle
- **Keep-Alive**: Proxy-safe keep-alive with automatic client-disconnect detection
- **Compression**: Streaming compression with built-in zstd and optional brotli
- **Backends**: Hunchentoot and Clack backends, optional Woo dispatch, and an optional connection registry for broadcast and unicast

**Best For:** Adding Server-Sent Events to a Lisp web server, independent of any higher-level framework.

**Upstream:** [Project source](https://codeberg.org/fsm/lc-sse)

**ocicl recipes:** [lc-sse](https://github.com/ocicl/lc-sse/blob/main/README.org)

**ocicl registry names:** `lc-sse`, `lc-sse/brotli`, `lc-sse/clack`, `lc-sse/core`, `lc-sse/doc`, `lc-sse/doc-ci`, `lc-sse/hunchentoot`, `lc-sse/registry`, `lc-sse/woo`

---


## reblocks-file-server

**System Name:** `reblocks-file-server`

**Purpose:** A file server widget for the Reblocks web framework.

**Why Use It:**
- **Static Files**: Reblocks extension for creating routes that serve static files from disk
- **Route Integration**: Add the result of a library call to your application's routes

**Best For:** Serving files from a directory within a Reblocks application.

**Upstream:** [Project source](https://github.com/40ants/reblocks-file-server)

**ocicl recipes:** [reblocks-file-server](https://github.com/ocicl/reblocks-file-server/blob/master/README.org)

**ocicl registry names:** `reblocks-file-server`

---


## restas-directory-publisher

**System Name:** `restas-directory-publisher`

**Purpose:** Publishes directories of static files with RESTAS.

**Upstream:** [Project source](https://github.com/archimag/restas-directory-publisher)

**ocicl recipes:** [restas-directory-publisher](https://github.com/ocicl/restas-directory-publisher/blob/master/README.org)

**ocicl registry names:** `restas-directory-publisher`

---


## rock

**System Name:** `rock`

**Purpose:** Asset manager and compiler for Common Lisp web apps.

**Why Use It:**
- **Asset Manager**: Downloads specific versions of common libraries such as jQuery, Bootstrap and FontAwesome
- **Multiple Versions**: Keep several versions of the same library, for example to migrate an application piece by piece
- **Asset Bundling**: Compiles JS and CSS from libraries and your own files into single files
- **Multiple Bundles**: Produce many bundles per application

**Best For:** Common Lisp web apps that need to manage and bundle JavaScript and CSS assets.

**Upstream:** [Project source](https://github.com/eudoxia0/rock)

**ocicl recipes:** [rock](https://github.com/ocicl/rock/blob/master/README.org)

**ocicl registry names:** `rock`

---
