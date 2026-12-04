# Text: CJK

4 libraries

---

## cl-skkserv

**System Name:** `cl-skkserv`

**Purpose:** SKK-style Japanese input system server.

**Why Use It:**
- **Japanese Input**: SKK (Simple Kana to Kanji) input method
- **Server**: SKK server implementation
- **Dictionary Separation**: Dynamic dictionary functionality
- **Roswell**: Easy installation via Roswell
- **Configurable**: Configuration via ~/.skkservrc

**Best For:** Japanese text input applications.

**Note:** Primarily documented in Japanese.

**ocicl recipes:** [cl-skkserv](https://github.com/ocicl/cl-skkserv/blob/master/README.org)

**ocicl registry names:** `cl-skkserv`

---


## cl-kanji

**System Name:** `cl-kanji`

**Purpose:** Kanji character information and utilities.

**Why Use It:**
- **Kanji Data**: Access kanji character properties
- **Japanese**: Support for Japanese text processing
- **Character Info**: Readings, meanings, stroke counts

**Best For:** Japanese language applications, kanji learning tools, text analysis.

**Note:** Japanese kanji character database.

---


## cl-chise

**System Name:** `cl-chise`

**Purpose:** CHISE character ontology system for CJK ideographic analysis.

**Why Use It:**
- **Character Database**: Access comprehensive CJK character information
- **Ideographic Structure**: Parse and search ideographic description sequences
- **Character Attributes**: Query character properties and relationships
- **Ontology**: Explore character etymology and relationships

**Best For:** CJK text processing, character research, linguistic analysis.

**Note:** Requires Redis/Valkey backend. Uses cl-concord.

**ocicl recipes:** [cl-chise](https://github.com/ocicl/cl-chise/blob/master/README.org)

**ocicl registry names:** `cl-chise`

---


## cl-migemo

**System Name:** `cl-migemo`

**Purpose:** C/Migemo binding for Common Lisp.

**Why Use It:**
- **Japanese Incremental Search**: Migemo-style incremental search using romanization
- **C/Migemo Binding**: CFFI bindings to libmigemo
- **Japanese Text Search**: Search Japanese text using ASCII input

**Best For:** Japanese text editors, search applications, Japanese text processing tools.

**Note:** Requires libmigemo to be installed. Licensed under MIT.

**ocicl recipes:** [cl-migemo](https://github.com/ocicl/cl-migemo/blob/master/README.org)

**ocicl registry names:** `cl-migemo`

---
