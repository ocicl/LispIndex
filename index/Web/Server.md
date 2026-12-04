# Web: Server

12 libraries

---

## hunchentoot

**System Name:** `hunchentoot`

**Purpose:** Common Lisp web server and toolkit for dynamic websites.

**Why Use It:**
- **Stand-Alone Server**: Full HTTP/1.1 web server
- **Chunking**: HTTP/1.1 chunking in both directions
- **Persistent Connections**: Keep-alive support
- **SSL**: Built-in SSL/TLS support
- **Session Handling**: Automatic sessions (with/without cookies)
- **Logging**: Built-in access and error logging
- **Error Handling**: Customizable error handling
- **GET/POST**: Easy access to request parameters
- **Multiprocessing**: Handles concurrent requests
- **Widely Used**: Classic, battle-tested web server

**Best For:** Production Common Lisp web applications.

**Note:** BSD license. Works with LispWorks, SBCL, CCL, and others.

**ocicl recipes:** [hunchentoot](https://github.com/ocicl/hunchentoot/blob/master/README.org)

**ocicl registry names:** `hunchentoot`

---


## woo

**System Name:** `woo`

**Purpose:** Fast non-blocking HTTP server built on libev.

**Why Use It:**
- **Extremely Fast**: One of the fastest web servers in any language
- **Non-Blocking**: Built on libev event loop
- **Clustering**: Multi-worker support
- **SSL**: SSL/TLS support
- **Lack Compatible**: Works with Lack middleware
- **Production Ready**: Used in production despite BETA label
- **Benchmarks**: Outperforms many other web servers

**Best For:** High-performance web applications requiring maximum speed.

**Note:** BETA quality but very stable. Requires debug nil in production.

**ocicl recipes:** [woo](https://github.com/ocicl/woo/blob/master/README.org)

**ocicl registry names:** `woo`

---


## house

**System Name:** `house`

**Purpose:** Minimal, asynchronous, native Common Lisp web server.

**Why Use It:**
- **Async**: Asynchronous I/O
- **Pure Lisp**: No FFI bindings
- **EventSource**: Built-in server-sent events
- **define-handler**: Simple route definition
- **Type Annotations**: Parse parameters with >>integer, >>json, etc.
- **Sessions**: Session management included
- **Static Files**: Basic static file serving
- **Channels**: publish!/subscribe! for real-time

**Best For:** Small web apps, SPAs, when you want pure Lisp, learning.

**Note:** NOT for high performance - use woo or nginx for production.

**ocicl recipes:** [house](https://github.com/ocicl/house/blob/master/README.org)

**ocicl registry names:** `house`

---


## cl-yxorp

**System Name:** `yxorp`

**Purpose:** Reverse proxy server with WebSocket, HTTP, and HTTPS support.

**Why Use It:**
- **Protocol Support**: WebSocket, HTTP, HTTPS, HTTP-to-HTTPS redirect
- **Programmable Config**: Configuration using real programming language (Lisp)
- **Header Manipulation**: Modify HTTP headers and body with Lisp code
- **Port Forwarding**: Flexible host and port forwarding rules
- **Compression**: Built-in gzip/deflate with chipz and salza2

**Best For:** Reverse proxying, load balancing, API gateways, SSL termination, request routing.

**Note:** AGPL3. Name is "proxy" spelled backwards. Full programmatic control over HTTP processing.

**ocicl recipes:** [cl-yxorp](https://github.com/ocicl/cl-yxorp/blob/master/README.org)

**ocicl registry names:** `yxorp`

---


## wookie

**System Name:** `wookie`

**Purpose:** An evented webserver for Common Lisp.

**Why Use It:**
- **Async Web Server**: Event-driven HTTP server
- **CL-Async**: Built on cl-async event loop
- **High Performance**: Non-blocking I/O
- **WebSocket Support**: Optional WebSocket capability
- **Fast HTTP Parsing**: Uses fast-http parser
- **Plugin System**: Extensible architecture
- **SSL Support**: Optional SSL/TLS support
- **MIT License**: Permissive licensing

**Best For:** High-performance web applications, REST APIs, or real-time services requiring asynchronous request handling.

**ocicl recipes:** [wookie](https://github.com/ocicl/wookie/blob/master/README.org)

**ocicl registry names:** `wookie`

---


## aserve

**System Name:** `aserve`

**Purpose:** AllegroServe, a web server written in Common Lisp.

**Upstream:** [Project source](https://github.com/sharplispers/portableaserve)

**ocicl recipes:** [aserve](https://github.com/ocicl/aserve/blob/master/README.org)

---


## cl-fastcgi

**System Name:** `cl-fastcgi`

**Purpose:** A Generic Version of SB-FastCGI, runs on mostly Common Lisp implementations.

**Upstream:** [Project source](https://github.com/KDr2/cl-fastcgi)

**ocicl recipes:** [cl-fastcgi](https://github.com/ocicl/cl-fastcgi/blob/master/README.org)

---


## hunchentoot-recycling-taskmaster

**System Names:** `hunchentoot-recycling-taskmaster`, `hunchentoot-atomic-op-taskmaster`

**Purpose:** Improved multithreading taskmasters for Hunchentoot that recycle threads.

**Upstream:** [Project source](https://github.com/y2q-actionman/hunchentoot-recycling-taskmaster)

**ocicl recipes:** [hunchentoot-recycling-taskmaster](https://github.com/ocicl/hunchentoot-recycling-taskmaster/blob/main/README.org)

---


## quux-hunchentoot

**System Name:** `quux-hunchentoot`

**Purpose:** Thread pooling for hunchentoot.

**Upstream:** [Project source](https://gitlab.common-lisp.net/qitab/quux-hunchentoot)

**ocicl recipes:** [quux-hunchentoot](https://github.com/ocicl/quux-hunchentoot/blob/master/README.org)

**ocicl registry names:** `quux-hunchentoot`

---


## s-http-server

**System Name:** `s-http-server`

**Purpose:** A Common Lisp HTTP Server.

**Upstream:** [Project source](https://github.com/svenvc/s-http-server)

**ocicl recipes:** [s-http-server](https://github.com/ocicl/s-http-server/blob/master/README.org)

**ocicl registry names:** `s-http-server`

---


## sb-fastcgi

**System Name:** `sb-fastcgi`

**Purpose:** FastCGI low-level API and WSGI-Style API for SBCL.

**Upstream:** [Project source](https://github.com/KDr2/sb-fastcgi)

**ocicl recipes:** [sb-fastcgi](https://github.com/ocicl/sb-fastcgi/blob/master/README.org)

**ocicl registry names:** `sb-fastcgi`

---


## teepeedee2

**System Name:** `teepeedee2`

**Purpose:** Fast webserver for dynamic pages.

**Upstream:** [Project source](https://github.com/vii/teepeedee2)

**ocicl recipes:** [teepeedee2](https://github.com/ocicl/teepeedee2/blob/master/README.org)

**ocicl registry names:** `teepeedee2`

---
