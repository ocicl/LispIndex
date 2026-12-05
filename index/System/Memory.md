# System: Memory

7 libraries

---

## trivial-garbage

**System Name:** `trivial-garbage`

**Purpose:** Portable API to finalizers, weak hash-tables, and weak pointers.

**Why Use It:**
- **Finalizers**: Register cleanup code for garbage-collected objects
- **Weak References**: Weak pointers that don't prevent GC
- **Weak Hash Tables**: Hash tables with weak keys or values
- **Portable**: Works across CL implementations
- **Public Domain**: No license restrictions
- **Simple API**: Easy-to-use interface
- **Resource Management**: Clean up external resources

**Best For:** Managing resources tied to Lisp objects, preventing memory leaks.

**Note:** Critical for FFI code and resource management.

**ocicl recipes:** [trivial-garbage](https://github.com/ocicl/trivial-garbage/blob/main/README.org)

**ocicl registry names:** `trivial-garbage`

---


## bodge-memory

**System Name:** `bodge-memory`

**Purpose:** Core memory handling utilities for the bodge library collection.

**Why Use It:**
- **Foundation Component**: Essential utilities for bodge ecosystem
- **Memory Management**: Low-level memory operations for game/graphics programming
- **FFI Support**: Facilitates foreign function interface operations
- **Buffer Handling**: Efficient memory buffer management

**Best For:** Projects using other bodge libraries (bodge-gl, bodge-host, etc.) or requiring low-level memory operations for game engines and graphics programming.

**Note:** Part of the bodge library collection. Minimal standalone use - primarily a dependency for other bodge components.

**ocicl recipes:** [bodge-memory](https://github.com/ocicl/bodge-memory/blob/master/README.org)

**ocicl registry names:** `bodge-memory`

---


## memory-regions

**System Name:** `memory-regions`

**Purpose:** Implementation of a memory region abstraction for manual memory management.

**Why Use It:**
- **Manual Memory Management**: Fine-grained control over memory allocation
- **Multiple Allocators**: Includes null-allocator, bump-allocator
- **Sequence Support**: Memory-backed sequences via trivial-extensible-sequences
- **Stream Support**: Gray streams over memory regions
- **Object Support**: Allocate CLOS objects in memory regions
- **Memory-Mapped Files**: Integration with mmap for file-backed regions

**Best For:** High-performance applications, embedded systems, memory-constrained environments, custom allocators.

**ocicl recipes:** [memory-regions](https://github.com/ocicl/memory-regions/blob/master/README.org)

**ocicl registry names:** `memory-regions`

---


## mmap

**System Name:** `mmap`

**Purpose:** Portable memory-mapped file (mmap) utility library.

**Why Use It:**
- **Cross-Platform**: Works on Unix and Windows
- **Efficient I/O**: Map files directly into memory
- **Large Files**: Handle files larger than available RAM
- **Zero-Copy**: Access file contents without copying
- **CFFI-Based**: Uses CFFI for portability

**Best For:** Large file processing, high-performance I/O, database implementations.

**ocicl recipes:** [mmap](https://github.com/ocicl/mmap/blob/master/README.org)

**ocicl registry names:** `mmap`

---


## pounds

**System Name:** `pounds`

**Purpose:** Provides portable file mappings and related utilities.

**Why Use It:**
- **Memory Mapping**: Portable file memory mapping across platforms
- **Database Support**: Includes simple database utilities
- **Logging**: Built-in logging facilities
- **Binary Streams**: Gray streams support for custom I/O
- **Cross-Platform**: CFFI-based for portability
- **Thread-Safe**: Uses bordeaux-threads for concurrent access
- **MIT License**: Permissive licensing

**Best For:** Applications requiring memory-mapped files, building custom databases, or projects needing portable low-level file I/O.

**ocicl recipes:** [pounds](https://github.com/ocicl/pounds/blob/master/README.org)

**ocicl registry names:** `pounds`

---


## Simple-Finalizer

**System Name:** `simple-finalizer`

**Purpose:** A simple finalizer for Common Lisp when using CFFI.

**Why Use It:**
- **Foreign Object Wrapper**: Wraps a CFFI foreign object together with the function that frees it
- **Explicit Free**: Call `free` to delete the foreign object explicitly
- **GC Finalization**: Frees the object automatically when the wrapper is garbage collected

**Best For:** Managing the lifetime of CFFI foreign objects.

**Note:** Depends on TRIVIAL-GARBAGE and CFFI.

**Upstream:** [Project source](https://github.com/Balooga/Simple-Finalizer)

**ocicl recipes:** [Simple-Finalizer](https://github.com/ocicl/Simple-Finalizer/blob/master/README.org)

**ocicl registry names:** `simple-finalizer`

---


## trivial-mmap

**System Name:** `trivial-mmap`

**Purpose:** A library providing an easy-to-use API for working with memory-mapped files.

**Why Use It:**
- **Memory-Mapped Files**: Maps a file into memory with `mmap-file` and releases it with `munmap-file`
- **Safe Cleanup**: `with-mmap-file` unmaps the file after use
- **Read Helpers**: `mmap-read-byte` and `mmap-read-char` read from a mapped file
- **Accessors**: Exposes pointer, size and offset of the mapped file object

**Best For:** Best for Lisp programs that want a high-level API for working with memory-mapped files.

**Upstream:** [Project source](https://github.com/zodmaner/trivial-mmap)

**ocicl recipes:** [trivial-mmap](https://github.com/ocicl/trivial-mmap/blob/master/README.org)

**ocicl registry names:** `trivial-mmap`

---
