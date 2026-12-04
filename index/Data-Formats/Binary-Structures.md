# Data-Formats: Binary-Structures

17 libraries

---

## binary-io

**System Name:** `binary-io`

**Purpose:** Binary file parsing (drop-in replacement for monkeylib-binary-data).

**Why Use It:**
- **Practical Binary Files**: Based on Peter Seibel's book chapter
- **Define Binary Types**: `define-binary-type` macro
- **Reader/Writer**: Automatic reader and writer generation
- **Size Calculation**: Calculate octet size of binary types
- **Endianness Support**: Handle byte order
- **Stream-based**: Work with binary streams
- **Common Datatypes**: Built-in common binary types

**Best For:** Parsing binary file formats, protocol implementations.

**Note:** Recommended by Practical Common Lisp book.

**ocicl recipes:** [binary-io](https://github.com/ocicl/binary-io/blob/master/README.org)

**ocicl registry names:** `binary-io`

---


## binary-parser

**System Name:** `binary-parser`

**Purpose:** Toolset for parsing binary data formats.

**Why Use It:**
- **Primitive Types**: Readers for common binary data types
- **Simple API**: Straightforward primitive parsing
- **MIT License**: Permissive licensing
- **Alpha Status**: API may change

**Best For:** Basic binary data parsing, building block for parsers.

**Note:** Early stage library focusing on primitives.

**ocicl recipes:** [binary-parser](https://github.com/ocicl/binary-parser/blob/master/README.org)

**ocicl registry names:** `binary-parser`

---


## binary-structures

**System Name:** `binary-structures`

**Purpose:** Compiler for parsing binary files and structures.

**Why Use It:**
- **Structure Compiler**: Generate readers/writers from definitions
- **Multiple Backends**: Streams, octet vectors, memory pointers
- **Extensible Protocol**: Add custom storage backends
- **`define-io-structure`**: Main macro for definitions
- **Include Support**: Structure inheritance
- **Case Analysis**: Conditional field types
- **Flexible**: Rich structure definition capabilities

**Best For:** Complex binary format parsing, file format implementations.

**Note:** Repository moved to Codeberg (Shinmera migration).

**ocicl recipes:** [binary-structures](https://github.com/ocicl/binary-structures/blob/main/README.org)

**ocicl registry names:** `binary-structures`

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


## binary-types

**System Name:** `binary-types`

**Purpose:** Declarative specification of binary file readers and writers for parsing octet-based binary formats.

**Why Use It:**
- **Declarative Mapping**: Define mapping between Lisp objects and binary representations in single nested declaration statements
- **Comprehensive Types**: Supports signed/unsigned integers, enums, bitfields, strings, floats, arrays, and compound records
- **Endianness Control**: Configurable big-endian or little-endian byte ordering via *endian* special variable
- **Class/Struct Mapping**: Maps binary records to DEFCLASS classes or DEFSTRUCT structs with slot-level binary type specifications
- **IEEE-754 Support**: Native support for 32/64-bit IEEE-754 floats including NaN and infinities
- **Production Use**: Used by numerous projects including slitch, live-control, cl-websocket, cl-evdev, and ovomorph

**Best For:** Parsing binary file formats, network protocol implementation, reading game data files, working with binary data formats (ELF, image formats, etc.), and low-level file I/O requiring precise byte-level control.

**Note:** BSD-3-Clause License. Original author: Frode Vatvedt Fjeld (1999-2003). Maintainer: Steven Nunez. Dependencies: ieee-floats, array-operations. Based on chapter 24 of "Practical Common Lisp". Performance relies on individual READ-BYTE/WRITE-BYTE operations.

**ocicl recipes:** [binary-types](https://github.com/ocicl/binary-types/blob/master/README.org)

**ocicl registry names:** `binary-types`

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


## nail

**System Name:** `nail`

**Purpose:** Library providing convenient functions for working with linear algebra, statistics and probability.

**Why Use It:**
- **Linear Algebra**: Matrix and vector operations
- **Statistics**: Statistical functions
- **Probability**: Probability distributions
- **Plotting**: Uses eazy-gnuplot for visualization
- **Utilities**: Mathematical utility functions
- **Re-export**: Uses cl-reexport for clean API

**Best For:** Scientific computing and data analysis applications needing basic linear algebra and statistics.

**ocicl recipes:** [nail](https://github.com/ocicl/nail/blob/master/README.org)

**ocicl registry names:** `nail`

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


## binstruct

**System Name:** `binstruct`

**Purpose:** Binstruct is a feature-rich declarative binary parsing/emitting library for Common Lisp.

**Why Use It:**
- **Declarative Structures**: Defines binary structures for both encoding and decoding
- **Rich Field Types**: Arbitrary-width integers, IEEE 754 floats, bitfields, magic validation, strings and arrays
- **Pointers and Unions**: Resolves global and local pointers lazily and selects types at runtime for tagged unions
- **Compiled Accessors**: Monomorphized readers and writers without runtime generic dispatch
- **I/O Backends**: Works with octet vectors and streams

**Best For:** Parsing and emitting binary file or wire formats from declarative structure definitions.

**Note:** Not on Quicklisp; parsonic and buffered-streams must be cloned into local-projects.

**Upstream:** [Project source](https://github.com/bohonghuang/binstruct)

**ocicl recipes:** [binstruct](https://github.com/ocicl/binstruct/blob/main/README.org)

**ocicl registry names:** `binstruct`

---


## packet

**System Name:** `packet`

**Purpose:** Library for defining C-style structures and packing/unpacking them into Common Lisp arrays.

**Why Use It:**
- **C-Style Structures**: `defpacket` defines C-style structures that expand to a CLOS class plus pack/unpack code
- **Pack And Unpack**: `pack` fills a buffer from an object and `unpack` extracts an object from a buffer
- **Primitive Types**: Provides 8, 16, 32 and 64 bit integers, 32/64-bit floats, characters and arrays such as strings
- **Bitwise Flags**: Includes utilities such as `defflags` for bitwise flags

**Best For:** Best for encoding and decoding UDP packets or other binary data such as mmap'ed files.

**Upstream:** [Project source](https://github.com/fjames86/packet)

**ocicl recipes:** [packet](https://github.com/ocicl/packet/blob/master/README.org)

**ocicl registry names:** `packet`

---


## simpbin

**System Name:** `simpbin`

**Purpose:** A common lisp library to store data in a simple binary format.

**Why Use It:**
- **Binary Storage**: Stores data in a simple binary format on streams
- **Typed Read/Write**: Read and write functions for integers (32-bit or varint), octets, strings and bit-vectors
- **Optional Header**: Optional 8 byte header made of a `BINS` signature and four reserved bytes
- **No Limits**: No size limits, no index, unstructured

**Best For:** Storing many strings or values in a simple length-prefixed flat file.

**Upstream:** [Project source](https://github.com/fstamour/simpbin)

**ocicl recipes:** [simpbin](https://github.com/ocicl/simpbin/blob/master/README.org)

**ocicl registry names:** `simpbin`

---


## utilities.binary-dump

**System Name:** `utilities.binary-dump`

**Purpose:** Functions for printing binary data (subset of the od(1) UNIX tool).

**Why Use It:**
- **od-Style Dumps**: Formats binary data in some of the ways supported by the od(1) UNIX program
- **Base Selection**: `binary-dump` takes a `:base` argument such as 16 for hexadecimal
- **Octet Vectors**: Dumps octet vectors, as shown with nibbles in the tutorial

**Best For:** Best for printing hex or octal dumps of binary data from Lisp.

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
