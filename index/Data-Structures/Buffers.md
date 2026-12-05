# Data-Structures: Buffers

2 libraries

---

## cl-gap-buffer

**System Name:** `cl-gap-buffer`

**Purpose:** Efficient cursor-based string editing using gap buffer data structure.

**Why Use It:**
- **Efficient Insertion**: O(1) insertion/deletion at cursor position
- **Text Editor Primitive**: Classic data structure used in text editors like Emacs
- **Simple API**: Move cursor, insert/delete characters, extract strings

**Best For:** Text editors, cursor-based editing, efficient string manipulation.

**Note:** No explicit license mentioned.

**ocicl recipes:** [cl-gap-buffer](https://github.com/ocicl/cl-gap-buffer/blob/master/README.org)

**ocicl registry names:** `cl-gap-buffer`

---


## smart-buffer

**System Name:** `smart-buffer`

**Purpose:** Smart octets buffer for byte operations.

**Why Use It:**
- **Buffer Management**: Smart octets (byte) buffer management
- **Flexi-streams**: Stream integration
- **XSubseq**: Subsequence operations without copying
- **Size-Based Storage**: In-memory buffer for small data, temporary files for big data
- **BSD License**: 3-clause BSD

**Best For:** Applications requiring byte buffer management, particularly for network protocols or binary data processing.

**ocicl recipes:** [smart-buffer](https://github.com/ocicl/smart-buffer/blob/master/README.org)

**ocicl registry names:** `smart-buffer`

---
