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

**Upstream:** [Project source](https://github.com/mbrezu/Cheat-JS)

**ocicl recipes:** [Cheat-JS](https://github.com/ocicl/Cheat-JS/blob/main/README.org)

**ocicl registry names:** `cheat-js`

---


## paren-jquery

**System Name:** `paren-jquery`

**Purpose:** Parenscript macros for jQuery.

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

**Upstream:** [Project source](https://github.com/40ants/reblocks-parenscript)

**ocicl recipes:** [reblocks-parenscript](https://github.com/ocicl/reblocks-parenscript/blob/master/README.org)

**ocicl registry names:** `reblocks-parenscript`

---


## SmackJack

**System Name:** `smackjack`

**Purpose:** An AJAX library using Parenscript for client code and Hunchentoot for HTTP.

**Upstream:** [Project source](https://github.com/aarvid/SmackJack)

**ocicl recipes:** [SmackJack](https://github.com/ocicl/SmackJack/blob/master/README.org)

**ocicl registry names:** `smackjack`

---


## water

**System Name:** `water`

**Purpose:** An ES6-compatible class definition for ParenScript.

**Upstream:** [Project source](https://github.com/handicraftsman/water)

**ocicl recipes:** [water](https://github.com/ocicl/water/blob/master/README.org)

**ocicl registry names:** `water`

---


## weblocks-prototype-js

**System Name:** `weblocks-prototype-js`

**Purpose:** Weblocks JavaScript-backend, connecting it to PrototypeJs library.

**Upstream:** [Project source](https://github.com/weblocks-framework/weblocks-prototype-js)

**ocicl recipes:** [weblocks-prototype-js](https://github.com/ocicl/weblocks-prototype-js/blob/master/README.org)

---


## wuwei

**System Name:** `wuwei`

**Purpose:** WuWei -- effortless Ajax web UIs from Common Lisp.

**Upstream:** [Project source](https://github.com/mtravers/wuwei)

**ocicl recipes:** [wuwei](https://github.com/ocicl/wuwei/blob/master/README.org)

---
