# Web: Browser-Integration

4 libraries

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


## cl-cdp

**System Names:** `cl-cdp`, `cl-cdp/codegen`

**Purpose:** A Common Lisp library to interact with Chrome using the Developer Tools Protocol.

**Upstream:** [Project source](https://github.com/SkyWriter/cl-cdp)

**ocicl recipes:** [cl-cdp](https://github.com/ocicl/cl-cdp/blob/main/README.org)

**ocicl registry names:** `cl-cdp`, `cl-cdp/codegen`

---


## cl-webview

**System Name:** `cl-webview`

**Purpose:** A set of CFFI bindings for webview.

**Upstream:** [Project source](https://github.com/li-yiyang/cl-webview)

**ocicl recipes:** [cl-webview](https://github.com/ocicl/cl-webview/blob/main/README.org)

---
