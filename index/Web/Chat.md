# Web: Chat

7 libraries

---

## lichat-ldap

**System Name:** `lichat-ldap`

**Purpose:** LDAP backend for Lichat server profiles.

**Why Use It:**
- **LDAP Integration**: Connect Lichat server to LDAP directories for authentication
- **User Management**: Manage Lichat user profiles via LDAP
- **Enterprise Ready**: Integrate with existing LDAP infrastructure
- **Lichat Ecosystem**: Works seamlessly with Lichat protocol and serverlib

**Best For:** Enterprise chat servers, LDAP-based authentication, centralized user management.

**Note:** zlib license.

**ocicl recipes:** [lichat-ldap](https://github.com/ocicl/lichat-ldap/blob/master/README.org)

**ocicl registry names:** `lichat-ldap`

---


## lichat-serverlib

**System Name:** `lichat-serverlib`

**Purpose:** Tools to help build a server using the Lichat protocol.

**Why Use It:**
- **Server Framework**: Complete framework for building Lichat chat servers
- **Protocol Support**: Implements Lichat protocol server operations
- **Connection Management**: Built-in connection and update handling
- **Extensible**: Modular design for custom server implementations

**Best For:** Building custom chat servers, Lichat protocol implementations, real-time messaging systems.

**Note:** zlib license.

**ocicl recipes:** [lichat-serverlib](https://github.com/ocicl/lichat-serverlib/blob/master/README.org)

**ocicl registry names:** `lichat-serverlib`

---


## lichat-tcp-client

**System Name:** `lichat-tcp-client`

**Purpose:** Simple TCP client implementation for Lichat.

**Why Use It:**
- **TCP Connectivity**: Direct TCP connection to Lichat servers
- **Threading Support**: Uses bordeaux-threads for async operations
- **Protocol Implementation**: Full Lichat protocol client support
- **Easy Integration**: Simple API for chat client applications

**Best For:** Chat client applications, Lichat protocol clients, messaging integrations.

**Note:** zlib license.

**ocicl recipes:** [lichat-tcp-client](https://github.com/ocicl/lichat-tcp-client/blob/master/README.org)

**ocicl registry names:** `lichat-tcp-client`

---


## lichat-tcp-server

**System Name:** `lichat-tcp-server`

**Purpose:** Simple TCP server implementation for Lichat.

**Why Use It:**
- **TCP Server**: Complete TCP-based Lichat chat server
- **Multi-threaded**: Handles multiple concurrent connections
- **Protocol Compliant**: Full Lichat protocol server implementation
- **Production Ready**: Built on usocket and bordeaux-threads

**Best For:** Chat server deployment, TCP-based messaging servers, Lichat hosting.

**Note:** zlib license.

**ocicl recipes:** [lichat-tcp-server](https://github.com/ocicl/lichat-tcp-server/blob/master/README.org)

**ocicl registry names:** `lichat-tcp-server`

---


## lichat-ws-server-20250821-ca5abb4

**System Name:** `lichat-ws-server`

**Purpose:** A simple WebSocket server implementation for lichat.

**Why Use It:**
- **WebSocket Server**: Real-time chat over WebSockets
- **Lichat Integration**: Implements lichat protocol
- **Hunchensocket**: Built on Hunchensocket
- **Thread-Safe**: Bordeaux-threads integration

**Best For:** Real-time chat servers, WebSocket applications, instant messaging.

**Note:** Licensed under zlib. Author: Yukari Hafner (Shinmera). Version 1.0.0.

**ocicl recipes:** [lichat-ws-server](https://github.com/ocicl/lichat-ws-server/blob/master/README.org)

**ocicl registry names:** `lichat-ws-server`

---


## lisp-chat-20250802-db1cc1c

**System Name:** `lisp-chat`, `lisp-chat/server`, `lisp-chat/client`

**Purpose:** An experimental chat IRC-like system.

**Why Use It:**
- **Chat System**: Complete client and server
- **IRC-Like**: Familiar IRC-style interface
- **Socket-Based**: Usocket networking
- **Multi-Threaded**: Bordeaux-threads support
- **CLI Client**: Readline integration

**Best For:** Chat applications, networking examples, IRC-like communication.

**Note:** Licensed under MIT. Author: Manoel Vilela. Version 0.2.0.

**ocicl recipes:** [lisp-chat](https://github.com/ocicl/lisp-chat/blob/master/README.org)

**ocicl registry names:** `lisp-chat`

---


## lionchat

**System Name:** `lionchat`

**Purpose:** Qt client for Lichat.

**Upstream:** [Project source](https://codeberg.org/shirakumo/lionchat)

**ocicl recipes:** [lionchat](https://github.com/ocicl/lionchat/blob/master/README.org)

---
