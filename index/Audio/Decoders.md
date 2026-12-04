# Audio: Decoders

2 libraries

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
