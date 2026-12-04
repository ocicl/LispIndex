# Foreign-Interface: Bindings

16 libraries

---

## cffi

**System Name:** `cffi` (Common Foreign Function Interface)

**Purpose:** Portable FFI (Foreign Function Interface) library for Common Lisp.

**Why Use It:**
- **Essential Library**: The standard FFI library for Common Lisp
- **Portable**: Abstracts differences between implementation-specific FFIs
- **Declarative Interface**: Define foreign functions, structures, enums cleanly
- **Universal Support**: Supported by all modern CL implementations
- **Struct By Value**: CFFI-LIBFFI subsystem for passing structs by value
- **Well Documented**: Comprehensive manual and wide community knowledge

**Best For:** Every project needing to interface with C libraries. CFFI is essential infrastructure.

**Note:** Usually bundled with Lisp implementations; this is the standalone version.

**ocicl recipes:** [cffi](https://github.com/ocicl/cffi/blob/main/README.org)

**Additional ASDF systems:** `cffi-libffi`, `cffi-toolchain`, `cffi-grovel`, `cffi-uffi-compat`

**ocicl registry names:** `cffi`, `cffi-grovel`, `cffi-libffi`, `cffi-toolchain`, `cffi-uffi-compat`

---


## cl-autowrap

**System Name:** `cl-autowrap` or `cl-autowrap/libffi`

**Purpose:** Automatic C binding generation with optional libffi support.

**Why Use It:**
- **Auto-Generation**: Automatically generate CFFI bindings from C headers
- **Libffi Integration**: Call functions that pass/return structs by value
- **Reduces Boilerplate**: Avoid manual binding creation
- **Struct Support**: Handle complex C structures
- **Easy Integration**: Just load `cl-autowrap/libffi`

**Best For:** Projects wrapping C libraries without manually writing bindings.

**Note:** Libffi support requires libffi library.

**ocicl recipes:** [cl-autowrap](https://github.com/ocicl/cl-autowrap/blob/master/README.org)

**Additional ASDF systems:** `cl-plus-c`

**ocicl registry names:** `cl-autowrap`, `cl-plus-c`

---


## cl-libuv

**System Name:** `uv`

**Purpose:** Low-level bindings to libuv (the async I/O library used by Node.js).

**Why Use It:**
- **Libuv Access**: Direct access to libuv from Common Lisp
- **Async I/O Foundation**: Build async frameworks on libuv
- **Auto-Generated**: Bindings auto-generated via SWIG
- **CL-Async Backend**: Used as the backend for cl-async
- **Simple Conventions**: Underscores become dashes, functions prefixed with `uv:`

**Best For:** Building async I/O frameworks or needing direct libuv access.

**Note:** Primarily built for cl-async; limited documentation.

**ocicl recipes:** [cl-libuv](https://github.com/ocicl/cl-libuv/blob/master/README.org)

**Additional ASDF systems:** `cl-libuv`, `cl-libuv-config`

**ocicl registry names:** `cl-libuv`, `cl-libuv-config`

---


## cl-libyaml

**System Name:** `cl-libyaml`

**Purpose:** Bindings to the libyaml library for YAML parsing.

**Why Use It:**
- **YAML Support**: Parse and emit YAML data
- **Libyaml Backend**: Uses fast, stable libyaml library
- **Low-Level**: Bare bindings with utility macros
- **Foundation**: Used by cl-yaml for higher-level YAML functionality
- **Naming Convention**: Sensible Lispy naming (dashes, no yaml_ prefix)

**Best For:** YAML parsing when you need low-level control or as a foundation for higher-level libraries.

**Note:** For full YAML functionality, consider using cl-yaml which is built on this.

**ocicl recipes:** [cl-libyaml](https://github.com/ocicl/cl-libyaml/blob/master/README.org)

**ocicl registry names:** `cl-libyaml`

---


## cl-oclapi

**System Name:** `cl-oclapi`

**Purpose:** OpenCL API bindings for Common Lisp.

**Why Use It:**
- **OpenCL**: GPU computing via OpenCL
- **Portable Bindings**: CFFI-based OpenCL bindings
- **Khronos API**: Full OpenCL API access

**Best For:** GPU computing and parallel processing applications.

**ocicl recipes:** [cl-oclapi](https://github.com/ocicl/cl-oclapi/blob/master/README.org)

**ocicl registry names:** `cl-oclapi`

---


## claw

**System Name:** `claw`

**Purpose:** Common Lisp autowrapping facility for C/C++ libraries.

**Why Use It:**
- **Auto-Wrapping**: Automatically generate C/C++ bindings
- **Clean Bindings**: Generates clean, lean bindings
- **libclang**: Uses libclang for parsing
- **Quick Wrapping**: Rapidly create library bindings

**Best For:** Creating Common Lisp bindings to C/C++ libraries.

**Note:** BETA quality. Recommended to use CCL for generation.

**ocicl recipes:** [claw](https://github.com/ocicl/claw/blob/master/README.org)

**ocicl registry names:** `claw`

---


## cl-libxml2

**System Name:** `cl-libxml2`, `cl-libxslt`, `xfactory`, `xoverlay`

**Purpose:** CFFI bindings to libxml2 XML parsing library.

**Why Use It:**
- **XML/HTML Parsing**: Parse XML and HTML documents
- **XPath Support**: Query documents with XPath expressions
- **XSLT Transformation**: Transform XML with XSLT stylesheets
- **Namespace Handling**: Full XML namespace support
- **Entity Resolution**: Handle XML entities and external references
- **Streaming Parser**: Memory-efficient parsing for large documents

**Best For:** XML processing, web scraping, document transformation, data extraction.

**Note:** Licensed under Lisp-LGPL.

**ocicl recipes:** [cl-libxml2](https://github.com/ocicl/cl-libxml2/blob/master/README.org)

**ocicl registry names:** `cl-libxml2`

---


## cl-resect

**System Name:** `cl-resect`

**Purpose:** Common Lisp bindings to libresect library for claw.

**Why Use It:**
- **Libresect Integration**: Access to libresect functionality
- **Claw Bindings**: Generated with claw binding generator

**Best For:** Projects using libresect, claw-based bindings.

**Note:** Minimal bindings library for libresect integration.

**ocicl recipes:** [cl-resect](https://github.com/ocicl/cl-resect/blob/master/README.org)

**ocicl registry names:** `cl-resect`

---


## hdf5-cffi

**System Name:** `hdf5-cffi`

**Purpose:** CFFI wrapper for HDF5 library - hierarchical data format for scientific computing.

**Why Use It:**
- **C-Level HDF5 Access**: Direct CFFI bindings to HDF5 C library functions
- **Scientific Data Storage**: Read/write large multidimensional arrays efficiently
- **Portable Binary Format**: Cross-platform hierarchical data storage
- **Foundation for Higher Libraries**: Used by cl-ana for Lispy interface
- **Metadata Support**: Store datasets with attributes and group hierarchies

**Best For:** Scientific data storage, numerical computing, large dataset I/O, HDF5 file manipulation.

**Note:** Provides low-level access - consider cl-ana for higher-level interface. BSD license.

**ocicl recipes:** [hdf5-cffi](https://github.com/ocicl/hdf5-cffi/blob/master/README.org)

**ocicl registry names:** `hdf5-cffi`

---


## lev

**System Name:** `lev`

**Purpose:** libev bindings for Common Lisp.

**Why Use It:**
- **Event Loop**: High-performance event loop via libev
- **Asynchronous I/O**: Non-blocking I/O operations
- **CFFI Bindings**: Direct libev integration
- **Performance**: Efficient event handling

**Best For:** Asynchronous programming, event-driven applications, network servers.

**Note:** Licensed under BSD 2-Clause. Author: Eitaro Fukamachi. Version 0.1.0.

**ocicl recipes:** [lev](https://github.com/ocicl/lev/blob/master/README.org)

**ocicl registry names:** `lev`

---


## magicffi

**System Name:** `magicffi`

**Purpose:** CFFI interface to libmagic(3) - a file type determination library.

**Why Use It:**
- **File Type Detection**: Identify file types by content
- **Libmagic Binding**: CFFI bindings to Unix libmagic library
- **MIME Types**: Get MIME types for files
- **Magic Database**: Access to magic file database
- **Content Analysis**: Analyze file contents regardless of extension
- **CFFI Grovel**: Platform-independent foreign definitions

**Best For:** File upload handling, content-type detection, file validation, or applications processing files of unknown types.

**ocicl recipes:** [magicffi](https://github.com/ocicl/magicffi/blob/master/README.org)

**ocicl registry names:** `magicffi`

---


## bike

**System Name:** `bike`

**Purpose:** .NET interop library for Common Lisp.

**Why Use It:**
- **.NET Core Interop**: Reborn RDNZL on .NET Core without any C++ code
- **Cross-platform**: Documents a status table for Windows, Linux and macOS across SBCL, CCL and ECL

**Best For:** Calling .NET libraries from Common Lisp.

**Note:** Support varies by implementation and platform; see the README status table.

**Upstream:** [Project source](https://github.com/Lovesan/bike)

**ocicl recipes:** [bike](https://github.com/ocicl/bike/blob/master/README.org)

---


## bodge-blobs-support

**System Name:** `bodge-blobs-support`

**Purpose:** Library for packaging and loading compiled foreign library collections.

**Upstream:** [Project source](https://github.com/borodust/bodge-blobs-support)

**ocicl recipes:** [bodge-blobs-support](https://github.com/ocicl/bodge-blobs-support/blob/master/README.org)

**ocicl registry names:** `bodge-blobs-support`

---


## bodge-libc-essentials

**System Name:** `bodge-libc-essentials`

**Purpose:** Essential libc bindings for Common Lisp.

**Why Use It:**
- **libc Bindings**: Bindings to a number of frequently used libc functions
- **Single Package**: All wrapped functions are in the `%libc.es` package

**Best For:** Calling common libc functions from bodge libraries.

**Note:** Targets x86_64/i686 GNU/Linux, macOS or Windows.

**Upstream:** [Project source](https://github.com/borodust/bodge-libc-essentials)

**ocicl recipes:** [bodge-libc-essentials](https://github.com/ocicl/bodge-libc-essentials/blob/master/README.org)

**ocicl registry names:** `bodge-libc-essentials`

---


## cl-win32-types

**System Names:** `cl-win32-types`, `cl-win32-types/benchmarks`

**Purpose:** Common Lisp definitions for Win32 types.

**Why Use It:**
- **Type Definitions**: 45 CFFI type definitions for the Windows C API such as `DWORD`, `HANDLE` and `BOOL`
- **Lisp Naming**: Lowercase names, with a `win-` prefix where they clash with CL symbols, such as `win-char`
- **Platform Checks**: Compile-time checks for 32-bit and 64-bit pointer-sized types
- **Tests and Benchmarks**: FiveAM unit tests and benchmark suite as separate systems

**Best For:** Writing CFFI code against the Windows API with shared type definitions.

**Note:** Built for SBCL on Windows.

**Upstream:** [Project source](https://github.com/ItsMeForLua/cl-win32-types)

**ocicl recipes:** [cl-win32-types](https://github.com/ocicl/cl-win32-types/blob/main/README.org)

**ocicl registry names:** `cl-win32-types`, `cl-win32-types/benchmarks`

---


## uffi

**System Name:** `uffi`

**Purpose:** UFFI (Universal Foreign Language Interface).

**Upstream:** [Project source](http://git.kpe.io/uffi)

**ocicl recipes:** [uffi](https://github.com/ocicl/uffi/blob/master/README.org)

**ocicl registry names:** `uffi`

---
