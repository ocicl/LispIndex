# Networking: Sockets

6 libraries

---

## iolib

**System Name:** `iolib`

**Purpose:** I/O library for network and file I/O.

**Why Use It:**
- **Async I/O**: Non-blocking I/O operations
- **Sockets**: Comprehensive socket support
- **Event Loop**: Event-driven programming
- **LibFixPOSIX**: Uses libfixposix for POSIX compatibility
- **Pathnames**: Better pathname handling
- **DNS**: DNS resolution support

**Best For:** High-performance network applications requiring async I/O.

**Note:** Requires libfixposix C library.

**ocicl recipes:** [iolib](https://github.com/ocicl/iolib/blob/master/README.org)

**Additional ASDF systems:** `iolib.asdf`, `iolib.conf`, `iolib.common-lisp`

**ocicl registry names:** `iolib`, `iolib.asdf`, `iolib.common-lisp`, `iolib.conf`

---


## usocket

**System Name:** `usocket`

**Purpose:** Universal socket library for portable socket access.

**Why Use It:**
- **Broad Support**: 15+ CL implementations supported
- **Portable Sockets**: Unified API across implementations
- **TCP and UDP**: Both TCP and UDP support
- **ASDF-Enabled**: Easy installation via ASDF
- **Standard Choice**: De facto standard for portable sockets
- **Well-Documented**: Clear API documentation

**Best For:** Portable socket programming across CL implementations.

**Note:** For external-format, layer flexi-streams on top.

**ocicl recipes:** [usocket](https://github.com/ocicl/usocket/blob/main/README.org)

**Additional ASDF systems:** `usocket-server`

**ocicl registry names:** `usocket`, `usocket-server`

---


## fsocket

**System Name:** `fsocket`

**Purpose:** Low-level portable BSD sockets FFI providing direct access to OS socket APIs.

**Why Use It:**
- **Low-Level**: Direct wrapper around BSD sockets API
- **Portable**: Works on Linux, FreeBSD, OSX, Windows
- **Polling**: POSIX poll() API (WSAEnumNetworkEvents on Windows)
- **Multicast**: IPv4 UDP multicast support
- **Unix Domain**: Unix domain sockets (POSIX platforms)
- **SocketCAN**: Linux CAN bus support
- **Minimal Overhead**: Blocking I/O, no async complexity
- **Hardware Info**: List network adapters and interfaces

**Best For:** Applications needing precise socket control, embedded systems, CAN bus.

**Note:** MIT licensed. Like writing C socket code but in Lisp.

**ocicl recipes:** [fsocket](https://github.com/ocicl/fsocket/blob/master/README.org)

**ocicl registry names:** `fsocket`

---


## iolib.base

**System Name:** `iolib.base`

**Purpose:** Base IOLib package, used instead of CL.

**Why Use It:**
- **CL Alternative**: Extended Common Lisp base package
- **Utility Functions**: Common utilities and types
- **Sequence Operations**: Enhanced sequence handling
- **Time Functions**: Time and date utilities

**Best For:** IOLib applications, extended Common Lisp environment.

**Note:** Licensed under MIT. Author: Stelian Ionescu. Part of IOLib.

---


## cl-unix-sockets

**System Name:** `unix-sockets`

**Purpose:** Unix domain sockets for Common Lisp.

**Why Use It:**
- **Unix Domain Sockets**: FFI-based Unix socket support for implementations without built-in support
- **Stability First**: Prioritizes stability over performance
- **Interruptible IO**: Interruptible IO is currently supported only on LispWorks, using its native socket stack

**Best For:** Communicating over Unix domain sockets from Lisp.

**Note:** `stream-read-sequence` is not implemented.

**Upstream:** [Project source](https://github.com/tdrhq/cl-unix-sockets)

**ocicl recipes:** [cl-unix-sockets](https://github.com/ocicl/cl-unix-sockets/blob/master/README.org)

**ocicl registry names:** `unix-sockets`

---


## trivial-sockets

**System Name:** `trivial-sockets`

**Purpose:** A trivial networking library for undemanding Internet applications.

**Why Use It:**
- **Client Streams**: `open-stream` connects to a host and port and returns a stream
- **Server Helper**: `with-server` and `accept-connection` handle incoming connections
- **Simple Scope**: Aimed at undemanding Internet applications

**Best For:** Best for simple TCP client and server programs that need only basic networking.

**Upstream:** [Project source](https://github.com/usocket/trivial-sockets)

**ocicl recipes:** [trivial-sockets](https://github.com/ocicl/trivial-sockets/blob/master/README.org)

**ocicl registry names:** `trivial-sockets`

---
