# Networking: Sockets

4 libraries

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


## cl-unix-sockets

**System Name:** `unix-sockets`

**Purpose:** Unix domain sockets for Common Lisp.

**Upstream:** [Project source](https://github.com/tdrhq/cl-unix-sockets)

**ocicl recipes:** [cl-unix-sockets](https://github.com/ocicl/cl-unix-sockets/blob/master/README.org)

**ocicl registry names:** `unix-sockets`

---


## trivial-sockets

**System Name:** `trivial-sockets`

**Purpose:** A trivial networking library for undemanding Internet applications.

**Upstream:** [Project source](https://github.com/usocket/trivial-sockets)

**ocicl recipes:** [trivial-sockets](https://github.com/ocicl/trivial-sockets/blob/master/README.org)

**ocicl registry names:** `trivial-sockets`

---
