# Web: Frameworks

28 libraries

---

## clack

**System Name:** `clack`

**Purpose:** Web application environment for Common Lisp (WSGI/Rack inspired).

**Why Use It:**
- **WSGI-Style**: Python WSGI / Ruby Rack inspired
- **Server Abstraction**: Works with Hunchentoot, Woo, and others
- **Middleware**: Rich middleware ecosystem (via Lack)
- **clackup**: Command-line interface via Roswell
- **Standard Framework**: De facto standard web framework
- **Simple Apps**: Simple lambda-based app definition
- **Well-Documented**: Good documentation and tutorials

**Best For:** Building web applications with middleware.

**Note:** Built on top of Lack for middleware support.

**ocicl recipes:** [clack](https://github.com/ocicl/clack/blob/master/README.org)

**Additional ASDF systems:** `clack-handler-hunchentoot`, `clack-handler-wookie`, `clack-socket`, `clack-handler-toot`

**ocicl registry names:** `clack`, `clack-handler-hunchentoot`, `clack-handler-toot`, `clack-handler-wookie`, `clack-socket`

---


## caveman

**System Name:** `caveman2`

**Purpose:** Lightweight web application framework.

**Why Use It:**
- **Based on Ningle**: Built on top of Ningle
- **Database Integration**: CL-DBI support with connection management
- **@route Macro**: Convenient routing decorator syntax
- **Configuration**: Uses Envy for environment-based config
- **Skeleton Generator**: Project generation tools
- **Practical**: Not micro-framework, full-featured for web apps
- **By Fukamachi**: Same author as Clack, Lack, Dexador, Mito

**Best For:** Building full-featured web applications with database.

**Note:** Caveman2 is a complete rewrite. No longer "micro" framework.

**ocicl recipes:** [caveman](https://github.com/ocicl/caveman/blob/master/README.org)

**Additional ASDF systems:** `caveman`

---


## ningle

**System Name:** `ningle`

**Purpose:** Lightweight web application framework (Sinatra-like).

**Why Use It:**
- **Sinatra-Style**: Familiar routing for Ruby developers
- **Lightweight**: Minimal, simple framework
- **No Skeleton**: No project skeleton required
- **Route Parameters**: Keyword parameters in routes
- **Clack-Based**: Built on Clack
- **Caveman Fork**: Forked from Caveman, simpler
- **By Fukamachi**: Part of Fukamachi web ecosystem

**Best For:** Simple web applications and APIs without database complexity.

**Note:** Base for Caveman2. Great for learning or simple apps.

**ocicl recipes:** [ningle](https://github.com/ocicl/ningle/blob/master/README.org)

**ocicl registry names:** `ningle`

---


## cl-jingle

**System Name:** `jingle`

**Purpose:** Ningle web framework with batteries included (bells and whistles).

**Why Use It:**
- **Enhanced Ningle**: Ningle plus OpenAPI, Swagger UI, middleware
- **OpenAPI Support**: Built-in OpenAPI 3.x spec generation
- **Error Handling**: Structured error handling with conditions
- **Testing**: Test framework for HTTP handlers

**Best For:** REST API development, web services, OpenAPI-first development.

**Note:** BSD licensed. Built on Ningle, Lack, and Hunchentoot.

**ocicl recipes:** [cl-jingle](https://github.com/ocicl/cl-jingle/blob/master/README.org)

**ocicl registry names:** `jingle`

---


## core

**System Name:** `issr-core`

**Purpose:** Core functionality for Interactive Server-Side-Rendered web pages with declarative and recursive programming.

**Why Use It:**
- **Server-Side Rendering**: Build interactive web pages with SSR
- **Declarative Style**: Write web applications declaratively
- **Recursive Programming**: Support for recursive component structures
- **Reusable Core**: Foundation for various server modules

**Best For:** Web application development, server-side rendering, interactive web interfaces.

**Note:** LLGPL licensed. Depends on Plump, global-vars, str, tailrec.

**ocicl recipes:** [core](https://github.com/ocicl/core/blob/master/README.org)

**ocicl registry names:** `issr-core`

---


## cl-webmachine

**System Name:** `org.melusina.webmachine`

**Purpose:** HTTP semantic awareness layer on top of Hunchentoot.

**Why Use It:**
- **Resource-oriented**: Model HTTP as state machine
- **Decision Graph**: Explicit HTTP decision flow
- **Content Negotiation**: Built-in content type handling
- **RESTful**: Natural REST API development

**Best For:** RESTful web services, HTTP APIs, resource-oriented applications.

**Note:** MIT license. Brings Webmachine pattern to Common Lisp.

**ocicl recipes:** [cl-webmachine](https://github.com/ocicl/cl-webmachine/blob/master/README.org)

**ocicl registry names:** `org.melusina.webmachine`

---


## defrest

**System Name:** `defrest`

**Purpose:** Export functions via REST webservices with Hunchentoot easily.

**Why Use It:**
- **Easy REST APIs**: Simple macro to expose REST endpoints
- **Path Parameters**: Template-based path parameters {var:regex}
- **Query Parameters**: Built-in query parameter parsing and validation
- **HTTP Methods**: Support for GET, POST, PUT, DELETE
- **Hunchentoot Integration**: Seamless integration with Hunchentoot dispatcher
- **Validation**: Mandatory parameters and regex pattern validation

**Best For:** REST APIs, web services, microservices, HTTP endpoints.

**Note:** By Mathias Menzel-Nielsen. Formerly called defajax.

**ocicl recipes:** [defrest](https://github.com/ocicl/defrest/blob/master/README.org)

**ocicl registry names:** `defrest`

---


## hh-web

**System Name:** `hh-web`

**Purpose:** Web application framework with composable widgets, regex URL dispatching, and dynamic reloading.

**Why Use It:**
- **Composable Widgets**: Create reusable HTML/CSS/Javascript components as custom tags
- **Regex URL Dispatching**: Django/Rails-style URL patterns with automatic parameter extraction
- **Live Reloading**: Automatic detection and reloading of template and code changes
- **Template System**: S-expression syntax for HTML generation with tag libraries
- **Integrated Caching**: In-memory caching of generated content for performance
- **Project Scaffolding**: make-skeleton command generates complete project structure

**Best For:** Web applications, template-driven sites, component-based UIs, rapid prototyping.

**Note:** Tested on SBCL, CCL, LispWorks, ABCL. MIT license.

**ocicl recipes:** [hh-web](https://github.com/ocicl/hh-web/blob/master/README.org)

**ocicl registry names:** `hh-web`

---


## okra

**System Name:** (Not found in ocicl)

**Purpose:** Library not found in ocicl distribution.

**Why Use It:**
- **Not Available**: This library was not found in the ocicl directory
- **Verification Needed**: Check alternative package sources
- **Unknown Purpose**: No information available

**Best For:** Unknown - library not documented.

**Note:** Not found in ocicl distribution.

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


## ningle-fbr

**System Name:** `ningle-fbr`

**Purpose:** File-based router for Ningle.

**Why Use It:**
- **File-Based Routing**: Routes based on file structure
- **Ningle Integration**: Extends Ningle web framework
- **Package Inference**: Uses package-inferred-system
- **Convention over Configuration**: Automatic routing from files

**Best For:** Ningle web applications wanting file-system based routing similar to modern web frameworks.

**ocicl recipes:** [ningle-fbr](https://github.com/ocicl/ningle-fbr/blob/master/README.org)

**ocicl registry names:** `ningle-fbr`

---


## patron

**System Name:** `patron`

**Purpose:** A compact thread pool implementation.

**Why Use It:**
- **Thread Pooling**: Efficient thread pool management
- **Job Queue**: Queue-based job distribution
- **Worker Threads**: Configurable worker pool
- **Timeouts**: Job timeout support
- **Semaphores**: Synchronization primitives
- **Bordeaux Threads**: Portable threading
- **Resource Management**: Efficient thread reuse
- **Simple API**: Easy thread pool creation and use

**Best For:** Applications requiring concurrent task processing with controlled thread usage and resource management.

**ocicl recipes:** [patron](https://github.com/ocicl/patron/blob/master/README.org)

**ocicl registry names:** `patron`

---


## restas

**System Name:** `restas`

**Purpose:** A Common Lisp web application framework following REST architectural style.

**Why Use It:**
- **REST Framework**: Built for RESTful web applications
- **Hunchentoot-based**: Uses proven HTTP server foundation
- **Routing**: Advanced URL routing via routes library
- **Modular**: Module system for application composition
- **Virtual Hosting**: Built-in vhost support
- **Decorators**: Route decorators for cross-cutting concerns
- **Context System**: Flexible request context handling
- **LLGPL License**: Liberal licensing

**Best For:** Building RESTful web services, web APIs, or web applications following REST principles.

**ocicl recipes:** [restas](https://github.com/ocicl/restas/blob/master/README.org)

**ocicl registry names:** `restas`

---


## bknr-web

**System Name:** `bknr-web`

**Purpose:** A web framework based on the BKNR object datastore.

**Upstream:** [Project source](https://github.com/hanshuebner/bknr-web)

**ocicl recipes:** [bknr-web](https://github.com/ocicl/bknr-web/blob/master/README.org)

---


## caveman2

**System Names:** `caveman2`, `caveman2-db`

**Purpose:** A Common Lisp web framework with routing and Clack middleware for managing database connections.

**Upstream:** [Project source](https://github.com/fukamachi/caveman)

**ocicl registry names:** [`caveman2`](https://github.com/orgs/ocicl/packages/container/package/caveman2), [`caveman2-db`](https://github.com/orgs/ocicl/packages/container/package/caveman2-db)

---


## datastar-cl

**System Names:** `datastar-cl`, `datastar-cl/brotli`, `datastar-cl/clack`, `datastar-cl/core`, `datastar-cl/hunchentoot`, `datastar-cl/profile`, `datastar-cl/registry`, `datastar-cl/snooze`, `datastar-cl/snooze-doc`, `datastar-cl/woo`, `glitch-demo`, `glitch-demo/clack`, `glitch-demo/hunchentoot`, `glitch-simple-demo`, `horizons-demo`, `rep-detect-demo`, `rep-detect-demo/clack`, `rep-detect-demo/hunchentoot`

**Purpose:** A Common Lisp SDK for the Datastar hypermedia framework.

**Upstream:** [Project source](https://github.com/fsmunoz/datastar-cl)

**ocicl recipes:** [datastar-cl](https://github.com/ocicl/datastar-cl/blob/main/README.org)

**ocicl registry names:** `datastar-cl`, `datastar-cl/brotli`, `datastar-cl/clack`, `datastar-cl/core`, `datastar-cl/hunchentoot`, `datastar-cl/profile`, `datastar-cl/registry`, `datastar-cl/snooze`, `datastar-cl/snooze-doc`, `datastar-cl/woo`, `glitch-demo`, `glitch-demo/clack`, `glitch-demo/hunchentoot`, `glitch-simple-demo`, `horizons-demo`, `rep-detect-demo`, `rep-detect-demo/clack`, `rep-detect-demo/hunchentoot`

---


## lucerne

**System Name:** `lucerne`

**Purpose:** A web framework for Common Lisp, built on Clack.

**Upstream:** [Project source](https://github.com/eudoxia0/lucerne)

**ocicl recipes:** [lucerne](https://github.com/ocicl/lucerne/blob/master/README.org)

---


## qooxlisp

**System Name:** `qooxlisp`

**Purpose:** The Last Web App Framework You Will Ever Evaluate: qooxdoo, Lisp, and Cells.

**Upstream:** [Project source](https://github.com/kennytilton/qooxlisp)

**ocicl recipes:** [qooxlisp](https://github.com/ocicl/qooxlisp/blob/master/README.org)

---


## radiance

**System Names:** `radiance`, `radiance-core`

**Purpose:** A Common Lisp web application environment.

**Upstream:** [Project source](https://codeberg.org/shirakumo/radiance)

**ocicl recipes:** [radiance](https://github.com/ocicl/radiance/blob/master/README.org)

**ocicl registry names:** `radiance`, `radiance-core`

---


## reblocks

**System Name:** `reblocks`

**Purpose:** A fork of Weblocks Common Lisp web framework.

**Upstream:** [Project source](https://github.com/40ants/reblocks)

**ocicl recipes:** [reblocks](https://github.com/ocicl/reblocks/blob/master/README.org)

**ocicl registry names:** `reblocks`

---


## restful

**System Name:** `restful`

**Purpose:** Utilities for implementing REST APIs.

**Upstream:** [Project source](https://github.com/Ralt/restful)

**ocicl recipes:** [restful](https://github.com/ocicl/restful/blob/master/README.org)

**ocicl registry names:** `restful`

---


## snooze

**System Name:** `snooze`

**Purpose:** Common Lisp RESTful web development.

**Upstream:** [Project source](https://github.com/joaotavora/snooze)

**ocicl recipes:** [snooze](https://github.com/ocicl/snooze/blob/master/README.org)

**ocicl registry names:** `snooze`

---


## ucw-core

**System Names:** `ucw-core`, `ucw`

**Purpose:** Core features of UnCommon Web.

**Upstream:** [Project source](https://gitlab.common-lisp.net/ucw/ucw-core)

**ocicl recipes:** [ucw-core](https://github.com/ocicl/ucw-core/blob/master/README.org)

**ocicl registry names:** `ucw`, `ucw-core`

---


## vinland

**System Name:** `foo.lisp.vinland`

**Purpose:** Common Lisp web framework.

**Upstream:** [Project source](https://github.com/lisplizards/vinland)

**ocicl recipes:** [vinland](https://github.com/ocicl/vinland/blob/master/README.org)

---


## weblocks

**System Name:** `weblocks`

**Purpose:** A Common Lisp web framework for building stateful web applications.

**Upstream:** [Project source](https://github.com/skypher/weblocks)

**ocicl recipes:** [weblocks](https://github.com/ocicl/weblocks/blob/master/README.org)

---


## weblocks-examples

**System Names:** `weblocks-elephant-demo`, `weblocks-demo`, `weblocks-clsql-demo`, `simple-blog`

**Purpose:** Example applications for Weblocks framework.

**Upstream:** [Project source](https://github.com/weblocks-framework/weblocks-examples)

**ocicl recipes:** [weblocks-examples](https://github.com/ocicl/weblocks-examples/blob/master/README.org)

---


## weblocks-stores

**System Name:** `weblocks-stores`

**Purpose:** Different stores for weblocks.

**Upstream:** [Project source](https://github.com/weblocks-framework/weblocks-stores)

**ocicl recipes:** [weblocks-stores](https://github.com/ocicl/weblocks-stores/blob/master/README.org)

---


## weblocks-utils

**System Name:** `weblocks-utils`

**Purpose:** Collection of utilities that I use in my weblocks projects.

**Upstream:** [Project source](https://github.com/weblocks-framework/weblocks-utils)

**ocicl recipes:** [weblocks-utils](https://github.com/ocicl/weblocks-utils/blob/master/README.org)

---
