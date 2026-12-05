# Distributed-Systems: IPFS

2 libraries

---

## cl-ipfs-api2

**System Name:** `cl-ipfs-api2`

**Purpose:** IPFS (InterPlanetary File System) API client.

**Why Use It:**
- **IPFS Integration**: Access IPFS distributed file system
- **Content Addressing**: Store and retrieve content by hash
- **Decentralized**: Work with distributed web technologies

**Best For:** Distributed applications, content-addressed storage, decentralized web.

**Note:** Version 2 of IPFS API client for Common Lisp.

**ocicl recipes:** [cl-ipfs-api2](https://github.com/ocicl/cl-ipfs-api2/blob/master/README.org)

**ocicl registry names:** `cl-ipfs-api2`

---


## cl-dasl

**System Name:** `cl-dasl`

**Purpose:** A Common Lisp based implementation of DASL (Data-Addressed Structures & Links), a subset of IPLD for IPFS.

**Why Use It:**
- **DASL**: Implements DASL, a subset of IPLD, the IPFS data model layer
- **CID Tools**: Provides a CID generator and CID converter
- **DRISL Codec**: Includes a DRISL (dCBOR42) encoder and decoder
- **CBOR Base**: Based on the cbor.lisp encoder/decoder

**Best For:** Working with content-addressed DASL and IPLD data from Lisp.

**Note:** The README says it currently provides only CID tools and the DRISL codec.

**Upstream:** [Project source](https://gitlab.chise.org/CHISE/cl-dasl)

**ocicl recipes:** [cl-dasl](https://github.com/ocicl/cl-dasl/blob/main/README.org)

**ocicl registry names:** `cl-dasl`

---
