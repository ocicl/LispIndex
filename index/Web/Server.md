# Web: Server

15 libraries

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


## claxy

**System Name:** `claxy`

**Purpose:** Simple proxy middleware for Clack web applications.

**Why Use It:**
- **URL Rewriting**: Proxy requests to different backends based on path prefixes
- **Multiple Backends**: Route different paths to different services
- **Clack Integration**: Simple Lack middleware component
- **Pattern Matching**: Match and replace URL path segments at root level

**Best For:** Microservices architectures, development proxies, API gateways, and routing requests to multiple backend services from single frontend.

**Note:** Apache License 2.0. Simple and unambitious design. Works with Lack middleware system. No complex routing or transformation features.

**ocicl recipes:** [claxy](https://github.com/ocicl/claxy/blob/master/README.org)

**ocicl registry names:** `claxy`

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


## myweb

**System Name:** `myweb`

**Purpose:** Simple web server written in Common Lisp for educational reasons.

**Why Use It:**
- **Educational**: Learn web server implementation
- **Simple Server**: Basic HTTP server
- **Socket Communication**: Uses usocket
- **Threaded**: Uses bordeaux-threads
- **Logging**: Integrated cl-log logging
- **UTF-8 Support**: Uses trivial-utf-8
- **Request Handling**: Basic HTTP request/response

**Best For:** Learning how web servers work or simple applications needing a lightweight HTTP server.

**ocicl recipes:** [myweb](https://github.com/ocicl/myweb/blob/master/README.org)

**ocicl registry names:** `myweb`

---


## toot

**System Name:** `toot`

**Purpose:** A minimal web server originally built by stripping down Edi Weitz's Hunchentoot.

**Why Use It:**
- **Web Server**: Minimal HTTP server
- **Hunchentoot Based**: Proven codebase
- **SSL Support**: HTTPS via CL+SSL
- **Cookies**: Cookie handling
- **Threading**: Bordeaux-threads support
- **RFC 2388**: Multipart form data
- **BSD License**: Permissive license

**Best For:** Projects needing a minimal, lightweight HTTP server without the full feature set of Hunchentoot.

**ocicl recipes:** [toot](https://github.com/ocicl/toot/blob/master/README.org)

**ocicl registry names:** `toot`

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

**Why Use It:**
- **AllegroServe Port**: Provides the functionality of Franz's AllegroServe web server on other Lisp implementations
- **Compatibility Layer**: Includes `acl-compat`, a partial implementation of Allegro CL sockets, multiprocessing and extended packages, loadable separately
- **SBCL Build**: The fork was corrected so that it builds on SBCL

**Best For:** Running or porting AllegroServe-based code on non-Allegro implementations.

**Note:** The maintainer says not all tests pass and serious bugs remain.

**Upstream:** [Project source](https://github.com/sharplispers/portableaserve)

**ocicl recipes:** [aserve](https://github.com/ocicl/aserve/blob/master/README.org)

---


## cl-fastcgi

**System Name:** `cl-fastcgi`

**Purpose:** A Generic Version of SB-FastCGI, runs on mostly Common Lisp implementations.

**Why Use It:**
- **FastCGI Server**: Generic version of SB-FastCGI with the same API
- **Implementations**: Supports SBCL, CMUCL, CLISP, Clozure CL, LispWorks and ECL
- **Dependencies**: Depends on cffi and usocket

**Best For:** Serving FastCGI applications from non-SBCL implementations.

**Note:** No unix-domain socket or multithreaded server; the README recommends SB-FastCGI on SBCL.

**Upstream:** [Project source](https://github.com/KDr2/cl-fastcgi)

**ocicl recipes:** [cl-fastcgi](https://github.com/ocicl/cl-fastcgi/blob/master/README.org)

---


## hunchentoot-recycling-taskmaster

**System Names:** `hunchentoot-recycling-taskmaster`, `hunchentoot-atomic-op-taskmaster`

**Purpose:** Improved multithreading taskmasters for Hunchentoot that recycle threads.

**Why Use It:**
- **Thread Pooling**: A Hunchentoot taskmaster that uses thread pooling to improve connection establishment efficiency
- **Flexible Thread Count**: Supports flexible thread count adjustment
- **Non-Keep-Alive Workloads**: README says it may be useful if your workload does not use keep-alive connections

**Best For:** Hunchentoot servers handling many short connections without keep-alive.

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

**Why Use It:**
- **Minimal Server**: Minimal standalone HTTP server
- **Handler Plugins**: Configured with plugins or handlers, including a builtin status handler
- **Bundled Handlers**: Comes with static resource, favicon and redirect handlers
- **Custom Handlers**: You can write and install your own handlers
- **HTTPS**: Supports HTTPS on LispWorks

**Best For:** Embedding a small HTTP server in a Lisp program.

**Upstream:** [Project source](https://github.com/svenvc/s-http-server)

**ocicl recipes:** [s-http-server](https://github.com/ocicl/s-http-server/blob/master/README.org)

**ocicl registry names:** `s-http-server`

---


## sb-fastcgi

**System Name:** `sb-fastcgi`

**Purpose:** FastCGI low-level API and WSGI-Style API for SBCL.

**Why Use It:**
- **FastCGI Toolkit**: FastCGI API toolkit for SBCL
- **Layered API**: Low-level APIs like the C FastCGI API, fcgi-server implementations, and a high-level WSGI-style interface

**Best For:** Serving SBCL web applications through FastCGI.

**Note:** Requires SBCL and libfcgi shared object; CL-FastCGI is suggested for other implementations.

**Upstream:** [Project source](https://github.com/KDr2/sb-fastcgi)

**ocicl recipes:** [sb-fastcgi](https://github.com/ocicl/sb-fastcgi/blob/master/README.org)

**ocicl registry names:** `sb-fastcgi`

---


## teepeedee2

**System Name:** `teepeedee2`

**Purpose:** Fast webserver for dynamic pages.

**Why Use It:**
- **Web Framework**: Web application framework for dynamic webpages
- **Speed Goal**: Its stated goal is to be fast
- **Quickstart Script**: Run `quickstart.lisp` in SBCL to fetch dependencies

**Best For:** Building dynamic web pages on Linux with SBCL.

**Note:** Works only on Linux; the quickstart disables GPG signature checking when downloading packages.

**Upstream:** [Project source](https://github.com/vii/teepeedee2)

**ocicl recipes:** [teepeedee2](https://github.com/ocicl/teepeedee2/blob/master/README.org)

**ocicl registry names:** `teepeedee2`

---
