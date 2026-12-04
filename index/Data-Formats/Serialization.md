# Data-Formats: Serialization

12 libraries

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


## cl-avro

**System Name:** `cl-avro`

**Purpose:** A Common Lisp implementation of the Apache Avro data serialization system.

**Upstream:** [Project source](https://github.com/SahilKang/cl-avro)

**ocicl recipes:** [cl-avro](https://github.com/ocicl/cl-avro/blob/master/README.org)

**ocicl registry names:** `cl-avro`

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
