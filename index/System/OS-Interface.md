# System: OS-Interface

16 libraries

---

## osicat

**System Name:** `osicat`

**Purpose:** Lightweight operating system interface for Common Lisp on Unix.

**Why Use It:**
- **OS Interface**: File system, environment, users/groups operations
- **Unix-friendly**: Designed for Unix/Linux/macOS
- **Lispy API**: Not POSIX-style but more Lisp-idiomatic
- **Portable**: Works across Unix-like systems
- **File Operations**: Advanced file manipulation beyond ANSI CL
- **Environment**: Access environment variables
- **Users/Groups**: Query user and group information

**Best For:** Unix system programming, file system operations.

**Note:** Complements ANSI CL with OS-specific operations.

**ocicl recipes:** [osicat](https://github.com/ocicl/osicat/blob/master/README.org)

**ocicl registry names:** `osicat`

---


## cl-setlocale

**System Name:** `cl-setlocale`

**Purpose:** Tiny wrapper around setlocale(3) C function.

**Why Use It:**
- **Locale Management**: Set system locale from Common Lisp
- **FFI Integration**: Works with other FFI libraries like cl-charms
- **Simple Interface**: Direct mapping to setlocale(3)
- **Category Support**: Control LC_ALL, LC_TIME, and other locale categories

**Best For:** Internationalization, terminal applications, locale-aware programs.

**Note:** MIT License. Minimal wrapper for POSIX locale functionality.

**ocicl recipes:** [cl-setlocale](https://github.com/ocicl/cl-setlocale/blob/master/README.org)

**ocicl registry names:** `cl-setlocale`

---


## cl-rlimit

**System Name:** `cl-rlimit`

**Purpose:** Interface to Unix getrlimit and setrlimit for resource limits.

**Why Use It:**
- **Resource Limits**: Get and set process resource limits
- **Multiple Resources**: CPU, memory, files, processes, stack limits
- **Unix Standard**: Direct access to getrlimit/setrlimit
- **Resource Usage**: Also provides getrusage functionality

**Best For:** Process management, resource control, system programming, sandboxing.

**Note:** Provides constants for all standard rlimit resources. Returns rusage structures.

**ocicl recipes:** [cl-rlimit](https://github.com/ocicl/cl-rlimit/blob/master/README.org)

**ocicl registry names:** `cl-rlimit`

---


## eventfd

**System Name:** `eventfd`

**Purpose:** IOLib based eventfd bindings.

**Why Use It:**
- **Linux Integration**: Access to Linux eventfd system calls
- **Event Notification**: Efficient event notification mechanism
- **IOLib Compatible**: Integrates with IOLib's I/O framework
- **Low-Level Access**: CFFI bindings to eventfd functionality

**Best For:** Linux system programming, event-driven I/O applications.

**Note:** Licensed under MIT. Author: Ilya Khaprov. Version 0.3.

**ocicl recipes:** [eventfd](https://github.com/ocicl/eventfd/blob/master/README.org)

**ocicl registry names:** `eventfd`

---


## input-event-codes

**System Name:** `input-event-codes`

**Purpose:** Port of input-event-codes.h constants from Linux and FreeBSD.

**Why Use It:**
- **Input Constants**: Keyboard, mouse, gamepad codes
- **Linux/FreeBSD**: Platform-specific input codes
- **Event Handling**: Low-level input event constants
- **Device Support**: Complete input device coverage
- **Wayland/X11**: Foundation for input handling

**Best For:** Input handling, game development, Wayland/X11 clients, device drivers.

**Note:** Licensed under MIT. Author: Samuel Hunter. Part of Wayflan project.

**ocicl recipes:** [input-event-codes](https://github.com/ocicl/input-event-codes/blob/master/README.org)

**ocicl registry names:** `input-event-codes`

---


## eventfd

**System Name:** `eventfd`

**Purpose:** IOLib based eventfd bindings.

**Why Use It:**
- **Linux Integration**: Bindings to Linux eventfd system calls
- **Asynchronous I/O**: Support for event notification in async I/O scenarios
- **IOLib Integration**: Works with IOLib's event system
- **Thread Communication**: Use eventfd for efficient thread-to-thread signaling
- **C Integration**: CFFI-based bindings via cffi-grovel
- **Low Overhead**: Minimal overhead for event notification

**Best For:** Linux applications requiring efficient event notification mechanisms, especially for async I/O and thread synchronization.

---


## trivial-open-browser

**System Name:** `trivial-open-browser`

**Purpose:** Open the browser to a URL, on any system.

**Why Use It:**
- **Browser Opening**: Launch system browser
- **Cross-Platform**: Works on all major OS
- **UIOP**: Platform detection
- **Simple API**: Single function
- **MIT License**: Permissive license

**Best For:** Applications needing to open URLs in the user's default web browser.

**ocicl recipes:** [trivial-open-browser](https://github.com/ocicl/trivial-open-browser/blob/master/README.org)

**ocicl registry names:** `trivial-open-browser`

---


## system-locale

**System Name:** `system-locale`

**Purpose:** System locale and language discovery.

**Why Use It:**
- **Locale Detection**: Discover system locale settings
- **Language Discovery**: Determine system language preferences
- **Cross-Platform**: Windows, Linux, macOS support
- **CFFI**: Windows API access when needed
- **Internationalization**: Support i18n applications
- **Documentation**: Comprehensive documentation
- **zlib License**: Permissive licensing

**Best For:** Internationalized applications that need to detect and respect system locale and language settings.

**ocicl recipes:** [system-locale](https://github.com/ocicl/system-locale/blob/master/README.org)

**ocicl registry names:** `system-locale`

---


## which

**System Name:** `which`

**Purpose:** The which UNIX command in Common Lisp.

**Why Use It:**
- **Find Executables**: Locate executables in PATH
- **UNIX Compatibility**: Implements UNIX which command
- **Path Parsing**: PATH environment variable parsing
- **Cross-Platform**: Works across operating systems
- **CL-FAD**: File system utilities
- **MIT License**: Permissive licensing

**Best For:** Applications needing to locate system executables or verify command availability.

**ocicl recipes:** [which](https://github.com/ocicl/which/blob/master/README.org)

**ocicl registry names:** `which`

---


## cl-sysexits

**System Name:** `sysexits`

**Purpose:** Exit codes defined in sysexits.h for Common Lisp.

**Upstream:** [Project source](https://github.com/teddywing/cl-sysexits)

**ocicl recipes:** [cl-sysexits](https://github.com/ocicl/cl-sysexits/blob/master/README.org)

**ocicl registry names:** `sysexits`

---


## cl-win32-errors

**System Name:** `cl-win32-errors`

**Purpose:** A library for translating Windows API error codes.

**Upstream:** [Project source](https://github.com/ItsMeForLua/cl-win32-errors)

**ocicl recipes:** [cl-win32-errors](https://github.com/ocicl/cl-win32-errors/blob/master/README.org)

**ocicl registry names:** `cl-win32-errors`

---


## clsd

**System Name:** `clsd`

**Purpose:** Libsystemd bindings for Common Lisp.

**Upstream:** [Project source](https://github.com/calsys456/clsd)

**ocicl recipes:** [clsd](https://github.com/ocicl/clsd/blob/main/README.org)

---


## freebsd-ffi

**System Name:** `freebsd-ffi`

**Purpose:** Foreign interfaces to FreeBSD system facilities.

**Upstream:** [Project source](https://git.mfiano.net/mfiano/freebsd-ffi)

**ocicl recipes:** [freebsd-ffi](https://github.com/ocicl/freebsd-ffi/blob/master/README.org)

---


## freebsd-sysctl

**System Name:** `freebsd-sysctl`

**Purpose:** FreeBSD's sysctl interface to common lisp.

**Upstream:** [Project source](https://github.com/shamazmazum/freebsd-sysctl)

**ocicl recipes:** [freebsd-sysctl](https://github.com/ocicl/freebsd-sysctl/blob/master/README.org)

---


## native-handles

**System Name:** `native-handles`

**Purpose:** A portability layer for accessing native handles of implementation-backed objects.

**Upstream:** [Project source](https://shinmera.com/projects/native-handles)

**ocicl recipes:** [native-handles](https://github.com/ocicl/native-handles/blob/main/README.org)

**ocicl registry names:** `native-handles`

---


## trivial-signal

**System Name:** `trivial-signal`

**Purpose:** UNIX signal handling library for Common Lisp.

**Upstream:** [Project source](https://github.com/guicho271828/trivial-signal)

**ocicl recipes:** [trivial-signal](https://github.com/ocicl/trivial-signal/blob/master/README.org)

**ocicl registry names:** `trivial-signal`

---
