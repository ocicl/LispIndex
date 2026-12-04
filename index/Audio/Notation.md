# Audio: Notation

4 libraries

---

## fomus

**System Name:** `fomus`

**Purpose:** Music notation formatting - converts algorithmic music to notation formats like LilyPond.

**Why Use It:**
- **Music Notation**: Generate professional music scores from algorithmic composition
- **LilyPond Output**: Exports to LilyPond format for publication-quality typesetting
- **Algorithmic Composition**: Bridge between algorithmic music and traditional notation
- **SBCL**: Designed for SBCL Common Lisp
- **LLGPL**: Permissive licensing

**Best For:** Algorithmic composition, computer music, generating sheet music from code.

**Note:** Requires LilyPond installation. Modified fork with enhancements.

**ocicl recipes:** [fomus](https://github.com/ocicl/fomus/blob/master/README.org)

**ocicl registry names:** `fomus`

---


## cm-fomus

**System Name:** `cm-fomus`

**Purpose:** Bridge between Common Music and FOMUS notation software.

**Why Use It:**
- **Music Notation**: Generate musical scores from CM compositions
- **Modular Design**: Separate package for clean separation of concerns
- **Integration**: Imports FOMUS symbols into CM package
- **Standalone Use**: Both CM and FOMUS work independently
- **Score Export**: Convert algorithmic compositions to notation

**Best For:** Algorithmic composition with notation output, computer music, score generation.

**Note:** Requires separate installation of CM and FOMUS. Enhances modularity by keeping concerns separate.

**ocicl recipes:** [cm-fomus](https://github.com/ocicl/cm-fomus/blob/master/README.org)

**ocicl registry names:** `cm-fomus`

---


## music-spelling

**System Name:** `music-spelling`

**Purpose:** Automatic pitch and rhythm spelling.

**Why Use It:**
- **Pitch Spelling**: Automatic enharmonic spelling
- **Rhythm Spelling**: Rhythm notation generation
- **Text Notation**: Music text notation support
- **Parsing**: Uses parse-float and cl-ppcre
- **Music Theory**: Algorithmic music notation

**Best For:** Music software needing automatic conversion of MIDI-style pitches and durations to proper musical notation.

**ocicl recipes:** [music-spelling](https://github.com/ocicl/music-spelling/blob/master/README.org)

**ocicl registry names:** `music-spelling`

---


## gsharp

**System Name:** `gsharp`

**Purpose:** A graphical editor for music notation.

**Upstream:** [Project source](https://gitlab.common-lisp.net/gsharp/gsharp)

**ocicl recipes:** [gsharp](https://github.com/ocicl/gsharp/blob/master/README.org)

---
