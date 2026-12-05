# Audio: Composition

5 libraries

---

## cm

**System Name:** `cm`

**Purpose:** Common Music - algorithmic composition and computer-aided composition system.

**Why Use It:**
- **Algorithmic Composition**: Generate music through algorithms and patterns
- **Pattern System**: Rich pattern language for musical sequences
- **Multiple Backends**: MIDI, CLM, Csound, SuperCollider, Fomus output
- **Scheduler**: Real-time and non-real-time event scheduling
- **Data Structures**: Musical objects (notes, scales, chords, spectral data)

**Best For:** Algorithmic composition, computer music, generative music, music research, interactive composition.

**Note:** LLGPL. Version 2.12.0. By Rick Taube. Historical computer music system. Requires implementation-specific support.

**ocicl recipes:** [cm](https://github.com/ocicl/cm/blob/master/README.org)

**ocicl registry names:** `cm`

---


## ats-cuda

**System Name:** `ats-cuda`

**Purpose:** Incudine port of the ATS library by Juan Pampin.

**Why Use It:**
- **Spectral Analysis**: ATS analyzes, transforms and synthesizes sound using a sinusoidal plus critical-band noise model
- **Incudine Port**: Port of the CLM-based ATS to Incudine to allow realtime synthesis
- **No CLM**: All dependencies on CLM have been removed to simplify installation
- **Compatible Instruments**: `sin-noi-synth` and `sin-synth` replicate the CLM versions, but run in realtime

**Best For:** Computer music users of Incudine who want ATS spectral modeling and resynthesis.

**Note:** The repository moved to Codeberg in November 2025 and this copy gets no further updates.

**Upstream:** [Project source](https://github.com/ormf/ats-cuda)

**ocicl recipes:** [ats-cuda](https://github.com/ocicl/ats-cuda/blob/master/README.org)

---


## cm-svg

**System Names:** `cm-svg`, `cm-svg.rts`

**Purpose:** Glue code for a svg import/export backend (similar to a piano-roll editor) of Common Music (version 2.12).

**Why Use It:**
- **SVG Backend**: Adds an SVG backend to Common Music
- **Visualization Options**: `events` can write an SVG file with piano-roll, staff-system and grid options
- **SVG Import**: Supports importing from SVG via svg-import-export

**Best For:** Common Music users who want to render events as SVG or import SVG data.

**Note:** Deprecated and merged into Clamps.

**Upstream:** [Project source](https://github.com/ormf/cm-svg)

**ocicl recipes:** [cm-svg](https://github.com/ocicl/cm-svg/blob/master/README.org)

---


## slippery-chicken

**System Name:** `slippery-chicken`

**Purpose:** Slippery chicken: algorithmic composition software in common lisp and clos.

**Why Use It:**
- **Algorithmic Composition**: A Common Lisp and CLOS package for composing music algorithmically
- **Sound Output**: Outputs sound files via Common Lisp Music, plus reaper files and MIDI files
- **Score Output**: Writes scores as PDF, Lilypond and MusicXML, and in antescofo~ format for Max/MSP
- **Csound Scores**: Can also produce scores for Csound
- **ASDF Install**: Installable via ASDF since March 2024

**Best For:** Composers who want to generate music and notated scores programmatically from Lisp.

**Upstream:** [Project source](https://github.com/mdedwards/slippery-chicken)

**ocicl recipes:** [slippery-chicken](https://github.com/ocicl/slippery-chicken/blob/master/README.org)

**ocicl registry names:** `slippery-chicken`

---


## svg-import-export

**System Name:** `svg-import-export`

**Purpose:** Common lisp package for svg file import/export for music related piano-roll editor like work.

**Why Use It:**
- **SVG Export**: Lisp classes for an incomplete set of SVG elements and `svg-export` to write them to a file
- **Inkscape Format**: Writes the Inkscape file format to enable layers
- **Piano-Roll Use**: Aimed at using Inkscape as a piano-roll editor for music data with Common Music 2

**Best For:** Exporting music-related data to SVG for editing in Inkscape.

**Note:** Deprecated; development moved into Clamps on Codeberg.

**Upstream:** [Project source](https://github.com/ormf/svg-import-export)

**ocicl recipes:** [svg-import-export](https://github.com/ocicl/svg-import-export/blob/master/README.org)

**ocicl registry names:** `svg-import-export`

---
