# File-System: Watchers

6 libraries

---

## file-notify

**System Name:** `file-notify`

**Purpose:** File system change notification library.

**Why Use It:**
- **File Watching**: Monitor file system changes
- **Repository Moved**: Now on Codeberg (shinmera.com/projects/file-notify)
- **Shinmera Project**: Part of Shinmera's ecosystem
- **Cross-platform**: File system notifications

**Best For:** File watchers, auto-reloading, build systems.

**Note:** Repository moved from GitHub to Codeberg in August 2025.

**ocicl recipes:** [file-notify](https://github.com/ocicl/file-notify/blob/master/README.org)

**ocicl registry names:** `file-notify`

---


## fs-watcher

**System Name:** `fs-watcher`

**Purpose:** Watch filesystem paths for changes and trigger callbacks.

**Why Use It:**
- **Simple API**: Single watch function
- **Recursive**: Automatically watches subdirectories
- **Polling**: Constantly polls for changes
- **Configurable Delay**: Adjustable polling interval
- **Callback-Based**: Execute function on each change
- **MIT Licensed**: Permissive licensing

**Best For:** Build systems, auto-reload, development tools, monitoring.

**Note:** Simple polling-based implementation. Not inotify/kqueue.

**ocicl recipes:** [fs-watcher](https://github.com/ocicl/fs-watcher/blob/master/README.org)

**ocicl registry names:** `fs-watcher`

---


## inotify

**System Name:** `inotify`

**Purpose:** Linux inotify API bindings for filesystem event monitoring.

**Why Use It:**
- **File Watching**: Monitor filesystem events
- **Linux inotify**: Native Linux filesystem notifications
- **Event Types**: IN-CREATE, IN-MODIFY, IN-DELETE, IN-MOVE, etc.
- **with-inotify**: Convenient macro for watching
- **Timeouts**: read-events with optional timeout
- **Multiple Watches**: Watch multiple paths simultaneously

**Best For:** File system monitoring, auto-reload, build tools, Linux applications.

**Note:** Linux-only. Use iolib or OS-specific alternatives for other platforms.

**ocicl recipes:** [inotify](https://github.com/ocicl/inotify/blob/master/README.org)

**ocicl registry names:** `inotify`

---


## cl-fsnotify

**System Name:** `cl-fsnotify`

**Purpose:** Cross-platform file system notification interface for Linux, BSD, OSX.

**Why Use It:**
- **Unified API**: Same interface across BSD, Linux, and macOS file watching
- **Auto-Monitoring**: Created files/directories automatically added to watch list
- **Event-Driven**: Callback-based notification for file system changes

**Best For:** File watching, live reload, backup tools, build systems.

**Note:** ISC License. Supports CCL and SBCL.

**ocicl recipes:** [cl-fsnotify](https://github.com/ocicl/cl-fsnotify/blob/master/README.org)

**ocicl registry names:** `cl-fsnotify`

---


## cl-inotify

**System Name:** `cl-inotify`

**Purpose:** Common Lisp binding to the Linux inotify(7) API for filesystem event monitoring.

**Why Use It:**
- **File Monitoring**: Watch files and directories for modifications, creation, deletion
- **Event-Based**: Receive notifications when filesystem events occur
- **Non-Blocking**: Support for both blocking and non-blocking operations
- **CFFI-Based**: Uses CFFI for efficient C interface

**Best For:** File monitoring applications, hot-reloading systems, file synchronization tools.

**Note:** Linux only. BSD licensed. Uses cffi, binary-types, trivial-utf-8.

**ocicl recipes:** [cl-inotify](https://github.com/ocicl/cl-inotify/blob/master/README.org)

**ocicl registry names:** `cl-inotify`

---


## cl-fam

**System Name:** `cl-fam`

**Purpose:** FAM (File Access Monitor) API wrapper for Common Lisp, works with both fam and gamin.

**Why Use It:**
- **File Monitoring**: Wraps the FAM API to watch directories for changes
- **fam or gamin**: Works with both fam and gamin
- **Event Loop**: `fam-pending-p` and `fam-next-event` read events such as `:fam-exists`
- **Multiple Requests**: Several monitoring requests can run at once, distinguished by request object

**Best For:** Watching file system changes on Linux through fam or gamin.

**Note:** Requires fam or gamin and its development header; the README recommends gamin.

**Upstream:** [Project source](https://github.com/7max/cl-fam)

**ocicl recipes:** [cl-fam](https://github.com/ocicl/cl-fam/blob/master/README.org)

---
