# System: Streams

19 libraries

---

## trivial-gray-streams

**System Name:** `trivial-gray-streams`

**Purpose:** Portability layer for Gray streams across CL implementations.

**Why Use It:**
- **Gray Streams**: User-defined stream classes and methods
- **Portable**: Works across all major CL implementations
- **Stream Extension**: Create custom stream types
- **Thin Layer**: Minimal compatibility wrapper
- **Standard Interface**: Unified API despite implementation differences
- **Extensions**: Includes stream-file-position, stream-read/write-sequence
- **Well-Adopted**: Used by many libraries

**Best For:** Implementing custom stream types portably.

**Note:** Essential for libraries that define new stream classes.

**ocicl recipes:** [trivial-gray-streams](https://github.com/ocicl/trivial-gray-streams/blob/main/README.org)

**ocicl registry names:** `trivial-gray-streams`

---


## bitio

**System Name:** `bitio`

**Purpose:** Library for processing octet streams as bit streams with arbitrary bit-endianness.

**Why Use It:**
- **Bit-level Reading**: Read individual bits or arbitrary bit counts from streams
- **Flexible Endianness**: Support for both big-endian and little-endian bit ordering
- **Integer Reading**: Read multi-byte integers with configurable bit and byte endianness
- **Stream Wrapping**: Wraps any octet stream including FAST-IO
- **Binary Format Parsing**: Ideal for parsing complex binary formats like FLAC

**Best For:** Binary file format parsing, protocol implementation, media codec development, embedded systems communication.

**Note:** Read-only currently, write support not yet implemented. Works with any (unsigned-byte 8) stream.

**ocicl recipes:** [bitio](https://github.com/ocicl/bitio/blob/master/README.org)

**ocicl registry names:** `bitio`

---


## changed-stream

**System Name:** `changed-stream`

**Purpose:** Apply changes to a stream without modifying the underlying stream.

**Why Use It:**
- **Non-destructive Edits**: Modify stream content without changing source
- **Composable Changes**: Stack multiple changed-streams for complex transformations
- **Efficient Read-sequence**: Optimized implementation for bulk reads
- **Full Stream Support**: Supports read-char, peek-char, file-position
- **Insert/Delete/Replace**: Flexible modification operations
- **Stream Extension**: Can extend or shrink effective stream length

**Best For:** Stream preprocessing, text transformation, testing stream readers, virtual file modifications.

**Note:** LGPL2 License. Source stream must be at position 0. Read-only, no write operations supported.

**ocicl recipes:** [changed-stream](https://github.com/ocicl/changed-stream/blob/master/README.org)

**ocicl registry names:** `changed-stream`

---


## circular-streams

**System Name:** `circular-streams`

**Purpose:** Circularly readable streams that automatically reset to beginning after reaching EOF.

**Why Use It:**
- **Automatic Reset**: Stream position resets to 0 when EOF is reached, enabling continuous reading
- **Gray Streams Implementation**: Uses portable trivial-gray-streams for compatibility
- **Simple Wrapper**: Easy to wrap any existing stream with circular behavior
- **Read-Sequence Support**: Works with both read-char and read-sequence operations
- **Fast I/O**: Built on fast-io library for efficient stream operations

**Best For:** Processing repeating data patterns, testing with finite datasets that need to cycle, and applications requiring continuous data streams without manual repositioning.

**Note:** LLGPL license. Originally written for Clack. Only works with octet streams that support read-byte. Depends on fast-io and trivial-gray-streams.

**ocicl recipes:** [circular-streams](https://github.com/ocicl/circular-streams/blob/master/README.org)

**ocicl registry names:** `circular-streams`

---



## cl-bus

**System Name:** `cl-bus`

**Purpose:** Almost referentially transparent interface for stream operations.

**Why Use It:**
- **Referential Transparency**: Provides more functional approach to stream handling
- **Stream Abstraction**: Clean interface layer over Common Lisp streams
- **BSD Licensed**: Permissive BSD-3 license for free use

**Best For:** Functional programming approaches to I/O, applications requiring cleaner stream semantics, and projects valuing referential transparency.

**Note:** BSD-3 licensed. Author: Thomas Bartscher. Version 0.0.1. Minimal documentation available.

**ocicl recipes:** [cl-bus](https://github.com/ocicl/cl-bus/blob/master/README.org)

**ocicl registry names:** `cl-bus`

---


## cl-stream

**System Name:** `cl-stream`

**Purpose:** Evented I/O stream library for any data type with non-blocking support.

**Why Use It:**
- **Generic Streams**: Work with any element type, not just characters/bytes
- **Non-blocking I/O**: Configurable blocking behavior
- **Unified API**: read/write for any element type
- **Buffered Streams**: Built-in buffering support
- **Gray Streams**: Compatible with Gray streams via stream-gray system
- **Flexible**: Sequence and string stream abstractions

**Best For:** Network I/O, custom stream types, non-blocking operations, protocol implementations.

**Note:** Clean abstraction over Common Lisp streams with modern I/O patterns.

**ocicl recipes:** [cl-stream](https://github.com/ocicl/cl-stream/blob/master/README.org)

**ocicl registry names:** `cl-stream`

---


## everblocking-stream

**System Name:** `everblocking-stream`

**Purpose:** A stream that always blocks and never has data available.

**Why Use It:**
- **Testing Tool**: Useful for testing stream blocking behavior
- **Gray Streams**: Implements trivial-gray-streams protocol
- **Simple Implementation**: Minimal, focused functionality
- **Debugging Aid**: Help identify stream handling issues

**Best For:** Testing stream-based code, debugging I/O behavior.

**Note:** Licensed under Public Domain. Author: Michał "phoe" Herda. Version 1.0.

**ocicl recipes:** [everblocking-stream](https://github.com/ocicl/everblocking-stream/blob/master/README.org)

**ocicl registry names:** `everblocking-stream`

---


## everblocking-stream

**System Name:** `everblocking-stream`

**Purpose:** A stream that always blocks and never has data available.

**Why Use It:**
- **Testing**: Useful for testing blocking stream behavior
- **Gray Streams**: Implements trivial-gray-streams interface
- **Stream Simulation**: Simulate blocking stream conditions
- **Public Domain**: Completely free to use
- **Minimal**: Single-file implementation
- **Stream Abstraction**: Test code that handles blocking streams

**Best For:** Testing and debugging code that handles blocking streams, or simulating special stream conditions.

---


## nibbles-streams

**System Name:** `nibbles-streams`

**Purpose:** Binary stream utilities using nibbles library.

**Why Use It:**
- **Binary I/O**: Convenient binary stream operations
- **Nibbles Integration**: Uses nibbles for byte operations
- **Gray Streams**: Custom stream implementation
- **Signed Octets**: Handle signed byte values
- **Serapeum Utilities**: Uses serapeum for helpers

**Best For:** Applications needing convenient binary I/O operations on streams.

**ocicl recipes:** [nibbles-streams](https://github.com/ocicl/nibbles-streams/blob/master/README.org)

**ocicl registry names:** `nibbles-streams`

---


## nontrivial-gray-streams

**System Name:** `nontrivial-gray-streams`

**Purpose:** A compatibility layer for Gray streams including extensions.

**Why Use It:**
- **Gray Streams**: Unified Gray streams interface
- **Extensions**: Additional stream operations
- **Cross-Implementation**: Works on ABCL, Allegro, CCL, SBCL, etc.
- **Compatibility Layer**: Smooth over implementation differences
- **Modern Interface**: Enhanced beyond basic Gray streams

**Best For:** Libraries implementing custom stream types that need maximum portability and enhanced Gray streams features.

**ocicl recipes:** [nontrivial-gray-streams](https://github.com/ocicl/nontrivial-gray-streams/blob/master/README.org)

**ocicl registry names:** `nontrivial-gray-streams`

---


## with-output-to-stream

**System Name:** `with-output-to-stream`

**Purpose:** Provides a simple way of directing output to a stream according to the concise and intuitive semantics of FORMAT's stream argument.

**Why Use It:**
- **Output Direction**: Flexible stream output control
- **FORMAT Semantics**: Uses FORMAT's stream argument conventions
- **Simple API**: Clean, intuitive interface
- **T/NIL Support**: Standard stream designators
- **No Dependencies**: Pure Common Lisp
- **Public Domain**: Unlicensed

**Best For:** Libraries needing flexible output redirection with FORMAT-like stream argument handling.

**ocicl recipes:** [with-output-to-stream](https://github.com/ocicl/with-output-to-stream/blob/master/README.org)

**ocicl registry names:** `with-output-to-stream`

---


## buffered-streams

**System Name:** `buffered-streams`

**Purpose:** A library that provides buffering for underlying streams, avoiding frequent I/O operations during frequent seeking to improve performance.

**Upstream:** [Project source](https://github.com/bohonghuang/buffered-streams)

**ocicl recipes:** [buffered-streams](https://github.com/ocicl/buffered-streams/blob/main/README.org)

**ocicl registry names:** `buffered-streams`

---


## privacy-output-stream

**System Name:** `privacy-output-stream`

**Purpose:** A Common Lisp output stream that masks secret strings.

**Upstream:** [Project source](https://github.com/atgreen/privacy-output-stream)

**ocicl recipes:** [privacy-output-stream](https://github.com/ocicl/privacy-output-stream/blob/master/README.org)

**ocicl registry names:** `privacy-output-stream`

---


## redirect-stream

**System Name:** `redirect-stream`

**Purpose:** A level of indirection for streams, implemented as a gray-stream.

**Upstream:** [Project source](https://codeberg.org/shinmera/redirect-stream)

**ocicl recipes:** [redirect-stream](https://github.com/ocicl/redirect-stream/blob/master/README.org)

**ocicl registry names:** `redirect-stream`

---


## sb-vector-io

**System Name:** `sb-vector-io`

**Purpose:** Writing and reading raw vector data in SBCL.

**Upstream:** [Project source](https://github.com/nikodemus/sb-vector-io)

**ocicl recipes:** [sb-vector-io](https://github.com/ocicl/sb-vector-io/blob/master/README.org)

**ocicl registry names:** `sb-vector-io`

---


## srfi-6

**System Name:** `srfi-6`

**Purpose:** SRFI-6 for CL: Basic String Ports.

**Upstream:** [Project source](https://github.com/g000001/srfi-6)

**ocicl recipes:** [srfi-6](https://github.com/ocicl/srfi-6/blob/master/README.org)

**ocicl registry names:** `srfi-6`

---


## trivial-bit-streams

**System Name:** `trivial-bit-streams`

**Purpose:** Flexible buffered bit streams.

**Upstream:** [Project source](https://github.com/Lovesan/trivial-bit-streams)

**ocicl recipes:** [trivial-bit-streams](https://github.com/ocicl/trivial-bit-streams/blob/master/README.org)

**ocicl registry names:** `trivial-bit-streams`

---


## trivial-octet-streams

**System Name:** `trivial-octet-streams`

**Purpose:** A Common Lisp library for octet input and output streams analogous to string streams.

**Upstream:** [Project source](https://github.com/sharplispers/trivial-octet-streams)

**ocicl recipes:** [trivial-octet-streams](https://github.com/ocicl/trivial-octet-streams/blob/master/README.org)

**ocicl registry names:** `trivial-octet-streams`

---


## utf8-input-stream

**System Name:** `utf8-input-stream`

**Purpose:** A UTF-8 string input stream over a binary stream for Common Lisp.

**Upstream:** [Project source](https://github.com/veer66/utf8-input-stream)

**ocicl recipes:** [utf8-input-stream](https://github.com/ocicl/utf8-input-stream/blob/main/README.org)

---
