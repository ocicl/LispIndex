# Audio: Playback

5 libraries

---

## harmony

**System Name:** `harmony`

**Purpose:** Audio processing and playback library with audio server for games and multimedia applications.

**Why Use It:**
- **Audio Playback**: Play music, sound effects, and audio files (MP3, OGG, WAV via cl-mixed extensions)
- **Real-Time Effects**: Apply filters (lowpass, highpass, biquad), reverb, distortion, and effect chains
- **Mixer Architecture**: Multiple mixers for organizing audio (music, SFX, voice) with independent volume control
- **Horizontal Mixing**: Seamless transitions between music sets and environment-based audio
- **Voice Management**: Control playback, looping, volume, and effects on individual voices
- **Cross-Platform Drains**: Support for PulseAudio, CoreAudio, WASAPI, AAUDIO, OSS backends

**Best For:** Game audio, multimedia applications, music players, interactive audio, DAW foundations.

**Note:** Built on cl-mixed. Zlib license.

**ocicl recipes:** [harmony](https://github.com/ocicl/harmony/blob/master/README.org)

**ocicl registry names:** `harmony`

---


## cl-out123

**System Name:** `cl-out123`

**Purpose:** Bindings to libout123, providing cross-platform audio output.

**Why Use It:**
- **Cross-Platform Audio**: Unified audio output API across different platforms
- **Multiple Backends**: Supports various audio output systems
- **Thread-Safe**: Designed with Bordeaux-threads for concurrent audio
- **Error Handling**: Comprehensive condition system for audio errors
- **Toolkit Integration**: Built-in helper functions for common audio tasks

**Best For:** Applications requiring cross-platform audio output without platform-specific code.

**Note:** Licensed under zlib. Author: Yukari Hafner.

**ocicl recipes:** [cl-out123](https://github.com/ocicl/cl-out123/blob/master/README.org)

**ocicl registry names:** `cl-out123`

---


## mixalot

**System Name:** `mixalot`

**Purpose:** Audio mixer for ALSA and libao.

**Why Use It:**
- **Audio Mixing**: Mix multiple audio streams
- **ALSA Support**: Direct ALSA audio output
- **Libao Support**: Cross-platform audio via libao
- **FFI Interface**: Uses CFFI for audio library bindings
- **Thread-Safe**: Uses bordeaux-threads for concurrent audio
- **Low-Level Control**: Direct audio buffer manipulation

**Best For:** Applications needing low-level audio mixing and playback on Linux systems.

**ocicl recipes:** [mixalot](https://github.com/ocicl/mixalot/blob/master/README.org)

**ocicl registry names:** `mixalot`

---


## shuffletron

**System Name:** `shuffletron`

**Purpose:** A music player based on search and tagging, with a terminal UI, for Linux, written in Common Lisp.

**Why Use It:**
- **Terminal Player**: Text-mode music player for Linux, written in Common Lisp
- **Search And Tagging**: Oriented around searching for songs and tagging, then playing them
- **Search Syntax**: Searches are performed by typing `/` followed by the search string
- **Format Support**: Flac and Ogg support need libflac-dev and libvorbis-dev, via mixalot packages

**Best For:** Playing a music collection from a Linux terminal.

**Note:** Linux only.

**Upstream:** [Project source](https://github.com/ahefner/shuffletron)

**ocicl recipes:** [shuffletron](https://github.com/ocicl/shuffletron/blob/master/README.org)

**ocicl registry names:** `shuffletron`

---


## youtube

**System Name:** `youtube`

**Purpose:** Play songs from youtube given a youtube url or a search string.

**Why Use It:**
- **Play From YouTube**: `play` takes a YouTube URL or a search string
- **Background Player**: Starts mpv in the background with no video by default
- **Playback Control**: Pause, rewind, open pages and query position through the API

**Best For:** Best for playing YouTube audio from the REPL.

**Note:** Requires mpv, socat and youtube-dl.

**Upstream:** [Project source](https://github.com/mihaiolteanu/youtube)

**ocicl recipes:** [youtube](https://github.com/ocicl/youtube/blob/master/README.org)

**ocicl registry names:** `youtube`

---
