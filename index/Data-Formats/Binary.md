# Data-Formats: Binary

25 libraries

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


## nibbles

**System Name:** `nibbles`

**Purpose:** Binary I/O library for reading/writing 16-, 32-, and 64-bit datatypes.

**Why Use It:**
- **Octet Vectors**: Read/write binary data from vectors
- **Streams**: Direct stream I/O support
- **Endianness**: Little and big endian support
- **IEEE Floats**: single-float and double-float support
- **Setfable**: All reader functions are setfable
- **Compiler Optimizations**: Efficient generated code

**Best For:** Network protocols, file formats, binary data processing.

**Note:** Centralizes binary I/O facilities. Comprehensive and efficient.

**ocicl recipes:** [nibbles](https://github.com/ocicl/nibbles/blob/master/README.org)

**ocicl registry names:** `nibbles`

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


## cl-pack

**System Name:** `cl-pack`

**Purpose:** Perl/PHP/Ruby/Python compatible pack/unpack functions for binary formats.

**Why Use It:**
- **Cross-Language**: Compatible with pack/unpack in Perl, PHP, Ruby, Python
- **Binary Protocols**: Encode/decode binary format protocols
- **Full Features**: Nearly complete Perl pack feature support
- **Endian Safe**: Handles endianness correctly
- **ASDF Integration**: Easy to integrate into systems
- **Type Support**: Numbers, floats, strings, groups, templates

**Best For:** Binary protocols, file formats, cross-language data exchange, C interop.

**Note:** BSD-3-Clause. Developed on x86/Ubuntu/SBCL but should be portable.

**ocicl recipes:** [cl-pack](https://github.com/ocicl/cl-pack/blob/master/README.org)

**ocicl registry names:** `cl-pack`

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


## lisp-binary

**System Name:** `lisp-binary`

**Purpose:** Declare binary formats as structs and then read and write them.

**Why Use It:**
- **Binary Formats**: Define binary data structures declaratively
- **Serialization**: Read and write binary data with struct-like syntax
- **Type Safety**: Strong typing for binary data fields
- **Stream Support**: Works with flexi-streams for flexible I/O

**Best For:** Binary file formats, network protocols, data serialization, binary I/O.

**Note:** GPLv3 license.

**ocicl recipes:** [lisp-binary](https://github.com/ocicl/lisp-binary/blob/master/README.org)

**ocicl registry names:** `lisp-binary`

---


## monkeylib-binary-data

**System Name:** `com.gigamonkeys.binary-data`

**Purpose:** Library for reading and writing binary data with declarative schemas.

**Why Use It:**
- **Binary Parsing**: Declarative binary data structure definitions
- **Read/Write**: Bidirectional binary data processing
- **Common Datatypes**: Pre-defined parsers for common binary formats
- **Schema-based**: Define data structures as schemas

**Best For:** Binary file parsing, network protocol implementation, binary data serialization.

**Note:** Peter Seibel's library. Part of the monkeylib collection.

**ocicl recipes:** [monkeylib-binary-data](https://github.com/ocicl/monkeylib-binary-data/blob/master/README.org)

**ocicl registry names:** `com.gigamonkeys.binary-data`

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


## pack

**System Name:** `pack`

**Purpose:** Pack and unpack binary data via Python-like struct strings.

**Why Use It:**
- **Binary Packing**: Pack data to binary format
- **Struct Strings**: Python struct module-like format strings
- **Unpacking**: Parse binary data to Lisp values
- **IEEE Floats**: Proper float encoding with ieee-floats
- **Endianness**: Control byte order
- **Simple API**: Easy binary serialization
- **Public Domain**: No license restrictions

**Best For:** Binary file format handling, network protocols, and interfacing with systems using packed binary data.

**ocicl recipes:** [pack](https://github.com/ocicl/pack/blob/master/README.org)

**ocicl registry names:** `pack`

---


## apple-binary-plist

**System Names:** `apple-binary-plist`, `apple-binary-plist/cli`

**Purpose:** A minimal-dependency parser for Apple binary property lists (bplist00), with an NSKeyedArchiver unarchiver, a Safari .webarchive resource extractor, and a human-readable structure dumper.

**Upstream:** [Project source](https://github.com/lispnik/apple-binary-plist)

**ocicl recipes:** [apple-binary-plist](https://github.com/ocicl/apple-binary-plist/blob/main/README.org)

**ocicl registry names:** `apple-binary-plist`, `apple-binary-plist/cli`

---


## binstruct

**System Name:** `binstruct`

**Purpose:** Binstruct is a feature-rich declarative binary parsing/emitting library for Common Lisp.

**Upstream:** [Project source](https://github.com/bohonghuang/binstruct)

**ocicl recipes:** [binstruct](https://github.com/ocicl/binstruct/blob/main/README.org)

**ocicl registry names:** `binstruct`

---


## cl-arrow

**System Names:** `cl-arrow`, `cl-arrow/tests`

**Purpose:** A zero-dependency Common Lisp implementation of Apache Arrow (columnar format + IPC).

**Upstream:** [Project source](https://github.com/atgreen/cl-arrow/archive/refs/tags/v0.1.0.tar.gz)

**ocicl recipes:** [cl-arrow](https://github.com/ocicl/cl-arrow/blob/main/README.org)

---


## cl-nbt

**System Name:** `cl-nbt`

**Purpose:** A library to generate Minecraft bedrock NBT files.

**Upstream:** [Project source](https://github.com/myonX/cl-nbt)

**ocicl recipes:** [cl-nbt](https://github.com/ocicl/cl-nbt/blob/main/README.org)

**ocicl registry names:** `cl-nbt`

---


## cl-protobufs

**System Name:** `cl-protobufs`

**Purpose:** Common Lisp protocol buffer implementation.

**Upstream:** [Project source](https://github.com/qitab/cl-protobufs)

**ocicl recipes:** [cl-protobufs](https://github.com/ocicl/cl-protobufs/blob/master/README.org)

---


## cl-uf2

**System Name:** `cl-uf2`

**Purpose:** A Common Lisp library for parsing UF2 files.

**Upstream:** [Project source](https://github.com/turtle-bazon/cl-uf2)

**ocicl recipes:** [cl-uf2](https://github.com/ocicl/cl-uf2/blob/main/README.org)

**ocicl registry names:** `cl-uf2`

---


## protobuf

**System Name:** `protobuf`

**Purpose:** Common Lisp implementation of Google's protocol buffers.

**Upstream:** [Project source](https://github.com/brown/protobuf)

**ocicl recipes:** [protobuf](https://github.com/ocicl/protobuf/blob/master/README.org)

**ocicl registry names:** `protobuf`

---


## s-protobuf

**System Name:** `s-protobuf`

**Purpose:** Protocol Buffers in Common Lisp.

**Upstream:** [Project source](https://github.com/ndantam/s-protobuf)

**ocicl recipes:** [s-protobuf](https://github.com/ocicl/s-protobuf/blob/master/README.org)

---


## simpbin

**System Name:** `simpbin`

**Purpose:** A common lisp library to store data in a simple binary format.

**Upstream:** [Project source](https://github.com/fstamour/simpbin)

**ocicl recipes:** [simpbin](https://github.com/ocicl/simpbin/blob/master/README.org)

**ocicl registry names:** `simpbin`

---


## utilities.binary-dump

**System Name:** `utilities.binary-dump`

**Purpose:** Functions for printing binary data (subset of the od(1) UNIX tool).

**Upstream:** [Project source](https://github.com/scymtym/utilities.binary-dump)

**ocicl recipes:** [utilities.binary-dump](https://github.com/ocicl/utilities.binary-dump/blob/master/README.org)

**ocicl registry names:** `utilities.binary-dump`

---


## varint

**System Name:** `varint`

**Purpose:** Variable-size integer encoding and decoding for Common Lisp.

**Upstream:** [Project source](https://github.com/brown/protobuf)

**ocicl recipes:** [varint](https://github.com/ocicl/varint/blob/master/README.org)

**ocicl registry names:** `varint`

---


## vellum-binary

**System Name:** `vellum-binary`

**Purpose:** A custom, binary, file format for VELLUM library.

**Upstream:** [Project source](https://github.com/sirherrbatka/vellum-binary)

**ocicl recipes:** [vellum-binary](https://github.com/ocicl/vellum-binary/blob/master/README.org)

**ocicl registry names:** `vellum-binary`

---


## wasm-encoder

**System Name:** `wasm-encoder`

**Purpose:** Simple library for generating binary WebAssembly files.

**Upstream:** [Project source](https://github.com/alex-gutev/wasm-encoder)

**ocicl recipes:** [wasm-encoder](https://github.com/ocicl/wasm-encoder/blob/master/README.org)

**ocicl registry names:** `wasm-encoder`

---
