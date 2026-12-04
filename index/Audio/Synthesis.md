# Audio: Synthesis

7 libraries

---

## cl-collider

**System Name:** `cl-collider`

**Purpose:** SuperCollider client for Common Lisp (audio synthesis and live coding).

**Why Use It:**
- **SuperCollider Integration**: Control SuperCollider from Common Lisp
- **Live Coding**: Excellent for live coding music and audio
- **Real-Time Audio**: Real-time sound synthesis and processing
- **Pattern Support**: Works with cl-patterns for sequencing
- **Extensions**: Ecosystem of extension libraries available
- **Cross-Platform**: Works on CCL, SBCL, ECL (with JACK on Linux/BSD)

**Best For:** Audio synthesis, algorithmic composition, and live coding performances.

**Note:** Experimental project - API may change.

**ocicl recipes:** [cl-collider](https://github.com/ocicl/cl-collider/blob/master/README.org)

**ocicl registry names:** `cl-collider`

---


## bdef

**System Name:** `bdef`

**Purpose:** Buffer definition and audio buffer abstraction for Lisp sound synthesis systems with unified interface across backends.

**Why Use It:**
- **Multiple Backends**: Supports SuperCollider/cl-collider and Incudine with unified API for buffer management
- **Smart Caching**: Prevents duplicate buffer loading when re-evaluating definitions with the same file
- **Format Conversion**: Automatically converts unsupported formats (mp3, ogg) via ffmpeg to backend-compatible formats
- **Splits System**: Define buffer regions/split points from Audacity labels, OP-1 drumsets, or Aubio onset detection
- **Metadata Management**: Store and retrieve buffer metadata (BPM, tempo) with automatic detection from filenames or ID3 tags
- **cl-patterns Integration**: Seamless integration with cl-patterns for live coding and algorithmic composition

**Best For:** Live coding and algorithmic music, sample management in synthesis systems, audio buffer organization for synthesis, working with splits/regions in audio files, and projects using cl-collider or Incudine.

**Note:** MIT License. Author: modula t. Dependencies: alexandria, mutility, parse-float, closer-mop, jsown, eager-future2. Optional subsystems for cl-patterns, cl-collider, and Incudine. Loads mono files as stereo by default.

**ocicl recipes:** [bdef](https://github.com/ocicl/bdef/blob/master/README.org)

**ocicl registry names:** `bdef`

---


## cl-patterns

**System Name:** `cl-patterns`

**Purpose:** Library for algorithmic music composition and live coding inspired by SuperCollider.

**Why Use It:**
- **SuperCollider-Inspired**: Familiar to SC users, improved design
- **Multiple Backends**: SuperCollider, Incudine, ALSA MIDI support
- **Extensive Patterns**: Large collection of pattern types
- **Live Coding**: Real-time pattern modification
- **Reflective**: Rich metadata and state access
- **TidalCycles/Tracker**: Additional notation styles
- **Emacs Integration**: Helper functions for workflow

**Best For:** Algorithmic composition, live coding, generative music, sound design.

**Note:** MIT License. Late alpha, actively developed, extensive documentation.

**ocicl recipes:** [cl-patterns](https://github.com/ocicl/cl-patterns/blob/master/README.org)

**ocicl registry names:** `cl-patterns`

---


## common-tones

**System Name:** `common-tones`

**Purpose:** Fork of CLM-5 with modernized threading and FFI for sound synthesis and signal processing.

**Why Use It:**
- **Signal Processing**: Full mathematical and signal processing functions from CLM-5
- **Modern Threading**: Rewritten to use bordeaux-threads for portability
- **CFFI Interface**: Main FFI rewritten with CFFI instead of implementation-specific code
- **ASDF3 Integration**: Modern build process works with ASDF3 and modern Lisp systems
- **CLM Compatibility**: Drop-in replacement for CLM on supported implementations

**Best For:** Computer music synthesis, audio signal processing, sound generation, DSP research.

**Note:** Sound output is experimental. Mathematical/signal functions are stable. Unix/Linux/MacOS support (M1 not fully supported).

**ocicl recipes:** [common-tones](https://github.com/ocicl/common-tones/blob/master/README.org)

**ocicl registry names:** `common-tones`

---


## incudine

**System Name:** `incudine`

**Purpose:** Music/DSP programming environment for real-time and non-real-time sound synthesis.

**Why Use It:**
- **Real-time Audio**: Low-latency audio synthesis
- **DSP Programming**: Virtual Unit Generators (VUGs)
- **JACK/PortAudio**: Audio backend support
- **MIDI Support**: JACK MIDI and PortMIDI
- **OSC Protocol**: Open Sound Control
- **Scheduling**: Precise timing with EDF scheduler
- **Non-real-time**: Render to file
- **Synthesis**: Oscillators, filters, envelopes, effects
- **Analysis**: FFT, convolution
- **Extensible**: Define custom VUGs

**Best For:** Computer music, sound synthesis, live coding, audio DSP, real-time audio.

**Note:** Licensed under GPL v2. Author: Tito Latini. Comprehensive music programming system.

**ocicl recipes:** [incudine](https://github.com/ocicl/incudine/blob/master/README.org)

**Additional ASDF systems:** `incudine-snd`, `incudine-lv2`, `incudine-ladspa`, `incudine-fluidsynth`, `cudere-clm`

**ocicl registry names:** `cudere-clm`, `incudine`, `incudine-fluidsynth`, `incudine-ladspa`, `incudine-lv2`, `incudine-snd`

---


## cl-fluidsynth

**System Name:** `fluidsynth`

**Purpose:** Wrapper for FluidSynth SoundFont synthesizer.

**Upstream:** [Project source](https://github.com/zazzerino/cl-fluidsynth)

**ocicl recipes:** [cl-fluidsynth](https://github.com/ocicl/cl-fluidsynth/blob/master/README.org)

---


## sc-extensions

**System Name:** `sc-extensions`

**Purpose:** Additional library for cl-collider.

**Why Use It:**
- **cl-collider Add-On**: Additional library collection for cl-collider
- **Server-Side Sequencing**: Includes a server-side sequencing tool and alias ugens
- **Extempore pc Library**: Implements the `pc` library from Andrew Sorensen's Extempore

**Best For:** cl-collider users doing live-coded music with SuperCollider.

**Upstream:** [Project source](https://github.com/byulparan/sc-extensions)

**ocicl recipes:** [sc-extensions](https://github.com/ocicl/sc-extensions/blob/master/README.org)

**ocicl registry names:** `sc-extensions`

---
