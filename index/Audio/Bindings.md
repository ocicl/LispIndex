# Audio: Bindings

8 libraries

---

## also-alsa

**System Name:** `also-alsa`

**Purpose:** Basic ALSA (Advanced Linux Sound Architecture) bindings for Common Lisp.

**Why Use It:**
- **Linux Audio**: Direct access to ALSA audio interface on Linux
- **PCM Streams**: Record and playback audio via PCM streams
- **Low Latency**: Direct ALSA access for minimal latency
- **Audio Programming**: Build audio applications and synthesizers
- **No Middleware**: Direct hardware access without PulseAudio/JACK overhead

**Best For:** Linux audio applications requiring low-level ALSA access for playback and recording.

**Note:** Linux-specific.

**ocicl recipes:** [also-alsa](https://github.com/ocicl/also-alsa/blob/master/README.org)

**ocicl registry names:** `also-alsa`

---


## cl-soloud

**System Name:** `cl-soloud`

**Purpose:** Bindings to SoLoud audio library (cross-platform audio mixing and playback).

**Why Use It:**
- **Audio Playback**: Easy cross-platform audio playback
- **Mixing**: Mix multiple audio sources
- **Text-to-Speech**: Includes crude TTS via speech source
- **Extensible**: Add custom sources, filters, attenuators, colliders
- **Automatic Cleanup**: GC-friendly resource management
- **Precompiled**: Includes precompiled libraries

**Best For:** Cross-platform audio playback and mixing.

**ocicl recipes:** [cl-soloud](https://github.com/ocicl/cl-soloud/blob/master/README.org)

**ocicl registry names:** `cl-soloud`

---


## cl-openal

**System Name:** `cl-openal`

**Purpose:** CFFI bindings to OpenAL, ALC, and ALUT audio libraries.

**Why Use It:**
- **Complete Bindings**: Covers OpenAL core, ALC, and ALUT
- **Lispy Interface**: Semi-lispy wrappers around C API
- **Error Handling**: Automatic error detection with conditions
- **Thread Awareness**: Clear guidance on thread safety
- **Portable**: Works on Linux, BSD, macOS, Windows
- **Public Domain**: Unrestricted use

**Best For:** Audio playback, 3D sound, game audio, multimedia applications.

**Note:** Public domain. Requires OpenAL and optionally ALUT libraries installed.

**ocicl recipes:** [cl-openal](https://github.com/ocicl/cl-openal/blob/master/README.org)

**ocicl registry names:** `cl-openal`

---


## bodge-openal

**System Name:** `bodge-openal`

**Purpose:** OpenAL audio bindings for Common Lisp.

**Why Use It:**
- **OpenAL Wrapper**: Thin wrapper over the OpenAL cross-platform 3D audio API
- **Packages**: Wrapped functions are in the `%alc` and `%al` packages
- **Runnable Example**: Run the example with `(openal.example:run)`

**Best For:** 3D audio output in the bodge ecosystem.

**Note:** Load with `openal-blob`; targets x86_64/i686 GNU/Linux, macOS or Windows.

**Upstream:** [Project source](https://github.com/borodust/bodge-openal)

**ocicl recipes:** [bodge-openal](https://github.com/ocicl/bodge-openal/blob/master/README.org)

---


## bodge-sndfile

**System Name:** `bodge-sndfile`

**Purpose:** Libsndfile bindings for Common Lisp audio file I/O.

**Why Use It:**
- **libsndfile Wrapper**: Thin wrapper over libsndfile for reading and writing sampled sound files
- **Two Packages**: `%sf` holds wrapped functions and `sf` has more lispified functionality
- **Examples**: Examples print metadata and decode samples from an .ogg file

**Best For:** Reading and writing audio files from Lisp through libsndfile.

**Note:** Load with `sndfile-blob`; targets x86_64/i686 GNU/Linux, macOS or Windows.

**Upstream:** [Project source](https://github.com/borodust/bodge-sndfile)

**ocicl recipes:** [bodge-sndfile](https://github.com/ocicl/bodge-sndfile/blob/master/README.org)

---


## cl-portaudio

**System Name:** `cl-portaudio`

**Purpose:** Common Lisp bindings to portaudio library.

**Why Use It:**
- **PortAudio Bindings**: Bindings to the free, cross-platform PortAudio audio I/O library
- **Tested Platforms**: Tested on Linux, Windows and Mac OS X with SBCL
- **Echo Test**: Includes a read-write echo test

**Best For:** Audio input and output from Lisp.

**Note:** Depends on cffi and ffa.

**Upstream:** [Project source](https://github.com/filonenko-mikhail/cl-portaudio)

**ocicl recipes:** [cl-portaudio](https://github.com/ocicl/cl-portaudio/blob/master/README.org)

---


## openal-blob

**System Name:** `openal-blob`

**Purpose:** Foreign library collection for bodge-openal.

**Why Use It:**
- **Prebuilt Libraries**: ASDF system containing compiled loadable foreign libraries of OpenAL Soft for the `bodge-openal` wrapper
- **Platforms**: Includes `x86_64` and `i686` builds for GNU/Linux, macOS and Windows
- **Simple Loading**: Load with `(ql:quickload :openal-blob)`

**Best For:** Best for projects using `bodge-openal` that need OpenAL Soft binaries without compiling them.

**Upstream:** [Project source](https://github.com/borodust/openal-blob)

**ocicl recipes:** [openal-blob](https://github.com/ocicl/openal-blob/blob/master/README.org)

---


## sndfile-blob

**System Name:** `sndfile-blob`

**Purpose:** Foreign library collection for bodge-sndfile.

**Why Use It:**
- **Bundled Libraries**: ASDF system containing compiled loadable foreign libraries for the bodge-sndfile wrapper
- **libsndfile Builds**: Includes x86_64 and i686 versions of libsndfile
- **Three Platforms**: Covers GNU/Linux, macOS and Windows

**Best For:** Projects using bodge-sndfile that need prebuilt libsndfile binaries.

**Upstream:** [Project source](https://github.com/borodust/sndfile-blob)

**ocicl recipes:** [sndfile-blob](https://github.com/ocicl/sndfile-blob/blob/master/README.org)

**ocicl registry names:** `sndfile-blob`

---
