# Utilities: Binary

3 libraries

---

## cl-intbytes

**System Name:** `cl-intbytes`

**Purpose:** Convert between integers and byte arrays.

**Why Use It:**
- **Serialization**: Convert integers to/from byte representations
- **Endianness**: Handle big-endian and little-endian formats
- **Binary Protocols**: Work with binary data formats

**Best For:** Binary protocols, serialization, network programming.

**Note:** Integer to byte array conversion utilities.

**ocicl recipes:** [cl-intbytes](https://github.com/ocicl/cl-intbytes/blob/master/README.org)

**ocicl registry names:** `cl-intbytes`

---


## swap-bytes

**System Name:** `swap-bytes`

**Purpose:** Optimized byte-swapping primitives for endianness conversion.

**Why Use It:**
- **Endianness**: Convert between byte orders
- **Optimized**: Implementation-specific optimizations (SBCL, CCL)
- **Network Byte Order**: Network order conversions
- **Binary Data**: Essential for binary protocol handling
- **Portable**: Fallback for unsupported implementations
- **MIT License**: Permissive licensing

**Best For:** Network protocols, binary file formats, or any application requiring efficient byte-order conversions.

**ocicl recipes:** [swap-bytes](https://github.com/ocicl/swap-bytes/blob/master/README.org)

**ocicl registry names:** `swap-bytes`

---


## romreader

**System Name:** `romreader`

**Purpose:** A library for reading game roms.

**Upstream:** [Project source](https://github.com/kingcons/romreader)

**ocicl recipes:** [romreader](https://github.com/ocicl/romreader/blob/master/README.org)

**ocicl registry names:** `romreader`

---
