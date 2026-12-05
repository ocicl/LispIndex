# Audio: Formats-Codecs

8 libraries

---

## easy-audio

**System Name:** `easy-audio`

**Purpose:** Audio decoder pack supporting multiple formats.

**Why Use It:**
- **FLAC**: Full FLAC decoding and metadata
- **WavPack**: Lossless WavPack support
- **WAV**: Uncompressed, A-law, μ-law
- **OGG**: OGG container with FLAC
- **APE**: APE format (v3.99)
- **APEv2 Tags**: Tag support
- **Easy Metadata**: Easy access to metadata

**Best For:** Decoding audio files in various formats.

**ocicl recipes:** [easy-audio](https://github.com/ocicl/easy-audio/blob/master/README.org)

**ocicl registry names:** `easy-audio`

---


## cl-flac

**System Name:** `cl-flac`

**Purpose:** FLAC audio format encoder/decoder library.

**Why Use It:**
- **Lossless Audio**: Read and write FLAC format for high-quality audio processing
- **Metadata Access**: Extract and manipulate FLAC metadata and tags
- **Streaming**: Encode/decode audio streams efficiently

**Best For:** Audio processing, music applications, format conversion, audio tools.

**Note:** No README found, inferred from ASD file.

**ocicl recipes:** [cl-flac](https://github.com/ocicl/cl-flac/blob/master/README.org)

**ocicl registry names:** `cl-flac`

---


## cl-mpg123

**System Name:** `cl-mpg123`

**Purpose:** Bindings to libmpg123 for cross-platform MPG1/2/3 decoding.

**Why Use It:**
- **Fast MP3 Decoding**: High-performance MPEG audio decoding via libmpg123
- **Cross-Platform**: Works on multiple operating systems
- **ID3 Metadata**: Read and parse ID3 tag information
- **Format Support**: Decode MP1, MP2, and MP3 audio formats
- **Stream Support**: Decode from files or streams

**Best For:** Audio players, music applications, MP3 processing tools.

**Note:** zlib License.

**ocicl recipes:** [cl-mpg123](https://github.com/ocicl/cl-mpg123/blob/master/README.org)

**ocicl registry names:** `cl-mpg123`

---


## cl-qoa

**System Name:** `org.shirakumo.qoa`

**Purpose:** Implementation of the Quite OK Audio (QOA) format for audio encoding and decoding.

**Why Use It:**
- **Fast Audio Codec**: Simple and efficient audio compression
- **Read/Write Support**: Both decode and encode QOA files
- **Buffer Operations**: Piecemeal decoding with decode-to-buffer
- **WAV Conversion**: Direct WAV to QOA conversion utility
- **Interleaved Samples**: Standard multi-channel sample storage

**Best For:** Audio compression, game audio, embedded systems, simple audio storage.

**Note:** Based on QOA reference implementation. Supports various storage backends via binary-structures.

**ocicl recipes:** [cl-qoa](https://github.com/ocicl/cl-qoa/blob/master/README.org)

**Additional ASDF systems:** `cl-qoa`

**ocicl registry names:** `cl-qoa`

---


## cl-vorbis

**System Name:** `cl-vorbis`

**Purpose:** Bindings to stb_vorbis for OGG/Vorbis audio decoding.

**Why Use It:**
- **Simple Decoder**: Easy OGG/Vorbis file decoding
- **stb_vorbis**: Uses proven single-file C library
- **Memory Safe**: Automatic resource management
- **Stream Support**: Decode from memory or files

**Best For:** Audio playback, game audio, multimedia applications, sound processing.

**Note:** Zlib license. Version 1.0.0. Part of Shirakumo ecosystem.

**ocicl recipes:** [cl-vorbis](https://github.com/ocicl/cl-vorbis/blob/master/README.org)

**ocicl registry names:** `cl-vorbis`

---


## cl-wav

**System Name:** `cl-wav`

**Purpose:** Read and parse Wave Audio File Format (WAV) files.

**Why Use It:**
- **WAV Support**: Complete WAV file parsing
- **RIFF Integration**: Uses cl-riff for chunk parsing
- **Audio Data**: Extract PCM audio data
- **Metadata**: Access WAV file headers and properties

**Best For:** Audio processing, sound file analysis, multimedia applications.

**Note:** Standard WAV file support using RIFF format parser.

**ocicl recipes:** [cl-wav](https://github.com/ocicl/cl-wav/blob/master/README.org)

**ocicl registry names:** `cl-wav`

---


## cl-opus

**System Name:** `cl-opus`

**Purpose:** Bindings to libopusfile, a simple and free OGG/Opus decoding library.

**Why Use It:**
- **Opus Decoding**: Decode high-quality OGG/Opus audio files
- **Simple API**: Easy-to-use wrapper around libopusfile
- **Low-Level Access**: CFFI bindings for direct library access
- **Memory Management**: Automatic resource cleanup with trivial-garbage
- **Static Vectors**: Efficient audio buffer handling

**Best For:** Audio applications requiring OGG/Opus format decoding.

**Note:** Licensed under zlib. Author: Yukari Hafner.

**ocicl recipes:** [cl-opus](https://github.com/ocicl/cl-opus/blob/master/README.org)

**ocicl registry names:** `cl-opus`

---


## cl-wave-file-writer

**System Name:** `cl-wave-file-writer`

**Purpose:** WAV audio file writer for Common Lisp.

**Why Use It:**
- **WAV Output**: Generates .wav audio files
- **Sample Formats**: Supports 8, 16 and 24 bit samples, any sample rate and any number of channels
- **No Buffering**: Does not buffer samples in memory

**Best For:** Writing WAV files from generated audio samples.

**Upstream:** [Project source](https://github.com/Frechmatz/cl-wave-file-writer)

**ocicl recipes:** [cl-wave-file-writer](https://github.com/ocicl/cl-wave-file-writer/blob/master/README.org)

**ocicl registry names:** `cl-wave-file-writer`

---
