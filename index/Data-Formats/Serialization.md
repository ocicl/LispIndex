# Data-Formats: Serialization

22 libraries

---

## cl-binary-store

**System Name:** `cl-binary-store`

**Purpose:** Super fast serializer/deserializer for Common Lisp objects to compact binary format.

**Why Use It:**
- **Blazing Fast**: Lightning-fast serialization, especially on SBCL
- **Circular References**: Full support for circular object graphs
- **Equality Preservation**: Maintains object equality across serialization
- **Full CL Types**: Supports the complete Common Lisp type system
- **Specialized Arrays**: Optimized for specialized numeric arrays
- **Versioned**: Built-in versioning support
- **Cross-Platform**: Binary files compatible across different Lisp implementations
- **Safety**: Protection against malicious input

**Best For:** High-performance object persistence and caching with complex object graphs.

**Note:** Not for cross-language communication - use JSON/MessagePack for that.

**ocicl recipes:** [cl-binary-store](https://github.com/ocicl/cl-binary-store/blob/master/README.org)

**ocicl registry names:** `cl-binary-store`

---


## cl-bson

**System Name:** `cl-bson`

**Purpose:** BSON (Binary JSON) encoder/decoder for MongoDB.

**Why Use It:**
- **BSON Support**: Encode and decode BSON documents
- **MongoDB**: Essential for MongoDB integration
- **Reader Macros**: Optional reader macros for BSON syntax
- **Document Support**: Full BSON document support
- **Type Coverage**: Support for BSON types including ObjectID

**Best For:** MongoDB applications and BSON data processing.

**ocicl recipes:** [cl-bson](https://github.com/ocicl/cl-bson/blob/master/README.org)

**ocicl registry names:** `cl-bson`

---


## cl-marshal

**System Name:** `marshal`

**Purpose:** Simple and fast marshalling/serialization of Lisp datastructures.

**Why Use It:**
- **Fast Serialization**: Quick conversion of objects to/from strings
- **Streams**: Put objects on streams and revive them
- **CLOS Support**: Minimal changes to make CLOS objects serializable
- **Simple API**: Easy `marshal` and `unmarshal` functions
- **Finished Project**: Stable, working functionality

**Best For:** Simple object persistence and serialization needs.

**ocicl recipes:** [cl-marshal](https://github.com/ocicl/cl-marshal/blob/master/README.org)

---


## cl-messagepack

**System Name:** `cl-messagepack`

**Purpose:** MessagePack serialization format implementation.

**Why Use It:**
- **MessagePack**: Efficient binary serialization format
- **Encoding/Decoding**: Full MessagePack support
- **Extended Types**: Support for Lisp-specific extended types
- **Compact**: More compact than JSON for binary data
- **SBCL Floats**: Full floating point support on SBCL

**Best For:** Efficient binary serialization, especially for data exchange with non-Lisp systems.

**ocicl recipes:** [cl-messagepack](https://github.com/ocicl/cl-messagepack/blob/master/README.org)

**ocicl registry names:** `cl-messagepack`

---


## cl-conspack

**System Name:** `cl-conspack`

**Purpose:** CONSPACK serialization format (like MessagePack with references).

**Why Use It:**
- **Rich Types**: Arrays, lists, maps, numbers, strings, symbols, etc.
- **References**: Supports circular and shared structure references
- **Compact**: Binary encoding for efficiency
- **Security**: More security-focused than JSON/MessagePack
- **CLOS Support**: Serialize/deserialize CLOS objects
- **Properties**: Attach metadata to encoded objects
- **NewBSD License**: Permissive licensing

**Best For:** Wire protocol, serialization with references, CLOS object persistence.

**Note:** More feature-rich than MessagePack; handles Lisp data structures well.

**ocicl recipes:** [cl-conspack](https://github.com/ocicl/cl-conspack/blob/master/README.org)

**ocicl registry names:** `cl-conspack`

---


## cl-bencode

**System Name:** `bencode`

**Purpose:** Bencode encoding/decoding library (BitTorrent format).

**Why Use It:**
- **BitTorrent**: Standard encoding for .torrent files
- **Four Types**: Byte strings, integers, lists, dictionaries
- **Character Encoding**: Supports multiple encodings via flexi-streams
- **Binary Strings**: Configurable binary vs text handling
- **Roundtrip**: Proven with real-world torrent files
- **MIT License**: Permissive licensing
- **Simple**: Straightforward API

**Best For:** Working with BitTorrent files, bencode data exchange.

**Note:** Essential for any BitTorrent-related applications.

**ocicl recipes:** [cl-bencode](https://github.com/ocicl/cl-bencode/blob/master/README.org)

**ocicl registry names:** `bencode`

---


## marshal

**System Name:** `marshal`

**Purpose:** Simple object serialization and deserialization for Common Lisp.

**Why Use It:**
- **dump**: Serialize objects to bytes
- **load**: Deserialize bytes back to objects
- **Lists & Vectors**: Handles nested structures
- **Hash Tables**: Preserves hash table test functions
- **CLOS Objects**: Serializes custom classes
- **Circular References**: Handles self-referential objects

**Best For:** Object persistence, data serialization, save/load functionality.

**Note:** Use cases demonstrate round-trip serialization for various data types.

**ocicl recipes:** [marshal](https://github.com/ocicl/marshal/blob/master/README.org)

**Additional ASDF systems:** `fmarshal`

**ocicl registry names:** `fmarshal`, `marshal`

---


## cl-store

**System Name:** `cl-store`

**Purpose:** Portable serialization of Common Lisp data types to streams.

**Why Use It:**
- **store/restore**: Simple API for saving/loading Lisp objects
- **Stream Support**: Serialize to files or streams
- **Setfable restore**: (incf (restore place)) for serialized counters
- **Multiple Backends**: Pluggable backend system (*default-backend*)
- **Circularity Tracking**: Handles circular structures (configurable)
- **Performance Tuning**: *store-hash-size*, *restore-hash-size*, *check-for-circs* for optimization
- **Error Handling**: store-error and restore-error conditions

**Best For:** Object persistence, saving application state, data serialization, caching.

**Note:** Version 0.8.11. cl-store-xml backend deprecated. Manual in docs/cl-store.texi.

**ocicl recipes:** [cl-store](https://github.com/ocicl/cl-store/blob/master/README.org)

**ocicl registry names:** `cl-store`

---


## cbor

**System Name:** `cbor`

**Purpose:** Fast CBOR (RFC 8949) encoder/decoder for Common Lisp with support for timestamps and bignums.

**Why Use It:**
- **High Performance**: Fast implementation optimized for SBCL
- **Simple API**: Just encode and decode functions
- **Timestamp Support**: LOCAL-TIME integration with millisecond precision
- **Bignum Support**: Handles arbitrarily large integers (tags 2/3)
- **Flexible Decoding**: Configure hash/alist/plist, arrays/lists, symbol handling
- **JSOWN Compatibility**: Optional JSOWN-like semantics for JSON users

**Best For:** Binary data serialization, IoT protocols, network communication, or anywhere you need compact, typed binary data with better efficiency than JSON.

**Note:** MIT license. Tested on SBCL. Circular data not supported. Includes playground.lisp for quick testing. Generally faster than JSON with UTF-8 conversion considered.

**ocicl recipes:** [cbor](https://github.com/ocicl/cbor/blob/master/README.org)

**ocicl registry names:** `cbor`

---


## cl-transit

**System Name:** `cl-transit`

**Purpose:** Transit format encoder/decoder for data interchange.

**Why Use It:**
- **Transit Format**: Cognitect's extensible data notation
- **Multiple Formats**: JSON, JSON-VERBOSE, MessagePack
- **Clojure Interop**: Data exchange with Clojure systems
- **Rich Types**: Beyond JSON - dates, UUIDs, sets, more
- **Official Tests**: Passes Transit official test suite

**Best For:** Data interchange, Clojure integration, API serialization, microservices.

**Note:** Decodes all three Transit formats. Encoding does not support JSON-VERBOSE.

**ocicl recipes:** [cl-transit](https://github.com/ocicl/cl-transit/blob/master/README.org)

**Additional ASDF systems:** `transit`

**ocicl registry names:** `cl-transit`, `transit`

---


## DartsCLMessagePack

**System Name:** `darts.lib.message-pack`

**Purpose:** Implementation of the MessagePack binary serialization format.

**Why Use It:**
- **Efficient Serialization**: Compact binary format for data interchange
- **Cross-Platform**: Compatible with MessagePack implementations in other languages
- **IEEE Floats Support**: Proper handling of floating-point numbers
- **Character Encoding**: Babel integration for proper text encoding

**Best For:** Efficient binary serialization and cross-language data exchange.

**Note:** Licensed under MIT. Author: Dirk Esser.

**ocicl recipes:** [DartsCLMessagePack](https://github.com/ocicl/DartsCLMessagePack/blob/master/README.org)

**ocicl registry names:** `darts.lib.message-pack`

---


## cl-avro

**System Name:** `cl-avro`

**Purpose:** A Common Lisp implementation of the Apache Avro data serialization system.

**Upstream:** [Project source](https://github.com/SahilKang/cl-avro)

**ocicl recipes:** [cl-avro](https://github.com/ocicl/cl-avro/blob/master/README.org)

**ocicl registry names:** `cl-avro`

---


## cl-protobufs

**System Name:** `cl-protobufs`

**Purpose:** Common Lisp protocol buffer implementation.

**Upstream:** [Project source](https://github.com/qitab/cl-protobufs)

**ocicl recipes:** [cl-protobufs](https://github.com/ocicl/cl-protobufs/blob/master/README.org)

---


## cliif

**System Name:** `cliif`

**Purpose:** A schema-free data interchange format for Common Lisp with a canonical representation.

**Upstream:** [Project source](https://github.com/Xs-and-10s/cliif-common-lisp)

**ocicl recipes:** [cliif](https://github.com/ocicl/cliif/blob/main/README.org)

**ocicl registry names:** `cliif`

---


## hyperluminal-mem

**System Name:** `hyperluminal-mem`

**Purpose:** High performance serialization library for Common Lisp.

**Upstream:** [Project source](https://github.com/cosmos72/hyperluminal-mem)

**ocicl recipes:** [hyperluminal-mem](https://github.com/ocicl/hyperluminal-mem/blob/master/README.org)

---


## packet

**System Name:** `packet`

**Purpose:** A simple Common Lisp binary serializer.

**Upstream:** [Project source](https://github.com/fjames86/packet)

**ocicl recipes:** [packet](https://github.com/ocicl/packet/blob/master/README.org)

**ocicl registry names:** `packet`

---


## pk-serialize

**System Name:** `pk-serialize`

**Purpose:** Common Lisp Serialization.

**Upstream:** [Project source](https://github.com/plkrueger/pk-serialize)

**ocicl recipes:** [pk-serialize](https://github.com/ocicl/pk-serialize/blob/master/README.org)

**ocicl registry names:** `pk-serialize`

---


## plump-bundle

**System Name:** `plump-bundle`

**Purpose:** A fast binary storage format for Plump documents.

**Upstream:** [Project source](https://github.com/Shinmera/plump-bundle)

**ocicl recipes:** [plump-bundle](https://github.com/ocicl/plump-bundle/blob/master/README.org)

**ocicl registry names:** `plump-bundle`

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


## sanity-clause

**System Name:** `sanity-clause`

**Purpose:** A data serialization/contract library for common lisp.

**Upstream:** [Project source](https://github.com/fisxoj/sanity-clause)

**ocicl recipes:** [sanity-clause](https://github.com/ocicl/sanity-clause/blob/master/README.org)

**ocicl registry names:** `sanity-clause`

---


## trivial-hashtable-serialize

**System Name:** `trivial-hashtable-serialize`

**Purpose:** A Common Lisp library that allows for simple serialization and deserialization of hash-tables.

**Upstream:** [Project source](https://gitlab.com/ediethelm/trivial-hashtable-serialize)

**ocicl recipes:** [trivial-hashtable-serialize](https://github.com/ocicl/trivial-hashtable-serialize/blob/master/README.org)

**ocicl registry names:** `trivial-hashtable-serialize`

---
