# Compression: Codecs

17 libraries

---

## 3bz

**System Name:** `3bz`

**Purpose:** Pure Common Lisp implementation of deflate/zlib/gzip decompression (RFC 1951, 1950, 1952).

**Why Use It:**
- **No FFI Required**: Pure Lisp implementation means no foreign library dependencies
- **Multiple Input Sources**: Decompress from vectors, FFI pointers (mmap), or streams
- **Performance**: Competitive with FFI-based solutions when working with vectors/pointers
- **Flexible API**: Easy API for simple cases, full API for streaming and chunked processing
- **Memory Mapping Support**: Efficiently decompress from memory-mapped files via foreign pointers
- **Format Support**: Handles deflate, zlib, and gzip compressed data

**Best For:** Applications needing compression support without FFI dependencies, or those working with memory-mapped compressed data.

**Note:** Stream API is currently very slow and may be rewritten; vector/pointer API is recommended for performance.

**ocicl recipes:** [3bz](https://github.com/ocicl/3bz/blob/master/README.org)

**ocicl registry names:** `3bz`

---


## chipz

**System Name:** `chipz`

**Purpose:** Decompression library for deflate, zlib, and gzip.

**Why Use It:**
- **Multiple Formats**: Deflate, zlib, gzip
- **Pure Common Lisp**: No external dependencies
- **Gray Streams**: Optional Gray streams support
- **Portable**: Works across many implementations
- **BSD License**: Permissive licensing

**Best For:** Decompressing gzip/zlib/deflate data.

**Note:** By Nathan Froyd. Version 0.8.

**ocicl recipes:** [chipz](https://github.com/ocicl/chipz/blob/main/README.org)

**ocicl registry names:** `chipz`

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


## cl-lzma

**System Name:** `cl-lzma`

**Purpose:** CFFI wrapper around LZMA SDK for LZMA compression/decompression.

**Why Use It:**
- **LZMA Support**: Access to official LZMA SDK functionality
- **Pre-Built Binaries**: Includes Windows, Linux, macOS binaries (x32/x64)
- **No Pure Lisp Alternative**: Necessary due to LZMA SDK complexity and lack of documentation
- **CFFI Integration**: Standard CFFI interface

**Best For:** Applications requiring LZMA compression when cl-lzlib isn't suitable.

**Note:** Based on official LZMA SDK from Igor Pavlov.

**ocicl recipes:** [cl-lzma](https://github.com/ocicl/cl-lzma/blob/master/README.org)

**ocicl registry names:** `cl-lzma`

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


## Deflate

**System Name:** `deflate`

**Purpose:** RFC 1951 Deflate decompression implementation.

**Why Use It:**
- **Deflate Decompression**: Decompress data compressed with Deflate algorithm
- **Standard Compliance**: Implements RFC 1951 specification
- **Single File**: Compact implementation in a single file
- **Pure Lisp**: Portable across Common Lisp implementations

**Best For:** Decompressing Deflate-compressed data in ZIP files and network protocols.

**Note:** Licensed under MIT. Author: Pierre R. Mai.

**ocicl recipes:** [Deflate](https://github.com/ocicl/Deflate/blob/master/README.org)

**ocicl registry names:** `deflate`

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


## zlib

**System Name:** `zlib`

**Purpose:** ZLIB compression library wrapper.

**Why Use It:**
- **ZLIB Compression**: Access to zlib compression
- **Deflate Algorithm**: Industry-standard compression
- **Lightweight**: Minimal wrapper
- **Compression/Decompression**: Full zlib functionality
- **LLGPL License**: Free software licensing

**Best For:** Applications needing zlib compression without heavyweight dependencies.

**ocicl recipes:** [zlib](https://github.com/ocicl/zlib/blob/master/README.org)

**ocicl registry names:** `zlib`

---


## cl-brotli

**System Name:** `cl-brotli`

**Purpose:** Cl-brotli is a library with Common Lisp bindings for the brotli compression library, providing Gray-stream-based compression and decompression.

**Why Use It:**
- **Brotli Bindings**: Common Lisp bindings for the brotli compression library
- **Gray Streams**: Compression and decompression through Gray streams
- **cl-zstd Style**: File structure, class design and API naming follow cl-zstd
- **SSE Backend**: Used as the brotli backend in datastar-cl

**Best For:** Brotli-compressing or decompressing streams from Lisp, particularly for readers familiar with cl-zstd.

**Note:** Functional but not thoroughly tested.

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


## decompress

**System Name:** `semz.decompress`

**Purpose:** A pure Common Lisp decompression library.

**Why Use It:**
- **Many Formats**: Supports Deflate, zlib, gzip, bzip2, LZMA, LZMA2 and XZ
- **Defensive**: Edge cases are detected and malformed data is rejected early; no FFI is used anywhere
- **No Overreads**: Reading a well-formed member from a byte stream reads no bytes past the end of the compressed data
- **Hard To Misuse**: Single-member and multi-member data have separate functions, and integrity checks run automatically

**Best For:** Safely decompressing untrusted data in pure Common Lisp.

**Note:** Decompression only; a compressor is highly unlikely.

**Upstream:** [Project source](https://github.com/se-mz/decompress)

**ocicl recipes:** [decompress](https://github.com/ocicl/decompress/blob/master/README.org)

**ocicl registry names:** `semz.decompress`

---


## hu.dwim.zlib

**System Name:** `hu.dwim.zlib`

**Purpose:** Zlib compression bindings for Common Lisp.

**Why Use It:**
- **Complete FFI**: CFFI/C2FFI definitions generated from the C headers for zlib
- **Deflate And Gzip**: zlib's gzip format can be used for compressing HTTP responses
- **Raw Interface**: The raw FFI is almost complete, apart from some `va_list` parts, with no overlay API

**Best For:** Calling zlib directly for deflate or gzip compression from Lisp.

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

**Why Use It:**
- **Snappy Compression**: Common Lisp implementation of Google's Snappy compression library
- **Octet Vectors**: Compresses and uncompresses vectors of `(unsigned-byte 8)` between given index and limit
- **Size Queries**: `maximum-compressed-length` and `uncompressed-length` report buffer sizes

**Best For:** Compressing and decompressing octet vectors in the Snappy format from Lisp.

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
