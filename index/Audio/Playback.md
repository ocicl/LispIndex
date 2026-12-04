# Audio: Playback

4 libraries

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

**Upstream:** [Project source](https://github.com/ahefner/shuffletron)

**ocicl recipes:** [shuffletron](https://github.com/ocicl/shuffletron/blob/master/README.org)

**ocicl registry names:** `shuffletron`

---


## youtube

**System Name:** `youtube`

**Purpose:** Play songs from youtube given a youtube url or a search string.

**Upstream:** [Project source](https://github.com/mihaiolteanu/youtube)

**ocicl recipes:** [youtube](https://github.com/ocicl/youtube/blob/master/README.org)

**ocicl registry names:** `youtube`

---
