# System: Introspection

9 libraries

---

## cl-cpus

**System Name:** `cl-cpus`

**Purpose:** Get the number of logical CPUs installed on the system.

**Why Use It:**
- **Cross-Platform**: Works on Linux, Mac, FreeBSD, Windows
- **Simple**: Single-purpose library
- **Threading**: Useful for determining thread pool sizes
- **Multiple Implementations**: Supports SBCL, ECL, CCL

**Best For:** Applications needing to know CPU count for parallel processing.

**ocicl recipes:** [cl-cpus](https://github.com/ocicl/cl-cpus/blob/master/README.org)

**ocicl registry names:** `cl-cpus`

---


## cl-diskspace

**System Name:** `cl-diskspace`

**Purpose:** List disks and get disk space information cross-platform.

**Why Use It:**
- **Cross-Platform**: Works on Linux, Mac, Windows
- **Disk Listing**: List all available disks
- **Space Information**: Get free/used/total disk space
- **Native APIs**: Uses statvfs (Unix/Linux/Mac) or GetDiskFreeSpace (Windows)
- **No Dependencies**: Portable, dependency-free

**Best For:** System utilities needing disk space information.

**ocicl recipes:** [cl-diskspace](https://github.com/ocicl/cl-diskspace/blob/master/README.org)

**ocicl registry names:** `cl-diskspace`

---


## cl-monitors

**System Name:** `cl-monitors`

**Purpose:** Monitor resolution detection and change support (wrapper for libmonitors).

**Why Use It:**
- **Monitor Detection**: Detect available monitors
- **Resolution Change**: Change monitor resolutions programmatically
- **Video Modes**: Query available video modes
- **Cross-Platform**: Works across platforms via libmonitors
- **Precompiled Libraries**: Includes precompiled libmonitors

**Best For:** Applications needing to detect or change monitor resolutions.

**ocicl recipes:** [cl-monitors](https://github.com/ocicl/cl-monitors/blob/master/README.org)

**ocicl registry names:** `cl-monitors`

---


## cl-mount-info

**System Name:** `cl-mount-info`

**Purpose:** Wrapper around getmntent(3) for mounted filesystem information on GNU/Linux.

**Why Use It:**
- **Filesystem Info**: Query mounted filesystem information
- **Simple API**: Easy functions to get device, fstype, and mount options
- **Mount Points**: Map mount points to devices and filesystem types
- **System Integration**: Direct access to /etc/mtab data
- **Low-Level Access**: Both high-level API and low-level CFFI wrappers

**Best For:** System administration tools, disk usage monitors, filesystem utilities on Linux.

**Note:** LLGPL License. Alpha stage, GNU/Linux only.

**ocicl recipes:** [cl-mount-info](https://github.com/ocicl/cl-mount-info/blob/master/README.org)

**ocicl registry names:** `cl-mount-info`

---


## machine-measurements

**System Name:** `machine-measurements`

**Purpose:** Perform measurements about CPU time, memory usage, etc.

**Why Use It:**
- **Performance Metrics**: Measure CPU time, memory, and system resources
- **Machine State**: System state information via machine-state
- **Precise Timing**: High-precision time measurements
- **Memory Tracking**: Monitor memory allocation and usage
- **Benchmarking**: Foundation for performance benchmarking
- **Resource Monitoring**: Track system resource consumption
- **Documentation**: Well-documented API

**Best For:** Performance profiling, benchmarking, resource monitoring, or applications requiring detailed system metrics.

**ocicl recipes:** [machine-measurements](https://github.com/ocicl/machine-measurements/blob/master/README.org)

**ocicl registry names:** `machine-measurements`

---


## trivial-battery

**System Name:** `trivial-battery`

**Purpose:** Getting the battery information.

**Why Use It:**
- **Battery Status**: Query battery level
- **System Information**: Power status
- **Package-Inferred**: ASDF package-inferred-system
- **Cross-Platform**: Multi-OS support
- **BSD License**: Permissive license

**Best For:** Desktop applications needing to monitor or display battery status and power information.

**ocicl recipes:** [trivial-battery](https://github.com/ocicl/trivial-battery/blob/master/README.org)

**ocicl registry names:** `trivial-battery`

---


## clog-moldable-inspector

**System Name:** `clog-moldable-inspector`

**Purpose:** A moldable Common Lisp object inspector based on CLOG.

**Why Use It:**
- **Moldable Inspector**: A moldable Common Lisp object inspector where custom views can be defined
- **Browser Based**: Built on CLOG, so the inspector is shown in a web browser
- **Built-in Views**: The companion html-inspector-views system provides views for lists, vectors, hash tables, pathnames, systems, packages and more
- **Built-in Tutorial**: Run `(clog-moldable-inspector:tutorial)` to explore it

**Best For:** Developers who want to inspect Lisp objects in a browser with custom views for their own data types.

**Note:** In active development; backwards compatibility is not promised.

**Upstream:** [Project source](https://codeberg.org/khinsen/clog-moldable-inspector)

**ocicl recipes:** [clog-moldable-inspector](https://github.com/ocicl/clog-moldable-inspector/blob/master/README.org)

---


## trivial-inspect

**System Name:** `trivial-inspect`

**Purpose:** A portable Common Lisp toolkit for building inspectors.

**Why Use It:**
- **Inspector Toolkit**: Portable utilities for building inspectors like `inspect` and `describe`
- **Fields**: `fields` returns index, name, value and optional setter for each property of an object
- **Description**: `description` is the other main entry point
- **Implementation Info**: Aims to include implementation-specific information

**Best For:** Building custom object inspectors.

**Upstream:** [Project source](https://github.com/aartaka/trivial-inspect)

**ocicl recipes:** [trivial-inspect](https://github.com/ocicl/trivial-inspect/blob/master/README.org)

**ocicl registry names:** `trivial-inspect`

---


## trivial-inspector-hook

**System Name:** `trivial-inspector-hook`

**Purpose:** A simple compatibility library for the *inspector-hook* of CDR-6.

**Why Use It:**
- **CDR-6 Hook**: Compatibility library for `*inspector-hook*` of CDR-6
- **Aliases**: Package nicknames `tih` and `inspector-hook`
- **Implementations**: Covers ABCL, ACL, CCL, CLASP, ECL, Mezzano and SBCL

**Best For:** Installing an inspector hook portably across implementations.

**Upstream:** [Project source](https://github.com/yitzchak/trivial-inspector-hook)

**ocicl recipes:** [trivial-inspector-hook](https://github.com/ocicl/trivial-inspector-hook/blob/master/README.org)

**ocicl registry names:** `trivial-inspector-hook`

---
