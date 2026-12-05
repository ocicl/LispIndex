# Web: Routing

12 libraries

---

## cl-cheshire-cat

**System Name:** `cl-cheshire-cat`

**Purpose:** HTTP redirection server.

**Why Use It:**
- **Redirection Server**: Dedicated HTTP redirection service
- **Hunchentoot-Based**: Built on Hunchentoot web server
- **Persistence**: Uses CL-STORE for persistence
- **Daemon Support**: Can run as a daemon (via sb-daemon)
- **URL Shortening**: Suitable for URL shortening services

**Best For:** URL redirection and shortening services.

**ocicl recipes:** [cl-cheshire-cat](https://github.com/ocicl/cl-cheshire-cat/blob/master/README.org)

**ocicl registry names:** `cl-cheshire-cat`

---


## easy-routes

**System Name:** `easy-routes`

**Purpose:** Routes handling system on top of Hunchentoot.

**Why Use It:**
- **HTTP Method Dispatch**: Route based on HTTP method
- **URL Arguments**: Extract arguments from URL path
- **Decorators**: Route decorators support
- **URL Generation**: Generate URLs from route names
- **CL-ROUTES**: Built on Restas CL-ROUTES

**Best For:** Web applications using Hunchentoot needing routing.

**ocicl recipes:** [easy-routes](https://github.com/ocicl/easy-routes/blob/master/README.org)

**Additional ASDF systems:** `easy-routes+errors`

**ocicl registry names:** `easy-routes`, `easy-routes_plus_djula`, `easy-routes_plus_errors`

---


## froute

**System Name:** `froute`

**Purpose:** HTTP routing using MOP (MetaObject Protocol) based classes.

**Why Use It:**
- **MOP-Based**: Leverages CLOS MOP for route definition
- **Object-Oriented**: Routes defined as classes
- **Regex Support**: Uses cl-ppcre for pattern matching
- **Flexible**: Take advantage of CLOS features for routing
- **MIT Licensed**: Permissive licensing

**Best For:** Web applications wanting OO-style route definitions.

**Note:** Alternative approach to function-based routing systems.

**ocicl recipes:** [froute](https://github.com/ocicl/froute/blob/master/README.org)

**ocicl registry names:** `froute`

---


## myway

**System Name:** `myway`

**Purpose:** Sinatra-compatible URL routing library for web applications.

**Why Use It:**
- **Sinatra-like**: Familiar routing syntax from Ruby
- **make-mapper**: Create route mappers
- **connect**: Define routes with patterns
- **dispatch**: Match and execute routes
- **Wildcards**: :param and * pattern matching
- **next-route**: Fall through to next matching route
- **to-app**: Convert mapper to Clack app

**Best For:** Web routing, Clack/Caveman applications, REST APIs.

**Note:** By Fukamachi. Originally part of Clack. Works with Clack middleware.

**ocicl recipes:** [myway](https://github.com/ocicl/myway/blob/master/README.org)

**ocicl registry names:** `myway`

---


## routes

**System Name:** `40ants-routes`

**Purpose:** Framework agnostic URL routing library.

**Why Use It:**
- **URL Routing**: Flexible URL pattern matching and generation
- **Framework Agnostic**: Use with any web framework
- **Breadcrumbs**: Built-in breadcrumb support
- **URL Generation**: Generate URLs from route names
- **Nested Routes**: Support for included/nested route definitions
- **Pattern Matching**: Powerful URL patterns via cl-ppcre
- **40ants Ecosystem**: Part of modern 40ants tooling
- **Unlicense**: Public domain dedication

**Best For:** Web applications requiring sophisticated URL routing, REST APIs, or projects wanting framework-independent routing.

**ocicl recipes:** [routes](https://github.com/ocicl/routes/blob/master/README.org)

**ocicl registry names:** `40ants-routes`, `routes`

---


## cl-routes

**System Name:** `routes`

**Purpose:** URL routing library for web applications.

**Why Use It:**
- **URL Routing**: Map URLs to handlers
- **Pattern Matching**: Route patterns with variables
- **Web Frameworks**: Used by various CL web frameworks

**Best For:** Web applications, REST APIs, URL dispatching.

**Note:** Common routing library used in CL web development.

**ocicl recipes:** [cl-routes](https://github.com/ocicl/cl-routes/blob/master/README.org)

---


## url-rewrite

**System Name:** `url-rewrite`

**Purpose:** URL rewriting and manipulation library.

**Why Use It:**
- **URL Rewriting**: Modify and rewrite URLs
- **Pattern Matching**: Rule-based URL transformation
- **Web Applications**: Essential for web frameworks
- **Routing Support**: Can implement URL routing
- **Edi Weitz Library**: From the author of Hunchentoot

**Best For:** Web frameworks, proxies, or applications requiring sophisticated URL manipulation and rewriting.

**ocicl recipes:** [url-rewrite](https://github.com/ocicl/url-rewrite/blob/master/README.org)

**ocicl registry names:** `url-rewrite`

---


## hunchenissr-routes

**System Name:** `hunchenissr-routes`

**Purpose:** Enable path variables when using hunchenissr.

**Upstream:** [Project source](https://github.com/interactive-ssr/hunchenissr-routes)

**ocicl recipes:** [hunchenissr-routes](https://github.com/ocicl/hunchenissr-routes/blob/master/README.org)

---


## ningle-actions

**System Name:** `ningle-actions`

**Purpose:** Ningle-actions is a ningle extension for hypermedia-driven apps that keeps page URLs and partial-update URLs in separate namespaces.

**Why Use It:**
- **Server Actions**: `defaction` defines a partial-update endpoint for ningle and a function of the same name returning its URL
- **No Hand-Written URLs**: Views call the function instead of writing action URLs, so references are checked by the compiler and editor
- **Separate Namespace**: Action URLs live under their own `/actions/` namespace, apart from page routes
- **Hypermedia Friendly**: Designed for partial HTML updates with libraries such as htmx, with no client library dependency

**Best For:** Best for ningle applications that use htmx-style partial HTML updates.

**Upstream:** [Project source](https://github.com/skyizwhite/ningle-actions)

**ocicl recipes:** [ningle-actions](https://github.com/ocicl/ningle-actions/blob/main/README.org)

**ocicl registry names:** `ningle-actions`

---


## raven

**System Names:** `foo.lisp.raven`, `foo.lisp.lack-middleware-raven`

**Purpose:** URL router for Clack applications.

**Why Use It:**
- **Prefix Tree Router**: Prefix tree based URL router for Clack applications
- **Path Parameters**: Routes like `/user/:user-id/profile` bind parameters available in the Clack environment
- **Route Metadata**: Associate a struct or class instance with a route, exposed under `RAVEN.METADATA`

**Best For:** Clack applications that need URL routing with path parameters.

**Note:** Depends on fast-generic-functions, which needs a patch to compile on recent SBCL.

**Upstream:** [Project source](https://github.com/lisplizards/raven)

**ocicl recipes:** [raven](https://github.com/ocicl/raven/blob/master/README.org)

---


## simple-routes

**System Name:** `simple-routes`

**Purpose:** A simple Common Lisp RESTful routing facility on top of Hunchentoot.

**Why Use It:**
- **Centralized Routing**: Simple centralized RESTful routing on top of Hunchentoot
- **Takes Priority**: When used, it takes priority over the default Hunchentoot routing system
- **Route List**: Searches `*routeslist*` for a handler matching each incoming URL

**Best For:** Hunchentoot RESTful APIs that need structured routing without a heavier framework.

**Upstream:** [Project source](https://gitlab.com/vancan1ty/simple-routes)

**ocicl recipes:** [simple-routes](https://github.com/ocicl/simple-routes/blob/master/README.org)

**ocicl registry names:** `simple-routes`

---


## tiny-routes

**System Name:** `tiny-routes`

**Purpose:** A tiny routing library for Common Lisp targeting Clack.

**Why Use It:**
- **Clack Routing**: Bare-bones routing library targeting Clack
- **Composable Handlers**: Helpers and macros for composable request handlers and middleware
- **Dynamic Parameters**: CL-PPCRE matches and binds dynamic URL parameters

**Best For:** Building small Clack applications from composable request handlers.

**Upstream:** [Project source](https://github.com/jeko2000/tiny-routes)

**ocicl recipes:** [tiny-routes](https://github.com/ocicl/tiny-routes/blob/master/README.org)

**ocicl registry names:** `tiny-routes`

---
