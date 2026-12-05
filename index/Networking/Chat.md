# Networking: Chat

15 libraries

---

## birch

**System Name:** `birch`

**Purpose:** Simple Common Lisp IRC client library using CLOS for event handling.

**Why Use It:**
- **CLOS Event System**: Object-oriented event handling via generic methods
- **User and Channel Tracking**: Automatically tracks users and channels
- **SSL Support**: Optional CL+SSL support for secure connections
- **Extensible Classes**: User and channel classes can be customized
- **CTCP Utilities**: Built-in functions for CTCP message handling
- **Auto-reconnect**: Automatically reconnects on connection loss

**Best For:** Building IRC bots, IRC clients, chat automation, network monitoring tools.

**Note:** MIT License. The CL+SSL requirement can be relaxed by adding :birch-no-ssl to features.

**ocicl recipes:** [birch](https://github.com/ocicl/birch/blob/master/README.org)

**ocicl registry names:** `birch`

---


## cl-xmpp

**System Name:** `cl-xmpp`

**Purpose:** XMPP/Jabber protocol implementation for instant messaging.

**Why Use It:**
- **Full XMPP Support**: Complete implementation of XMPP RFCs
- **Multiple Auth**: Plain, SASL, Digest-MD5 authentication mechanisms
- **TLS Support**: Secure connections via cl-xmpp-tls
- **Simple API**: Connect, authenticate, send messages, receive stanzas
- **Handler System**: Define custom handlers for different message types

**Best For:** Chat clients, instant messaging, XMPP bots, presence systems, real-time communication.

**Note:** Supports standard XMPP servers and Google Talk. Handle method for custom message processing.

**ocicl recipes:** [cl-xmpp](https://github.com/ocicl/cl-xmpp/blob/master/README.org)

**ocicl registry names:** `cl-xmpp`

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


## lichat-protocol

**System Name:** `lichat-protocol`

**Purpose:** The independent protocol part of Lichat.

**Why Use It:**
- **Chat Protocol**: Chat protocol implementation
- **Wire Format**: Serialization and deserialization
- **Typed Slots**: CLOS typed-slot-class
- **Documented**: Documentation-utils integration

**Best For:** Chat applications, network protocols, real-time communication.

**Note:** Licensed under zlib. Author: Yukari Hafner (Shinmera). Version 1.5.

**ocicl recipes:** [lichat-protocol](https://github.com/ocicl/lichat-protocol/blob/master/README.org)

**ocicl registry names:** `lichat-protocol`

---


## lichat-ws-server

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


## lisp-chat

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


## beirc

**System Name:** `beirc`

**Purpose:** A graphical IRC client built with McCLIM.

**Upstream:** [Project source](https://gitlab.common-lisp.net/beirc/beirc)

**ocicl recipes:** [beirc](https://github.com/ocicl/beirc/blob/master/README.org)

---


## clatter-irc

**System Name:** `clatter-irc`

**Purpose:** Modern Common Lisp IRC library with IRCv3, SASL, TLS, DCC support.

**Why Use It:**
- **IRCv3 Support**: Modern IRC protocol features including capability negotiation
- **SASL Authentication**: Secure authentication mechanisms
- **TLS/SSL**: Encrypted connections via cl+ssl
- **DCC Support**: Direct Client-to-Client protocol for file transfers
- **Full-featured**: Comprehensive IRC client implementation
- **Modern Design**: Clean API for contemporary IRC usage

**Best For:** Building modern IRC bots, clients, or chat systems requiring IRCv3 features and secure connections.

**Note:** Actively maintained with support for latest IRC standards.

**ocicl recipes:** [clatter-irc](https://github.com/ocicl/clatter-irc/blob/master/README.org)

**ocicl registry names:** `clatter-irc`

---


## climc

**System Name:** `climc`

**Purpose:** A Common Lisp Instant Messaging Client.

**Why Use It:**
- **IM Client**: A Common Lisp instant messaging client
- **McCLIM Interface**: Built on McCLIM and McCLIM-TrueType
- **XMPP Backend**: Uses cl-xmpp for messaging; started with `(climc:start-climc)`

**Best For:** Experimenting with an XMPP chat client built on McCLIM.

**Note:** Not available via Quicklisp; manual installation required.

**Upstream:** [Project source](https://github.com/nlamirault/climc)

**ocicl recipes:** [climc](https://github.com/ocicl/climc/blob/master/README.org)

---


## colleen

**System Name:** `colleen`

**Purpose:** Common Lisp IRC bot with a modular framework.

**Why Use It:**
- **IRC Bot Framework**: A relatively large IRC bot framework with event handling, modules, command parsing and threading
- **Ready To Run**: Included default modules make it usable as a bot straight away
- **File Configuration**: Settings are stored in a configuration file such as `colleen.uc.lisp`

**Best For:** Historical reference for IRC bots in Lisp; use Maiden for new work.

**Note:** No longer maintained and superseded by Maiden.

**Upstream:** [Project source](https://codeberg.org/Shinmera/colleen)

**ocicl recipes:** [colleen](https://github.com/ocicl/colleen/blob/master/README.org)

---


## lionchat

**System Name:** `lionchat`

**Purpose:** Qt client for Lichat.

**Why Use It:**
- **Lichat Client**: A Qt GUI client for the Lichat protocol
- **Chat Features**: Multiple connections, private conversations, user muting, autojoining, highlighting and tray support
- **Customisable**: Customisable looks, desktop notifications and a REPL in the interface
- **Standalone Build**: Can be built as a standalone binary with `asdf:operate :program-op`

**Best For:** Chatting on Lichat servers from a Qt desktop client.

**Upstream:** [Project source](https://codeberg.org/shirakumo/lionchat)

**ocicl recipes:** [lionchat](https://github.com/ocicl/lionchat/blob/master/README.org)

---


## trivial-irc

**System Name:** `trivial-irc`

**Purpose:** Trivial IRC client library for Common Lisp.

**Upstream:** [Project source](https://github.com/karvus/trivial-irc)

**ocicl recipes:** [trivial-irc](https://github.com/ocicl/trivial-irc/blob/master/README.org)

**ocicl registry names:** `trivial-irc`

---
