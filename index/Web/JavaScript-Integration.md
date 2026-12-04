# Web: JavaScript-Integration

14 libraries

---

## cl-uglify-js

**System Name:** `cl-uglify-js`

**Purpose:** JavaScript compressor and beautifier for minifying JS code.

**Why Use It:**
- **Fast Compression**: Faster than YUI Compressor and Google Closure
- **Variable Mangling**: Reduces variable names to single letters
- **Dead Code Removal**: Eliminates unreachable code
- **Safe Minification**: Preserves code semantics

**Best For:** JavaScript minification, web asset optimization, build systems.

**Note:** Common Lisp version of UglifyJS. Works with parse-js library.

**ocicl recipes:** [cl-uglify-js](https://github.com/ocicl/cl-uglify-js/blob/master/README.org)

**ocicl registry names:** `cl-uglify-js`

---


## cl-source-map

**System Name:** `cl-source-map`

**Purpose:** JavaScript source map generator for Common Lisp.

**Why Use It:**
- **Source Map Generation**: Create source maps for transpiled JavaScript code
- **Base64 VLQ Encoding**: Implements efficient Base64 VLQ encoding for mappings
- **JSON Output**: Generates standard source map JSON format
- **Debugging Support**: Enables debugging of generated JavaScript in browser dev tools

**Best For:** JavaScript transpilers, code generators, debugging tools, build systems.

**Note:** Useful for any CL project that generates JavaScript and needs browser debugging support.

**ocicl recipes:** [cl-source-map](https://github.com/ocicl/cl-source-map/blob/master/README.org)

**ocicl registry names:** `cl-source-map`

---


## ht-simple-ajax

**System Name:** `ht-simple-ajax`

**Purpose:** Simple AJAX support for Hunchentoot web server.

**Why Use It:**
- **Hunchentoot Integration**: Seamless AJAX handling for Hunchentoot applications
- **Minimal Setup**: Simple API for AJAX endpoints
- **Client-Server Communication**: Easy asynchronous communication between browser and server
- **Lightweight**: Single-file implementation with no heavy dependencies

**Best For:** Hunchentoot AJAX applications, dynamic web pages, client-server communication.

**Note:** BSD-style license.

**ocicl recipes:** [ht-simple-ajax](https://github.com/ocicl/ht-simple-ajax/blob/master/README.org)

**ocicl registry names:** `ht-simple-ajax`

---


## paren6

**System Name:** `paren6`

**Purpose:** ES6 macros for Parenscript.

**Why Use It:**
- **ES6 Macros**: Set of ES6-style macros for Parenscript, such as `defconstant6` and the `=>` arrow function
- **Transcription Aid**: Eases translating ES6 examples into Parenscript, and documents existing Parenscript features that cover the same ground
- **ES5 Output**: Like Parenscript, outputs ES5 compatible code

**Best For:** Best for Parenscript users porting modern ES6 JavaScript examples.

**Upstream:** [Project source](https://github.com/BnMcGn/paren6)

**ocicl recipes:** [paren6](https://github.com/ocicl/paren6/blob/master/README.org)

**Additional ASDF systems:** `paren6`

**ocicl registry names:** `paren6`

---


## intercom

**System Name:** `intercom`

**Purpose:** Bidirectional message passing between JavaScript and Lisp.

**Why Use It:**
- **JS/Lisp Bridge**: Call Lisp from JavaScript and vice versa
- **Real-time**: WebSocket-based communication
- **Hunchentoot**: Integrates with Hunchentoot
- **Bidirectional**: Both directions of communication
- **Web Apps**: Build interactive web UIs

**Best For:** Web applications, interactive UIs, JavaScript integration, real-time web apps.

**Note:** Licensed under MIT. Authors: Aad Versteden, Karel Kremer (Knowified).

**ocicl recipes:** [intercom](https://github.com/ocicl/intercom/blob/master/README.org)

**ocicl registry names:** `intercom`

---


## remote-js

**System Name:** `remote-js`

**Purpose:** Send JavaScript from Common Lisp to a browser.

**Why Use It:**
- **Remote Execution**: Execute JavaScript in browser from Lisp
- **WebSocket-based**: Uses trivial-ws for communication
- **Interactive Development**: Live browser control from REPL
- **HTML Generation**: Includes cl-markup integration
- **Port Finding**: Automatic port discovery via find-port
- **Ceramic Integration**: Part of the Ceramic desktop app framework
- **MIT License**: Permissive licensing

**Best For:** Web development, browser automation, creating desktop apps with web UIs, or interactive web development from the REPL.

**ocicl recipes:** [remote-js](https://github.com/ocicl/remote-js/blob/master/README.org)

**ocicl registry names:** `remote-js`

---


## Cheat-JS

**System Name:** `cheat-js`

**Purpose:** Macros for JavaScript. Kinda.

**Why Use It:**
- **JavaScript Macros**: Lets you define macros that transform JavaScript code
- **S-expression AST**: Parses JavaScript into an s-expression AST with `parse-js`, transforms it, and regenerates code with `cl-uglify-js`
- **Macro Syntax**: Macros are named with an `@` prefix, such as `@defclass`, with `@` allowed in identifiers

**Best For:** Experimenting with Lisp-style macros for JavaScript source.

**Note:** The author calls it a proof of concept not used on large projects.

**Upstream:** [Project source](https://github.com/mbrezu/Cheat-JS)

**ocicl recipes:** [Cheat-JS](https://github.com/ocicl/Cheat-JS/blob/main/README.org)

**ocicl registry names:** `cheat-js`

---


## paren-jquery

**System Name:** `paren-jquery`

**Purpose:** Parenscript macros for jQuery.

**Why Use It:**
- **jQuery Macros**: Parenscript macros that compile Lisp forms to jQuery calls, e.g. `($ ".avatar" (show))`
- **Shorthand Forms**: Shortcuts like `$show`, `$data` and `$-get-json` map to single jQuery methods
- **Chaining**: `$->` chains calls on `jQuery`, such as `getJSON` followed by `done`

**Best For:** Best for Parenscript projects that use jQuery.

**Note:** BETA quality; the API is likely to change.

**Upstream:** [Project source](https://github.com/Junker/paren-jquery/archive/refs/tags/0.2.3.tar.gz)

**ocicl recipes:** [paren-jquery](https://github.com/ocicl/paren-jquery/blob/master/README.org)

**ocicl registry names:** `paren-jquery`

---


## paren-util

**System Name:** `paren-util`

**Purpose:** Utility library for Parenscript.

**Upstream:** [Project source](https://github.com/gonzojive/paren-util)

**ocicl recipes:** [paren-util](https://github.com/ocicl/paren-util/blob/master/README.org)

**ocicl registry names:** `paren-util`

---


## reblocks-parenscript

**System Name:** `reblocks-parenscript`

**Purpose:** An utility to define JavaScript dependencies for Reblocks widgets using Parenscript.

**Why Use It:**
- **JavaScript Dependencies**: Defines JavaScript dependencies for Weblocks widgets
- **Parenscript Source**: Dependencies are written in Parenscript rather than raw JavaScript

**Best For:** Reblocks widgets that need client-side JavaScript written in Parenscript.

**Upstream:** [Project source](https://github.com/40ants/reblocks-parenscript)

**ocicl recipes:** [reblocks-parenscript](https://github.com/ocicl/reblocks-parenscript/blob/master/README.org)

**ocicl registry names:** `reblocks-parenscript`

---


## SmackJack

**System Name:** `smackjack`

**Purpose:** An AJAX library using Parenscript for client code and Hunchentoot for HTTP.

**Why Use It:**
- **Browser to Lisp**: Lets browser code call Lisp functions via Ajax and get a return value
- **Parenscript Client**: Uses Parenscript to generate the client-side JavaScript
- **GET and POST**: Supports Ajax via POST as well as GET
- **Response Formats**: Responses can be text, XML or JSON
- **JS Namespaces**: Optional JavaScript namespaces encapsulate the generated functions

**Best For:** Hunchentoot applications that want Ajax calls into Lisp, including ht-simple-ajax users.

**Note:** Currently runs only under Hunchentoot.

**Upstream:** [Project source](https://github.com/aarvid/SmackJack)

**ocicl recipes:** [SmackJack](https://github.com/ocicl/SmackJack/blob/master/README.org)

**ocicl registry names:** `smackjack`

---


## water

**System Name:** `water`

**Purpose:** An ES6-compatible class definition for ParenScript.

**Why Use It:**
- **ES6 Classes**: Provides macros for ES6-compatible class definitions in ParenScript
- **Class Macros**: `defwclass` and `defwmethod` define classes and methods
- **React Example**: README shows a React component defined this way and served with Hunchentoot

**Best For:** Best for ParenScript users who want ES6 class syntax, for example to write React components.

**Upstream:** [Project source](https://github.com/handicraftsman/water)

**ocicl recipes:** [water](https://github.com/ocicl/water/blob/master/README.org)

**ocicl registry names:** `water`

---


## weblocks-prototype-js

**System Name:** `weblocks-prototype-js`

**Purpose:** Weblocks JavaScript-backend, connecting it to PrototypeJs library.

**Why Use It:**
- **Prototype Backend**: Prototype JavaScript backend for Weblocks
- **Enable Per App**: Select it with `:js-backend :prototype` when defining an application

**Best For:** Best for Weblocks applications that use the Prototype JavaScript backend.

**Upstream:** [Project source](https://github.com/weblocks-framework/weblocks-prototype-js)

**ocicl recipes:** [weblocks-prototype-js](https://github.com/ocicl/weblocks-prototype-js/blob/master/README.org)

---


## wuwei

**System Name:** `wuwei`

**Purpose:** WuWei -- effortless Ajax web UIs from Common Lisp.

**Why Use It:**
- **Ajax Toolkit**: Light-weight toolkit for building Ajax web pages and sites
- **Continuation UIs**: Continuation-based Ajax user interfaces
- **Server-Side DOM**: Add or remove elements, visual fades and drag and drop from the server
- **Accounts**: Login and session management plus an OAuth2 client

**Best For:** Best for maintaining existing WuWei applications.

**Note:** Entirely obsolete per the README, which recommends Way instead.

**Upstream:** [Project source](https://github.com/mtravers/wuwei)

**ocicl recipes:** [wuwei](https://github.com/ocicl/wuwei/blob/master/README.org)

---
