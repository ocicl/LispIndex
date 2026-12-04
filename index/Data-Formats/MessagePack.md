# Data-Formats: MessagePack

2 libraries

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
