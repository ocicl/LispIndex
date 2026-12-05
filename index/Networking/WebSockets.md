# Networking: WebSockets

8 libraries

---

## websocket-driver

**System Name:** `websocket-driver`

**Purpose:** WebSocket server & client implementation.

**Why Use It:**
- **Server & Client**: Both server and client support
- **Multiple Servers**: Works with Hunchentoot, Wookie, Woo
- **Clack Integration**: Designed to work with Clack
- **Event-Driven**: On :message, :open, :close events
- **Standards Compliant**: Proper WebSocket protocol implementation

**Best For:** Adding WebSocket support to Common Lisp web applications.

**Note:** WebSocket server and client implementation.

**ocicl recipes:** [websocket-driver](https://github.com/ocicl/websocket-driver/blob/master/README.org)

**Additional ASDF systems:** `websocket-driver-client`, `websocket-driver-server`

**ocicl registry names:** `websocket-driver`, `websocket-driver-client`, `websocket-driver-server`

---


## fast-websocket

**System Name:** `fast-websocket`

**Purpose:** Fast WebSocket protocol parser.

**Why Use It:**
- **WebSocket Parsing**: WebSocket frame parsing
- **Uses fast-io**: Built on fast-io
- **Protocol Complete**: Full WebSocket protocol support
- **Eitaro Fukamachi**: Same author as fast-http, fast-io
- **BSD Licensed**: Liberal 2-clause BSD license

**Best For:** WebSocket servers, real-time web applications.

**Note:** Companion to fast-http for WebSocket support.

**ocicl recipes:** [fast-websocket](https://github.com/ocicl/fast-websocket/blob/master/README.org)

**ocicl registry names:** `fast-websocket`

---


## clws

**System Name:** `clws`

**Purpose:** WebSocket server implementation for Common Lisp.

**Why Use It:**
- **Protocol Support**: Drafts 0, 7, 8, and 13 of WebSocket protocol
- **Resource-Based**: Define resources with client connection/disconnection handlers
- **Binary and Text**: Support both text and binary WebSocket frames
- **Origin Validation**: Control which origins can connect
- **Concurrent**: Multi-threaded with separate resource listeners

**Best For:** Real-time web applications, chat servers, live data feeds, browser-server communication.

**Note:** Requires SBCL or CCL. Uses IOlib. TLS support via proxy (stud/stunnel). Configuration via special variables.

**ocicl recipes:** [clws](https://github.com/ocicl/clws/blob/master/README.org)

**ocicl registry names:** `clws`

---


## hunchensocket

**System Name:** `hunchensocket`

**Purpose:** WebSockets for Hunchentoot.

**Why Use It:**
- **WebSocket Support**: Add WebSocket support to Hunchentoot applications
- **Real-time Communication**: Enable real-time bidirectional communication
- **Protocol Handling**: Full WebSocket protocol implementation
- **Message Framing**: Handle WebSocket frame encoding/decoding
- **Connection Management**: Manage WebSocket connections lifecycle
- **Threading**: Uses bordeaux-threads for concurrent connections
- **Error Handling**: Includes trivial-backtrace for debugging

**Best For:** Adding WebSocket support to Hunchentoot web applications for real-time features like chat, notifications, or live updates.

**ocicl recipes:** [hunchensocket](https://github.com/ocicl/hunchensocket/blob/master/README.org)

**ocicl registry names:** `hunchensocket`

---


## portal

**System Name:** `portal`

**Purpose:** Portable websockets.

**Why Use It:**
- **WebSocket Support**: Full WebSocket protocol implementation
- **Portable**: Works across different CL implementations
- **usocket-based**: Built on usocket-server for reliability
- **Binary Support**: Handles both text and binary WebSocket frames
- **Cryptography**: Uses ironclad for WebSocket handshake
- **Base64 Encoding**: Includes cl-base64 for protocol encoding
- **LLGPL License**: Liberal licensing

**Best For:** Web applications requiring real-time bidirectional communication, live updates, chat applications, or any project needing WebSocket support.

**ocicl recipes:** [portal](https://github.com/ocicl/portal/blob/master/README.org)

**ocicl registry names:** `portal`

---


## trivial-ws

**System Name:** `trivial-ws`

**Purpose:** Trivial WebSockets implementation.

**Why Use It:**
- **WebSocket Server**: Simple WebSocket server interface
- **Hunchensocket**: Built on Hunchensocket
- **Easy API**: Straightforward WebSocket handling
- **Real-Time Communication**: Bidirectional client-server communication
- **Web Applications**: WebSocket support for web applications
- **MIT License**: Permissive licensing

**Best For:** Web applications requiring WebSocket support with a simple, minimal API.

**ocicl recipes:** [trivial-ws](https://github.com/ocicl/trivial-ws/blob/master/README.org)

**ocicl registry names:** `trivial-ws`

---


## reblocks-websocket

**System Name:** `reblocks-websocket`

**Purpose:** Websocket support for Reblocks framework.

**Why Use It:**
- **Bidirectional Communication**: Adds websocket communication between the backend and Reblocks widgets
- **Server Push**: Server can initiate widget state updates on the client
- **Long-Running Status**: Suited to showing the status of a long running server process to the user

**Best For:** Reblocks apps where the server needs to push updates to the browser.

**Note:** Depends on websocket-driver; Woo users may need a particular fork of it.

**Upstream:** [Project source](https://github.com/40ants/reblocks-websocket)

**ocicl recipes:** [reblocks-websocket](https://github.com/ocicl/reblocks-websocket/blob/master/README.org)

**ocicl registry names:** `reblocks-websocket`

---


## wscli

**System Name:** `wscli`

**Purpose:** A WebSocket client for processes that manage multiple concurrent connections.

**Why Use It:**
- **WebSocket Client**: Thread-safe WebSocket client library for Common Lisp
- **Long-Running Processes**: Made for processes that continuously connect to and disconnect from multiple sockets
- **Client Focus**: Written because the author found existing client libraries unsatisfactory for this use case

**Best For:** Best for long-running Lisp processes that manage many WebSocket client connections.

**Upstream:** [Project source](https://github.com/hckiang/wscli)

**ocicl recipes:** [wscli](https://github.com/ocicl/wscli/blob/main/README.org)

**ocicl registry names:** `wscli`

---
