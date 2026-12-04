# Compression: Compression

13 libraries

---

## salza2

**System Name:** `salza2`

**Purpose:** Data compression in ZLIB and DEFLATE formats.

**Why Use It:**
- **Compression**: Compress to zlib/deflate (chipz does decompression)
- **Pure Common Lisp**: No external dependencies
- **BSD License**: Permissive licensing
- **By Zach Beane**: Well-known CL library author

**Best For:** Creating compressed zlib/deflate data.

**Note:** Complement to chipz (compression vs decompression).

**ocicl recipes:** [salza2](https://github.com/ocicl/salza2/blob/master/README.org)

**ocicl registry names:** `salza2`

---


## huffman

**System Name:** `huffman`

**Purpose:** Simple Huffman coding implementation for data compression.

**Why Use It:**
- **Huffman Coding**: Classic compression algorithm
- **Sequence Support**: Works on any CL sequence
- **Simple API**: huffman-encode and huffman-decode
- **Lossless**: Perfect reconstruction
- **Bit Vectors**: Encoded as bit-vectors
- **Type Preservation**: Remembers original sequence type

**Best For:** Text compression, data compression, learning compression algorithms.

**Note:** Very simple implementation. Returns huffman-coding object with bit-vector.

**ocicl recipes:** [huffman](https://github.com/ocicl/huffman/blob/master/README.org)

**ocicl registry names:** `huffman`

---


## cl-lzlib

**System Name:** `lzlib`

**Purpose:** LZMA compression/decompression using bindings to lzlib C library.

**Why Use It:**
- **LZMA Compression**: High compression ratio lzip format support
- **Parallel Compression**: Multi-threaded compression for improved performance
- **Streaming Interface**: Gray streams for compression/decompression
- **Flexible API**: File, stream, and buffer operations
- **Compression Levels**: 0-9 compression levels with customizable parameters
- **Trailing Data Handling**: Options for handling archives with trailing data

**Best For:** File compression, backup systems, data archival requiring high compression ratios.

**Note:** Licensed under GPL-3. Requires lzlib C library.

**ocicl recipes:** [cl-lzlib](https://github.com/ocicl/cl-lzlib/blob/master/README.org)

**Additional ASDF systems:** `cl-lzlib`

**ocicl registry names:** `lzlib`

---


## deoxybyte-gzip

**System Name:** `deoxybyte-gzip`

**Purpose:** Gzip compression and decompression with Gray streams support.

**Why Use It:**
- **Gzip/Gunzip**: Compress and decompress gzip data
- **Gray Streams**: Stream-based compression/decompression
- **Zlib Bindings**: Built on zlib library
- **RFC1952 Support**: Gzip data structure implementation
- **Tunable Parameters**: Control compression levels and parameters

**Best For:** File compression, gzip handling, streaming compression, data archival.

**Note:** GPL v3. By Keith James. Fractionally slower than gzip but 3x slower than gunzip.

**ocicl recipes:** [deoxybyte-gzip](https://github.com/ocicl/deoxybyte-gzip/blob/master/README.org)

**ocicl registry names:** `deoxybyte-gzip`

---


## gzip-stream

**System Name:** `gzip-stream`

**Purpose:** Gzip compression and decompression streams.

**Why Use It:**
- **Stream Interface**: Transparent gzip compression/decompression
- **Gray Streams**: Standard stream protocol implementation
- **Inflate Support**: Full gzip decompression support
- **Memory Efficient**: Stream-based processing for large files

**Best For:** File compression, HTTP gzip handling, data archiving.

**Note:** Version 0.2.8.

**ocicl recipes:** [gzip-stream](https://github.com/ocicl/gzip-stream/blob/master/README.org)

**ocicl registry names:** `gzip-stream`

---


## gzip-stream

**System Name:** `gzip-stream`

**Purpose:** Read and write gzip-compressed streams.

**Why Use It:**
- **Transparent Compression**: Read/write gzip data as regular streams
- **Gray Streams**: Implements standard stream interface via trivial-gray-streams
- **Both Directions**: Support for both compression and decompression
- **Salza2 Integration**: Uses salza2 for compression
- **Flexi-streams**: Character encoding support via flexi-streams
- **Memory Efficient**: Stream-based processing without loading entire files

**Best For:** Applications needing transparent gzip compression/decompression for network protocols, file I/O, or data storage.

---


## trivial-compress

**System Name:** `trivial-compress`

**Purpose:** Compress a directory.

**Why Use It:**
- **Directory Compression**: Compress entire directories
- **Archive**: Archive library support
- **ZIP**: Zip format support
- **Native Tools**: Falls back to system tools
- **Alexandria**: Utility support
- **MIT License**: Permissive license

**Best For:** Applications needing to create compressed archives of directories for distribution or backup.

**ocicl recipes:** [trivial-compress](https://github.com/ocicl/trivial-compress/blob/master/README.org)

**ocicl registry names:** `trivial-compress`

---


## cl-brotli

**System Name:** `cl-brotli`

**Purpose:** Cl-brotli is a library with Common Lisp bindings for the brotli compression library, providing Gray-stream-based compression and decompression.

**Upstream:** [Project source](https://codeberg.org/fsm/cl-brotli)

**ocicl recipes:** [cl-brotli](https://github.com/ocicl/cl-brotli/blob/main/README.org)

**ocicl registry names:** `cl-brotli`

---


## cl-zstd

**System Name:** `cl-zstd`

**Purpose:** Common Lisp bindings to the Zstandard compression library.

**Why Use It:**
- **Fast Compression**: Zstandard offers excellent speed/ratio tradeoff
- **Real-time**: Suitable for real-time compression scenarios
- **CFFI Bindings**: Native library integration for performance
- **Tunable**: Compression levels from fast to high-ratio
- **Modern Algorithm**: Developed by Facebook, widely adopted

**Best For:** Applications needing fast compression/decompression for network protocols, databases, or real-time data processing.

**ocicl recipes:** [cl-zstd](https://github.com/ocicl/cl-zstd/blob/master/README.org)

**ocicl registry names:** `zstd`

---


## hu.dwim.zlib

**System Name:** `hu.dwim.zlib`

**Purpose:** Zlib compression bindings for Common Lisp.

**Upstream:** [Project source](https://github.com/hu-dwim/hu.dwim.zlib)

**ocicl recipes:** [hu.dwim.zlib](https://github.com/ocicl/hu.dwim.zlib/blob/master/README.org)

**ocicl registry names:** `hu.dwim.zlib`

---


## salza

**System Name:** `salza`

**Purpose:** Salza is a Common Lisp compression library that provides an FFI-less interface to the ZLIB and DEFLATE compressed data formats.

**Upstream:** [Project source](http://www.xach.com/lisp/salza/salza-0.7.4.tar.gz)

**ocicl recipes:** [salza](https://github.com/ocicl/salza/blob/master/README.org)

**ocicl registry names:** `salza`

---


## snappy

**System Name:** `snappy`

**Purpose:** Common Lisp implementation of Google's Snappy data compression library.

**Upstream:** [Project source](https://github.com/brown/snappy)

**ocicl recipes:** [snappy](https://github.com/ocicl/snappy/blob/master/README.org)

**ocicl registry names:** `snappy`

---


## thnappy

**System Name:** `thnappy`

**Purpose:** Common Lisp bindings to Google's Snappy compression library.

**Upstream:** [Project source](https://github.com/flambard/thnappy)

**ocicl recipes:** [thnappy](https://github.com/ocicl/thnappy/blob/master/README.org)

---
