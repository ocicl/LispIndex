# Audio: Processing

2 libraries

---

## cl-mixed

**System Name:** `cl-mixed`

**Purpose:** Bindings to libmixed for audio mixing and processing.

**Why Use It:**
- **Audio Processing**: High-performance audio mixing and processing via libmixed
- **Multiple Formats**: Extensions for FLAC, MP3, Ogg/Vorbis, Opus, WAV and more
- **Platform Support**: Supports ALSA, PulseAudio, PipeWire, CoreAudio, WASAPI, AAudio
- **Custom Segments**: Create audio processing segments in pure Lisp via virtual segments
- **Precompiled Libraries**: Includes precompiled binaries for common systems
- **Flexible Pipeline**: Build complex audio processing pipelines with segments and buffers

**Best For:** Audio applications, music players, sound processing, game audio engines.

**Note:** zlib License. See also Harmony sound server built on cl-mixed.

**ocicl recipes:** [cl-mixed](https://github.com/ocicl/cl-mixed/blob/master/README.org)

**ocicl registry names:** `cl-mixed`

---


## cl-aubio

**System Name:** `cl-aubio`

**Purpose:** Aubio bindings for Common Lisp.

**Why Use It:**
- **aubio Bindings**: C bindings for the aubio audio library
- **Lispy Package**: `aubio` (nickname `cl-aubio`) has Lisp-style translations and utility wrappers
- **Raw Package**: `aubio/bindings` has the raw bindings for functions without a lispy wrapper
- **Optional Backends**: aubio can be built with libsndfile or FFTW

**Best For:** Audio analysis through aubio from Common Lisp.

**Note:** Requires `libaubio` to be installed.

**Upstream:** [Project source](https://github.com/Lautaro-Garcia/cl-aubio)

**ocicl recipes:** [cl-aubio](https://github.com/ocicl/cl-aubio/blob/master/README.org)

---
