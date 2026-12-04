# System: OS-Interface

19 libraries

---

## daemon

**System Name:** `daemon`

**Purpose:** Library for daemonizing Lisp processes on Unix-like platforms.

**Why Use It:**
- **Daemonize**: Turn Lisp process into Unix daemon
- **Simple API**: Just `daemon:daemonize` and `daemon:exit`
- **Background Process**: Run Lisp as background service
- **Unix-focused**: For Unix-like platforms

**Best For:** Running Lisp applications as Unix daemons/services.

**ocicl recipes:** [daemon](https://github.com/ocicl/daemon/blob/master/README.org)

**ocicl registry names:** `daemon`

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


## cl-sl4a

**System Name:** `cl-android`

**Purpose:** Communication bridge to SL4A (Scripting Layer for Android).

**Why Use It:**
- **Android Integration**: Control Android devices from Common Lisp
- **SL4A Protocol**: Interface with Android Scripting Layer
- **Remote Control**: Send commands to Android devices over network
- **Device Functions**: Access phone features like input, sensors, etc.
- **JSON Communication**: Simple JSON-based protocol

**Best For:** Android automation, mobile device control, IoT integration.

**Note:** BSD-style License. Requires SL4A server running on Android device.

**ocicl recipes:** [cl-sl4a](https://github.com/ocicl/cl-sl4a/blob/master/README.org)

**ocicl registry names:** `cl-android`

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


## deoxybyte-unix

**System Name:** `deoxybyte-unix`

**Purpose:** Unix system utilities and POSIX bindings.

**Why Use It:**
- **Unix Operations**: Unix-specific system operations
- **POSIX Interface**: POSIX system calls and utilities
- **File Operations**: Unix file system utilities
- **Process Control**: Unix process management

**Best For:** Unix system programming, POSIX operations, system utilities.

**Note:** GPL v3. By Keith James. Part of deoxybyte systems suite.

**ocicl recipes:** [deoxybyte-unix](https://github.com/ocicl/deoxybyte-unix/blob/master/README.org)

**ocicl registry names:** `deoxybyte-unix`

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


## exit-hooks

**System Name:** `exit-hooks`

**Purpose:** Call registered function when Common Lisp Exits.

**Why Use It:**
- **Cleanup Hooks**: Register functions to run on program exit
- **Resource Management**: Ensure proper cleanup of resources
- **Simple API**: Easy function registration interface
- **Portable**: Works across different Common Lisp implementations

**Best For:** Resource cleanup, shutdown procedures, application lifecycle management.

**Note:** Licensed under BSD. Author: Bo Yao.

**ocicl recipes:** [exit-hooks](https://github.com/ocicl/exit-hooks/blob/master/README.org)

**ocicl registry names:** `exit-hooks`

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
