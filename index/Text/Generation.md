# Text: Generation

3 libraries

---

## cl-acronyms

**System Name:** `cl-acronyms`

**Purpose:** Acronym expander using templating system.

**Why Use It:**
- **Phrase Generation**: Generate phrases from acronyms
- **Template-based**: Uses word templates for expansion
- **Multiple Iterations**: Generate multiple variations
- **Dictionary System**: Loads words from "mobiposi.i" file
- **Dictionary Management**: Refresh, reset, query entry counts
- **Fun Tool**: Creative text generation

**Best For:** Text generation, creative writing tools, acronym games.

**Note:** Novelty/creative tool for generating phrases from acronyms.

**ocicl recipes:** [cl-acronyms](https://github.com/ocicl/cl-acronyms/blob/master/README.org)

**ocicl registry names:** `cl-acronyms`

---


## lorem-ipsum

**System Name:** `lorem-ipsum`

**Purpose:** Lorem ipsum generator in portable Common Lisp.

**Why Use It:**
- **Text Generation**: Generate lorem ipsum placeholder text
- **Portable**: Pure Common Lisp, no dependencies
- **Testing**: Generate test data for UI and layout testing
- **Flexible**: Various generation options
- **Simple**: Single-file, straightforward implementation

**Best For:** Testing user interfaces, generating placeholder text, mockups, or any application needing dummy text generation.

**ocicl recipes:** [lorem-ipsum](https://github.com/ocicl/lorem-ipsum/blob/master/README.org)

**ocicl registry names:** `lorem-ipsum`

---


## textery

**System Name:** `textery`

**Purpose:** Lisp tracery implementation.

**Why Use It:**
- **Tracery In Lisp**: Implementation of tracery in Lisp
- **Rule Files**: `load-grammar` reads a normal tracery JSON rule file
- **Expansion**: `expand` expands text such as "#expand# this!"
- **Multiple Grammars**: `with-grammar` selects which loaded grammar to use
- **Function Modifiers**: Chain any Lisp function taking a string, for example `#test.string-upcase.reverse#`

**Best For:** Generating text from tracery grammars in Lisp.

**Upstream:** [Project source](https://github.com/compufox/textery)

**ocicl recipes:** [textery](https://github.com/ocicl/textery/blob/master/README.org)

**ocicl registry names:** `textery`

---
