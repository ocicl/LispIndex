# Web: Browsers

6 libraries

---

## chrome-native-messaging

**System Name:** `chrome-native-messaging`

**Purpose:** Communicate with Chromium or Google Chrome extensions as a native application.

**Why Use It:**
- **Native Messaging Protocol**: Implement Chrome's native messaging protocol
- **Two-way Communication**: Read from and send to browser extensions
- **Simple API**: Just two functions: read-from-ext and send-to-ext
- **JSON Integration**: Works well with JSON libraries like jsown
- **Extension Integration**: Bridge Common Lisp applications with browser extensions

**Best For:** Browser extension backends, desktop-browser integration, automation tools, browser-based UIs for Lisp apps.

**Note:** MIT License. Typically uses standard input/output streams for communication.

**ocicl recipes:** [chrome-native-messaging](https://github.com/ocicl/chrome-native-messaging/blob/master/README.org)

**ocicl registry names:** `chrome-native-messaging`

---


## cl-gtk4-webkit

**System Name:** `cl-gtk4-webkit`

**Purpose:** WebKit bindings for GTK 4 applications.

**Why Use It:**
- **Web Views**: Embed web content in GTK applications
- **HTML Rendering**: Display HTML/CSS in native apps
- **JavaScript**: Execute JavaScript in embedded browser

**Best For:** Hybrid applications, help systems, embedded browsers.

**Note:** Combines GTK 4 with WebKit for web integration.

---


## cl-webkit

**System Name:** `cl-webkit2`

**Purpose:** FFI bindings to WebKit2GTK+ for embedding web browsers.

**Why Use It:**
- **Browser Embedding**: Embed WebKit browser in applications
- **GTK Integration**: Works with GTK+ GUI toolkit
- **Modern WebKit**: Uses WebKit2 API
- **Full-featured**: Complete browser engine

**Best For:** GUI applications with web views, documentation browsers, hybrid apps.

**Note:** MIT license. Version 3.5.9. Requires WebKit2GTK+ and GTK.

**ocicl recipes:** [cl-webkit](https://github.com/ocicl/cl-webkit/blob/master/README.org)

**ocicl registry names:** `cl-webkit2`

---


## nyxt

**System Name:** `nyxt`

**Purpose:** Keyboard-driven extensible web browser for hackers.

**Why Use It:**
- **Keyboard-Driven**: Full keyboard control with Emacs/VI/CUA keybindings
- **Extensible in Lisp**: Infinitely customizable with Common Lisp
- **Smart Features**: Fuzzy tab switching, tree history, multi-tab search
- **Powerful Bookmarks**: Tag-based bookmarks with compound query search
- **Privacy Focused**: Built-in privacy features and ad-blocking

**Best For:** Power users, developers, Emacs/Vim users, programmable browsing, research.

**Note:** BSD 3-Clause by Atlas Engineer LLC. Version 4 (pre-release). Requires WebKitGTK. Depends on 40+ libraries including njson, nkeymaps, prompter, spinneret.

**ocicl recipes:** [nyxt](https://github.com/ocicl/nyxt/blob/master/README.org)

**ocicl registry names:** `nyxt`

---


## cl-cdp

**System Names:** `cl-cdp`, `cl-cdp/codegen`

**Purpose:** A Common Lisp library to interact with Chrome using the Developer Tools Protocol.

**Why Use It:**
- **Chrome DevTools Protocol**: Client for CDP, auto-generated from the official protocol specification
- **Full Coverage**: Covers all 54 CDP domains
- **Sync and Async**: Commands can be sent synchronously or asynchronously
- **Events**: `add-event-handler`, `wait-for-event` and `collecting-events` handle browser events
- **Lisp Names**: `Page.navigate` becomes `cdp/page:navigate`

**Best For:** Driving Chrome from Lisp for automation and inspection.

**Note:** Early alpha; the WebSocket transport needs `websocket-driver` or an equivalent chosen at load time.

**Upstream:** [Project source](https://github.com/SkyWriter/cl-cdp)

**ocicl recipes:** [cl-cdp](https://github.com/ocicl/cl-cdp/blob/main/README.org)

**ocicl registry names:** `cl-cdp`, `cl-cdp/codegen`

---


## cl-webview

**System Name:** `cl-webview`

**Purpose:** A set of CFFI bindings for webview.

**Why Use It:**
- **webview Bindings**: CFFI bindings to the tiny cross-platform webview library
- **Native Window**: `with-webview` opens a window you can fill with HTML via `webview-set-html`
- **CLOG Example**: README shows combining it with CLOG

**Best For:** Building desktop GUIs that display web content from Lisp.

**Upstream:** [Project source](https://github.com/li-yiyang/cl-webview)

**ocicl recipes:** [cl-webview](https://github.com/ocicl/cl-webview/blob/main/README.org)

---
