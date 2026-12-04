# Parsing: Lisp-Reader

5 libraries

---

## Eclector

**System Name:** `eclector`

**Purpose:** Portable, extensible Common Lisp reader.

**Why Use It:**
- **Customizable Reader**: Fully extensible reader implementation
- **Parse Results**: Can produce parse result objects instead of forms
- **Error Recovery**: Support for error recovery during reading
- **Readtable Protocol**: Complete reimplementation of readtable functionality
- **CST Integration**: Optional concrete syntax tree support

**Best For:** Building custom readers, code analysis tools, and IDE features.

**Note:** Licensed under BSD. Authors: Robert Strandh, Jan Moringen.

**ocicl recipes:** [Eclector](https://github.com/ocicl/Eclector/blob/master/README.org)

**Additional ASDF systems:** `eclector-concrete-syntax-tree`

**ocicl registry names:** `eclector`, `eclector-concrete-syntax-tree`

---


## null-package

**System Name:** `null-package`

**Purpose:** Safe and robust S-Expression reader for unfaithful streams/sockets.

**Why Use It:**
- **Safe Reading**: Read S-expressions from untrusted sources safely
- **Stream Protection**: Handle unreliable streams and sockets robustly
- **read-as-string**: Uses read-as-string for controlled reading
- **Readtable Management**: Named-readtables integration
- **Core Reader**: Stream-oriented reading utilities
- **Alexandria Integration**: Public domain utilities included
- **Error Handling**: Gracefully handle malformed input

**Best For:** Reading S-expressions from network sockets, user input, or any unreliable data source where safety is paramount.

**ocicl recipes:** [null-package](https://github.com/ocicl/null-package/blob/master/README.org)

**ocicl registry names:** `null-package`

---


## read-as-string

**System Name:** `read-as-string`

**Purpose:** Reading S-Expression string from stream.

**Why Use It:**
- **String Reading**: Read S-expressions as strings without evaluation
- **Named Readtables**: Clean integration via named-readtables
- **Core Reader**: Built on core-reader utilities
- **Safe Reading**: Get raw string representation of forms
- **Macro Development**: Useful for macro and reader macro development
- **MIT License**: Permissive licensing

**Best For:** Developing reader macros, code analysis tools, or applications that need to capture S-expressions as strings.

**ocicl recipes:** [read-as-string](https://github.com/ocicl/read-as-string/blob/master/README.org)

**ocicl registry names:** `read-as-string`

---


## cl-spath

**System Name:** `spath`

**Purpose:** A Common Lisp library for running search queries against s-expressions.

**Upstream:** [Project source](https://github.com/svetlyak40wt/cl-spath)

**ocicl recipes:** [cl-spath](https://github.com/ocicl/cl-spath/blob/master/README.org)

---


## safe-read

**System Name:** `safe-read`

**Purpose:** A variant of READ secure against internbombing, excessive input and macro characters.

**Upstream:** [Project source](https://github.com/phoe/safe-read)

**ocicl recipes:** [safe-read](https://github.com/ocicl/safe-read/blob/master/README.org)

**ocicl registry names:** `safe-read`

---
