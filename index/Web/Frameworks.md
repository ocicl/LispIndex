# Web: Frameworks

25 libraries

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

**Why Use It:**
- **Web Framework**: Lightweight web application framework written from scratch, not a micro framework
- **Ningle Based**: Built on ningle
- **Database Integration**: Includes database support
- **Configuration**: Uses the separate Envy configuration system
- **Routing Macro**: Defines routes with `@route`, such as `@route GET "/"`
- **Project Skeleton**: `make-project` generates a project skeleton

**Best For:** Building web applications with routing, templates and a database.

**Note:** Its stated design rules are to be extensible, practical and not force anything.

**Upstream:** [Project source](https://github.com/fukamachi/caveman)

**ocicl registry names:** [`caveman2`](https://github.com/orgs/ocicl/packages/container/package/caveman2), [`caveman2-db`](https://github.com/orgs/ocicl/packages/container/package/caveman2-db)

---


## datastar-cl

**System Names:** `datastar-cl`, `datastar-cl/brotli`, `datastar-cl/clack`, `datastar-cl/core`, `datastar-cl/hunchentoot`, `datastar-cl/profile`, `datastar-cl/registry`, `datastar-cl/snooze`, `datastar-cl/snooze-doc`, `datastar-cl/woo`, `glitch-demo`, `glitch-demo/clack`, `glitch-demo/hunchentoot`, `glitch-simple-demo`, `horizons-demo`, `rep-detect-demo`, `rep-detect-demo/clack`, `rep-detect-demo/hunchentoot`

**Purpose:** A Common Lisp SDK for the Datastar hypermedia framework.

**Why Use It:**
- **Datastar SDK**: A Common Lisp implementation of the Datastar SDK following the Datastar Architecture Decision Record
- **Two Layers**: `lc-sse` is a generic Server-Sent Events engine with streaming compression and backend adapters, and `datastar-cl` is built on it; both are usable independently
- **Backend Choices**: Hunchentoot and Clack backends, with optional Snooze routing, connection registry and brotli subsystems

**Best For:** Building hypermedia web applications in Common Lisp with Datastar and server-sent events.

**Note:** The brotli subsystem and cl-brotli are not yet in Quicklisp.

**Upstream:** [Project source](https://github.com/fsmunoz/datastar-cl)

**ocicl recipes:** [datastar-cl](https://github.com/ocicl/datastar-cl/blob/main/README.org)

**ocicl registry names:** `datastar-cl`, `datastar-cl/brotli`, `datastar-cl/clack`, `datastar-cl/core`, `datastar-cl/hunchentoot`, `datastar-cl/profile`, `datastar-cl/registry`, `datastar-cl/snooze`, `datastar-cl/snooze-doc`, `datastar-cl/woo`, `glitch-demo`, `glitch-demo/clack`, `glitch-demo/hunchentoot`, `glitch-simple-demo`, `horizons-demo`, `rep-detect-demo`, `rep-detect-demo/clack`, `rep-detect-demo/hunchentoot`

---


## lucerne

**System Name:** `lucerne`

**Purpose:** A web framework for Common Lisp, built on Clack.

**Why Use It:**
- **Web Framework**: A web framework with `defapp`, `defview` and `@route` macros
- **Route Parameters**: Routes can capture parameters, as in `/greet/:name`

**Best For:** Building small web applications in Common Lisp with route-annotated views.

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

**Why Use It:**
- **Web Environment**: Web application environment, more general and flexible than a typical web framework
- **Module Ecosystem**: Modules and applications are distributed via a separate Quicklisp dist and loaded with `quickload`
- **Tutorial**: A tutorial introduces the important concepts and walks through writing a web application

**Best For:** Writing personal websites and deployable web applications in Common Lisp.

**Upstream:** [Project source](https://codeberg.org/shirakumo/radiance)

**ocicl recipes:** [radiance](https://github.com/ocicl/radiance/blob/master/README.org)

**ocicl registry names:** `radiance`, `radiance-core`

---


## reblocks

**System Name:** `reblocks`

**Purpose:** A fork of Weblocks Common Lisp web framework.

**Why Use It:**
- **Widget-Based Pages**: Application pages are built from widgets
- **Server-Side Logic**: All business logic can be implemented in Common Lisp on the server side
- **Smaller Core**: Fork of Weblocks refactored into a smaller core plus separate libraries for advanced features
- **Interactive Docs**: Hyperlinked documentation with code snippets and embedded interactive demos

**Best For:** Building web applications out of widgets with server-side Common Lisp.

**Note:** The API is still under active development; see the ChangeLog.

**Upstream:** [Project source](https://github.com/40ants/reblocks)

**ocicl recipes:** [reblocks](https://github.com/ocicl/reblocks/blob/master/README.org)

**ocicl registry names:** `reblocks`

---


## restful

**System Name:** `restful`

**Purpose:** Utilities for implementing REST APIs.

**Why Use It:**
- **JSON REST APIs**: Spin up a JSON API over HTTP by providing a simple class
- **Standards Following**: Closely follows RFC 7230, RFC 7231 and RFC 5789
- **Hunchentoot Acceptor**: Defines a new acceptor for use with hunchentoot
- **Custom Rendering**: Uses jonathan for JSON, and objects can define a method to handle their own rendering

**Best For:** Exposing CLOS classes as JSON REST APIs on hunchentoot.

**Note:** README says it is not yet available on Quicklisp.

**Upstream:** [Project source](https://github.com/Ralt/restful)

**ocicl recipes:** [restful](https://github.com/ocicl/restful/blob/master/README.org)

**ocicl registry names:** `restful`

---


## snooze

**System Name:** `snooze`

**Purpose:** Common Lisp RESTful web development.

**Why Use It:**
- **URL Router**: URL router designed around REST web services
- **Routes Are Functions**: Routes are plain Lisp functions and HTTP conditions are Lisp conditions
- **No Route Syntax**: No regular expressions or extra route-defining syntax to learn
- **Backend Agnostic**: Can work with any web server

**Best For:** Building RESTful web services where routes are defined as ordinary Common Lisp functions.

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

**Why Use It:**
- **Web Framework**: Clack-based Common Lisp web framework
- **Raven Router**: Built on the Raven URL router
- **Project Generation**: Quickstart guide covers generating a new project
- **Demo App**: vinland-todo-app shows an example built with Hotwire

**Best For:** Best for building Clack web applications on the Raven router.

**Note:** BETA with possible breaking changes, and not in Quicklisp.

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

**Why Use It:**
- **Example Apps**: Example applications for Weblocks, moved out of the Weblocks repository
- **Basic Demo**: Weblocks Demo has two editable related tables
- **Database Variants**: CLSQL and Elephant demos use those as the database layer

**Best For:** Best for learning Weblocks by reading and running sample applications.

**Note:** The CLSQL demo needs MySQL credentials and the Elephant demo needs Berkeley DB.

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

**Why Use It:**
- **Database Helpers**: Utilities for working with databases, inspired by Rails ActiveRecord methods
- **Asset Download**: `require-assets` downloads and serves external files like JavaScript and stylesheets
- **Generated Docs**: Documentation can be generated with atdoc

**Best For:** Best for Weblocks developers who want ActiveRecord-style database helpers and automatic asset fetching.

**Upstream:** [Project source](https://github.com/weblocks-framework/weblocks-utils)

**ocicl recipes:** [weblocks-utils](https://github.com/ocicl/weblocks-utils/blob/master/README.org)

---
