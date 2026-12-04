# Data-Formats: Binary-Formats

17 libraries

---

## asn1

**System Name:** `asn1`

**Purpose:** ASN.1 encoder/decoder for Common Lisp.

**Why Use It:**
- **ASN.1 Support**: Encode and decode ASN.1 data structures
- **Base64 Integration**: Works with Base64-encoded ASN.1 data
- **Cryptography**: Essential for working with X.509 certificates, keys, and crypto data
- **Binary Protocols**: Parse and generate ASN.1-based protocols

**Best For:** Cryptographic applications, X.509 certificate handling, and protocols using ASN.1 encoding.

**ocicl recipes:** [asn1](https://github.com/ocicl/asn1/blob/master/README.org)

**ocicl registry names:** `asn1`

---


## cl-db3

**System Name:** `db3`

**Purpose:** DB3 (dBASE III) file format reader.

**Why Use It:**
- **Legacy data**: Read old dBASE database files
- **No dependencies**: Standalone implementation
- **Simple API**: Direct file reading without external tools

**Best For:** Data migration from legacy systems, reading old database exports, and archive access.

**Note:** WTFPL license. By Xach. Lightweight reader-only implementation.

**ocicl recipes:** [cl-db3](https://github.com/ocicl/cl-db3/blob/master/README.org)

**ocicl registry names:** `db3`

---


## cl-ixf

**System Name:** `cl-ixf`

**Purpose:** Tools to handle IBM PC version of IXF (Integration Exchange Format) file format.

**Why Use It:**
- **IBM Format**: Read and write IBM IXF files
- **Data Exchange**: Import/export data from DB2 and other IBM systems
- **Binary Format**: Handle structured binary data files
- **Database Integration**: Work with database import/export workflows

**Best For:** Database migration, IBM DB2 integration, data import/export tools.

**Note:** Specialized for IBM IXF file format handling.

**ocicl recipes:** [cl-ixf](https://github.com/ocicl/cl-ixf/blob/master/README.org)

**Additional ASDF systems:** `ixf`

**ocicl registry names:** `ixf`

---


## cl-libsvm-format

**System Name:** `cl-libsvm-format`

**Purpose:** Fast LibSVM data format reader for Common Lisp.

**Why Use It:**
- **Fast Parsing**: Efficient reader for LibSVM sparse data format
- **Machine Learning**: Standard format for SVM training data
- **Streaming Support**: Process large datasets with streaming interface
- **Sparse Data**: Handles sparse feature vectors efficiently
- **Multiple Lisps**: Works on SBCL, CCL, Allegro CL, ABCL

**Best For:** Machine learning applications, SVM training, reading sparse matrix data.

**ocicl recipes:** [cl-libsvm-format](https://github.com/ocicl/cl-libsvm-format/blob/master/README.org)

**ocicl registry names:** `cl-libsvm-format`

---


## cl-sf3

**System Name:** `cl-sf3`

**Purpose:** Parser and creator for SF3 (Simple File Format Family) files.

**Why Use It:**
- **Multiple Formats**: Support for images, audio, 3D models, rich text, logs, archives
- **Unified Interface**: Single API for all SF3 format types
- **Format Detection**: Automatic file type detection with tell-sf3
- **Binary Structures**: Built on binary-structures for efficiency
- **Extensible**: Easy to add custom SF3 format support
- **Memory and Stream**: Works with pathnames, streams, vectors, and foreign memory

**Best For:** Game asset pipelines, multimedia applications, standardized file storage.

**Note:** zlib License. Implements SF3 standard by Shirakumo.

**ocicl recipes:** [cl-sf3](https://github.com/ocicl/cl-sf3/blob/master/README.org)

**ocicl registry names:** `cl-sf3`

---


## cl-rfc4251

**System Name:** `cl-rfc4251`

**Purpose:** RFC 4251 binary data encoding/decoding for SSH protocols.

**Why Use It:**
- **SSH Data Types**: byte, boolean, uint32, uint64, string, mpint
- **Encode/Decode**: Generic functions for all RFC 4251 types
- **Binary Protocols**: Support for SSH protocol data
- **Name Lists**: Comma-separated name handling
- **Big-Endian**: Proper network byte order

**Best For:** SSH implementations, binary protocols, network programming.

**Note:** Supports all data types from RFC 4251 Section 5 plus extensions.

**ocicl recipes:** [cl-rfc4251](https://github.com/ocicl/cl-rfc4251/blob/master/README.org)

**ocicl registry names:** `cl-rfc4251`

---


## cl-riff

**System Name:** `cl-riff`

**Purpose:** Resource Interchange File Format (RIFF) file container parser.

**Why Use It:**
- **RIFF Files**: Parse WAV, AVI, and other RIFF formats
- **Cross-platform**: Portable RIFF file processing
- **Read/Write**: Both parsing and writing RIFF files
- **Chunk Access**: Methods for chunk-id, chunk-data-size, chunk-data
- **Multimedia**: Primary use for sound and video

**Best For:** Audio file processing, multimedia applications, WAV file handling.

**Note:** Written for cross-platform WAV processing. See also cl-wav.

**ocicl recipes:** [cl-riff](https://github.com/ocicl/cl-riff/blob/master/README.org)

**ocicl registry names:** `cl-riff`

---


## cl-olefs

**System Name:** `cl-olefs`

**Purpose:** OLE File System tools for Common Lisp.

**Why Use It:**
- **OLE Format**: Read and parse OLE/Compound File Binary Format
- **Microsoft Formats**: Access data from old Microsoft Office files
- **Binary Parsing**: Handle structured binary file formats
- **Cross-Platform**: Portable implementation without Windows dependencies

**Best For:** Reading legacy Microsoft document formats and OLE files.

**Note:** Licensed under MIT. Author: Tomas Hlavaty.

**ocicl recipes:** [cl-olefs](https://github.com/ocicl/cl-olefs/blob/master/README.org)

**ocicl registry names:** `cl-olefs`

---


## intel-hex

**System Name:** `intel-hex`

**Purpose:** Library to handle Intel HEX format.

**Why Use It:**
- **Intel HEX**: Read and write Intel HEX files
- **Embedded Systems**: Firmware file format
- **Binary Data**: Convert to/from binary data
- **No Dependencies**: Pure Common Lisp
- **Microcontrollers**: Standard firmware format

**Best For:** Embedded development, firmware tools, binary file conversion.

**Note:** Licensed under MIT. Author: Masayuki Takagi.

**ocicl recipes:** [intel-hex](https://github.com/ocicl/intel-hex/blob/master/README.org)

**ocicl registry names:** `intel-hex`

---


## numpy-file-format

**System Name:** `numpy-file-format`

**Purpose:** Read and write Numpy .npy and .npz files.

**Why Use It:**
- **NumPy Interop**: Exchange array data with Python NumPy
- **Binary Format**: Read/write .npy binary array files
- **Archive Support**: Handle .npz compressed archives
- **IEEE Floats**: Uses ieee-floats for proper float handling
- **Portable**: Works across different platforms
- **Array Loading**: Load NumPy arrays into Lisp arrays
- **Array Storing**: Store Lisp arrays as NumPy files

**Best For:** Exchanging numerical array data between Common Lisp and Python/NumPy applications.

**ocicl recipes:** [numpy-file-format](https://github.com/ocicl/numpy-file-format/blob/master/README.org)

**ocicl registry names:** `numpy-file-format`

---


## apple-binary-plist

**System Names:** `apple-binary-plist`, `apple-binary-plist/cli`

**Purpose:** A minimal-dependency parser for Apple binary property lists (bplist00), with an NSKeyedArchiver unarchiver, a Safari .webarchive resource extractor, and a human-readable structure dumper.

**Why Use It:**
- **bplist00 Parser**: Parses Apple binary property lists as made by `CFBinaryPlist` and `plutil -convert binary1`
- **NSKeyedArchiver**: Includes an unarchiver for `NSKeyedArchiver` data
- **Webarchive Extractor**: Extracts resources from Safari `.webarchive` files
- **Hostile Input**: Bounds-checks lengths, caps nesting depth and budgets, detects cycles, and signals only `plist-error`
- **Dump Tool**: Provides a structure dumper and a standalone `bplist-dump` command-line tool
- **Few Dependencies**: Depends only on `babel`, plus `ieee-floats` on non-SBCL implementations

**Best For:** Reading Apple binary plists, including ones from untrusted sources.

**Upstream:** [Project source](https://github.com/lispnik/apple-binary-plist)

**ocicl recipes:** [apple-binary-plist](https://github.com/ocicl/apple-binary-plist/blob/main/README.org)

**ocicl registry names:** `apple-binary-plist`, `apple-binary-plist/cli`

---


## cl-arrow

**System Names:** `cl-arrow`, `cl-arrow/tests`

**Purpose:** A zero-dependency Common Lisp implementation of Apache Arrow (columnar format + IPC).

**Why Use It:**
- **Zero Dependencies**: Depends only on ANSI Common Lisp, not even a test framework
- **Arrow Format**: Implements the Apache Arrow columnar format and IPC serialization
- **Type System**: Covers integer and float widths, strings, dates, timestamps, decimals, lists, structs, maps, unions and dictionaries
- **pyarrow Interop**: Round-trips with pyarrow in both directions, though pyarrow is never a dependency
- **Streaming**: Incremental stream writing via `open-stream-writer` and `stream-write-batch`
- **Bundle Loading**: `make bundle` makes a single source file for bare Lisps; verified on SBCL, ECL and ABCL

**Best For:** Reading and writing Arrow data and IPC streams from Lisp without foreign dependencies.

**Upstream:** [Project source](https://github.com/atgreen/cl-arrow/archive/refs/tags/v0.1.0.tar.gz)

**ocicl recipes:** [cl-arrow](https://github.com/ocicl/cl-arrow/blob/main/README.org)

---


## cl-nbt

**System Name:** `cl-nbt`

**Purpose:** A library to generate Minecraft bedrock NBT files.

**Why Use It:**
- **Tag Types**: Provides tags for bytes, shorts, integers, longs, floats, doubles, strings, lists and compounds
- **Serialization**: `serialize-tags` writes a tag tree to a file
- **Bedrock Format**: Targets Minecraft Bedrock NBT files

**Best For:** Generating Minecraft Bedrock NBT files from Lisp.

**Upstream:** [Project source](https://github.com/myonX/cl-nbt)

**ocicl recipes:** [cl-nbt](https://github.com/ocicl/cl-nbt/blob/main/README.org)

**ocicl registry names:** `cl-nbt`

---


## cl-uf2

**System Name:** `cl-uf2`

**Purpose:** Common Lisp command line converter between UF2 and raw binary (BIN) formats.

**Why Use It:**
- **UF2 Converter**: Command-line converter between Microsoft UF2 and raw BIN formats
- **Subcommands**: `pack` wraps BIN into UF2 blocks, `dump` unwraps it and `info` shows header details
- **Built With ASDF**: `make build` produces a `uf2` executable

**Best For:** Converting firmware files between UF2 and BIN from the command line.

**Note:** Building requires SBCL with Quicklisp.

**Upstream:** [Project source](https://github.com/turtle-bazon/cl-uf2)

**ocicl recipes:** [cl-uf2](https://github.com/ocicl/cl-uf2/blob/main/README.org)

**ocicl registry names:** `cl-uf2`

---


## romreader

**System Name:** `romreader`

**Purpose:** A library for reading game roms.

**Why Use It:**
- **ROM Parsing**: Extensible reader of ROM formats in portable CL
- **Simple Loading**: `load-rom` parses a ROM in a supported format
- **New Formats**: `defreader` teaches it to parse a new format
- **Rom Accessors**: Access ROM contents with `rom-metadata` and `rom-binary`

**Best For:** Reading metadata and binary data from game ROM files.

**Upstream:** [Project source](https://github.com/kingcons/romreader)

**ocicl recipes:** [romreader](https://github.com/ocicl/romreader/blob/master/README.org)

**ocicl registry names:** `romreader`

---


## vellum-binary

**System Name:** `vellum-binary`

**Purpose:** A custom, binary, file format for VELLUM library.

**Why Use It:**
- **Binary Format**: Custom binary file format for Vellum data frames
- **Compression**: Supports `:zlib` and `:gzip`, or custom algorithms via `make-compressing-stream`
- **Custom Serialization**: `write-elements-callback` and `read-elements-callback` customize per-type serialization
- **Built-In Types**: Handles booleans, fixnums, floats, strings and bytes, with cl-conspack for the rest

**Best For:** Best for saving and loading Vellum data frames in a compact binary file.

**Upstream:** [Project source](https://github.com/sirherrbatka/vellum-binary)

**ocicl recipes:** [vellum-binary](https://github.com/ocicl/vellum-binary/blob/master/README.org)

**ocicl registry names:** `vellum-binary`

---


## wasm-encoder

**System Name:** `wasm-encoder`

**Purpose:** Simple library for generating binary WebAssembly files.

**Why Use It:**
- **Binary WASM**: Serializes a representation of WebAssembly modules to the binary wasm format
- **Value Types**: Value types are plain symbols such as `i32`, `i64`, `f32`, `f64`, `funcref`, `externref`
- **Package Independent**: Type symbols match by name regardless of package

**Best For:** Best for compilers or tools that need to emit WebAssembly binaries from Lisp.

**Upstream:** [Project source](https://github.com/alex-gutev/wasm-encoder)

**ocicl recipes:** [wasm-encoder](https://github.com/ocicl/wasm-encoder/blob/master/README.org)

**ocicl registry names:** `wasm-encoder`

---
