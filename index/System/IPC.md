# System: IPC

3 libraries

---

## basic-binary-ipc

**System Name:** `basic-binary-ipc`

**Purpose:** Cross-platform inter-process communication using IPv4 or local streams.

**Why Use It:**
- **Cross-Platform IPC**: Works on Linux (poll/epoll), OSX (poll/kqueue), FreeBSD, Windows
- **Non-Blocking**: Async or sync communication patterns
- **IPv4 and Local**: Both network and Unix domain sockets
- **Multiple Backends**: Platform-specific optimizations (epoll, kqueue, Overlapped I/O)
- **Pure CFFI**: Only requires CFFI

**Best For:** Cross-platform applications requiring efficient inter-process communication.

**ocicl recipes:** [basic-binary-ipc](https://github.com/ocicl/basic-binary-ipc/blob/master/README.org)

**ocicl registry names:** `basic-binary-ipc`

---


## dbus

**System Name:** `dbus`

**Purpose:** A D-BUS client library for Common Lisp.

**Why Use It:**
- **D-BUS Integration**: Communicate with system and session D-BUS
- **IPC**: Inter-process communication on Linux/Unix systems
- **Package-Inferred**: Modern package-inferred system structure
- **IOLib Integration**: Low-level I/O via IOLib
- **XML Support**: D-BUS introspection via XML parsing

**Best For:** Linux/Unix applications requiring D-BUS system integration.

**Note:** Licensed under BSD. Author: death.

**ocicl recipes:** [dbus](https://github.com/ocicl/dbus/blob/master/README.org)

**ocicl registry names:** `dbus`

---


## posix-shm

**System Name:** `posix-shm`

**Purpose:** Common Lisp bindings and wrapper for the POSIX shared memory API.

**Why Use It:**
- **POSIX Shared Memory**: Bindings and wrapper for the POSIX shared memory API
- **Two Layers**: `posix-shm/ffi` offers slim bindings, while `posix-shm` is a lispy wrapper with utilities and macros
- **Object Management**: Open, close, create, resize, change ownership and permissions of, and memory map shared memory objects
- **Scoped Macros**: `with-open-shm`, `with-mmap` and similar macros provide dynamic-extent access

**Best For:** Best for sharing memory regions between processes on POSIX systems from Common Lisp.

**Upstream:** [Project source](https://git.sr.ht/~shunter/posix-shm)

**ocicl recipes:** [posix-shm](https://github.com/ocicl/posix-shm/blob/master/README.org)

**ocicl registry names:** `posix-shm`

---
