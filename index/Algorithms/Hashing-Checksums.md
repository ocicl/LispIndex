# Algorithms: Hashing-Checksums

5 libraries

---

## cl-murmurhash

**System Name:** `cl-murmurhash`

**Purpose:** 32-bit variant of MurmurHash3 - fast non-cryptographic hashing algorithm.

**Why Use It:**
- **Fast Hashing**: Non-cryptographic, optimized for speed
- **Custom Seeds**: *default-seed* or :seed keyword argument
- **Perfect Hashing**: make-perfect-seed and make-perfect-hash-function for collision-free hashing
- **Configurable Size**: *hash-size* for 32-bit (default) or 128-bit hashes
- **Test Suite**: asdf:test-system for platform verification

**Best For:** Hash tables, checksums, data fingerprinting (non-security), bloom filters.

**Note:** MurmurHash3 implementation. Perfect seed finding usually fast but not guaranteed.

**ocicl recipes:** [cl-murmurhash](https://github.com/ocicl/cl-murmurhash/blob/master/README.org)

**ocicl registry names:** `cl-murmurhash`

---


## city-hash

**System Name:** `city-hash`

**Purpose:** Common Lisp implementation of Google's CityHash family of hash functions.

**Why Use It:**
- **Multiple Hash Sizes**: Supports 32-bit, 64-bit, and 128-bit hash outputs
- **Seeded Hashing**: Optional seed values for 64-bit and 128-bit hashes to prevent hash flooding attacks
- **Fast Performance**: Based on Google's optimized C++ algorithm (release 1.1.1)
- **Byte Vector Input**: Hashes (unsigned-byte 8) vectors with flexible start/end indices
- **Range Support**: Can hash subsets of arrays without copying data

**Best For:** Hash tables, distributed systems, checksums, and applications needing fast non-cryptographic hashing with good distribution properties.

**Note:** MIT license. Identical algorithm to Google's open source C++ implementation. Depends on nibbles and swap-bytes. SBCL-specific optimizations with sb-rotate-byte.

**ocicl recipes:** [city-hash](https://github.com/ocicl/city-hash/blob/master/README.org)

**ocicl registry names:** `city-hash`

---


## cl-crc64

**System Name:** `cl-crc64`

**Purpose:** Computes 64-bit cyclic redundancy checks.

**Why Use It:**
- **Checksum generation**: Fast CRC64 computation
- **Data integrity**: Verify data transmission and storage
- **Simple API**: Straightforward checksum functions

**Best For:** File integrity verification, network protocols, and data validation requiring CRC64 checksums.

**Note:** BSD license. Version 0.1. By Rob Blackwell. Lightweight single-file implementation.

**ocicl recipes:** [cl-crc64](https://github.com/ocicl/cl-crc64/blob/master/README.org)

**ocicl registry names:** `cl-crc64`

---


## oe-encode

**System Name:** `oe-encode`

**Purpose:** Implementation of the ENCODE() hash function from Progress OpenEdge.

**Why Use It:**
- **OpenEdge Compatibility**: Compatible with Progress OpenEdge hashing
- **Hash Function**: Implement ENCODE() algorithm
- **Babel Integration**: Character encoding with babel
- **Simple API**: Straightforward encoding interface
- **Testing**: Includes clunit test suite
- **Public Domain**: CC0 1.0 Public Domain license

**Best For:** Interfacing with Progress OpenEdge databases or systems requiring ENCODE() hash compatibility.

**ocicl recipes:** [oe-encode](https://github.com/ocicl/oe-encode/blob/master/README.org)

**ocicl registry names:** `oe-encode`

---


## sip-hash

**System Name:** `sip-hash`

**Purpose:** Common Lisp implementation of the SipHash family of cryptographically secure hash functions.

**Why Use It:**
- **SipHash Implementation**: Common Lisp implementation of SipHash, a cryptographically strong family of hash functions
- **Variants**: Provides `hash-64-1-3`, `hash-64-2-4` and `hash-64-4-8`
- **Octet Ranges**: Hashes positions `start` through `end` of an octet vector with keys `k0` and `k1`

**Best For:** Hashing octet vectors with SipHash in Common Lisp.

**Upstream:** [Project source](https://github.com/brown/sip-hash)

**ocicl recipes:** [sip-hash](https://github.com/ocicl/sip-hash/blob/master/README.org)

**ocicl registry names:** `sip-hash`

---
