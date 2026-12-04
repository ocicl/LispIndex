# Audio: Applications

8 libraries

---

## ernestine

**System Name:** `ernestine`

**Purpose:** Music Organizer.

**Why Use It:**
- **Music Database**: Organizes music by artists and albums using cl-prevalence
- **Multiple Frontends**: Supports different frontends (web, curses, etc.)
- **Album Covers**: Includes cover art downloading functionality
- **Metadata Extraction**: Parse music file metadata
- **HTTP Support**: Uses drakma for downloading cover art
- **Persistence**: Uses cl-prevalence for database backend
- **Regex Support**: Uses cl-ppcre for pattern matching

**Best For:** Building music library management applications with database-backed organization and multiple user interfaces.

---


## clamps

**System Name:** `clamps`

**Purpose:** Common Lisp Aided Music Production System.

**Upstream:** [Project source](https://github.com/ormf/clamps)

**ocicl recipes:** [clamps](https://github.com/ocicl/clamps/blob/master/README.org)

---


## cm-incudine

**System Name:** `cm-incudine`

**Purpose:** Realtime bindings to Common Music 2 using incudine.

**Why Use It:**
- **Realtime Common Music**: Extends Common Music 2 with realtime capabilities using the incudine system
- **Output Protocols**: Supports realtime MIDI, FUDI, OSC and arbitrary function calls
- **Process Invocation**: Realtime processes run via `events` with an incudine stream or `*rts-out*`, or via `sprout`

**Best For:** Composers using Common Music who want realtime MIDI, OSC or FUDI output through incudine.

**Note:** Deprecated and merged into Clamps; incudine works only with SBCL and needs JACK or PortMidi.

**Upstream:** [Project source](https://github.com/ormf/cm-incudine)

**ocicl recipes:** [cm-incudine](https://github.com/ocicl/cm-incudine/blob/master/README.org)

---


## cm-utils

**System Name:** `cm-utils`

**Purpose:** Cm-utils adds coroutine-like process constructs for realtime common music 2.

**Why Use It:**
- **Coroutine Processes**: Adds coroutine-like process constructs for realtime Common Music 2
- **Arbitrary Bodies**: `rt-proc` works on arbitrary Lisp bodies, allowing multiple waits and recursive synchronous subprocesses
- **Subprocess Macros**: `rt-sprout` starts a non-blocking subprocess and `rt-sub` a blocking one
- **Works With events**: cm's `events` function can also be used with `rt-proc`

**Best For:** Realtime Common Music 2 users who need more general processes than cm's loop-like `process` macro.

**Note:** Deprecated and merged into Clamps; limitations of cl-cont apply.

**Upstream:** [Project source](https://github.com/ormf/cm-utils)

**ocicl recipes:** [cm-utils](https://github.com/ocicl/cm-utils/blob/master/README.org)

---


## lyrics

**System Name:** `lyrics`

**Purpose:** A Common Lisp library for searching and storing song lyrics.

**Why Use It:**
- **Lyrics Search**: Fetches lyrics given an artist and song name
- **Reverse Search**: `search-song` finds songs in a local database whose lyrics contain a string

**Best For:** Looking up song lyrics or finding songs from a lyric fragment.

**Upstream:** [Project source](https://github.com/mihaiolteanu/lyrics)

**ocicl recipes:** [lyrics](https://github.com/ocicl/lyrics/blob/master/README.org)

---


## roan

**System Name:** `roan`

**Purpose:** A library of Common Lisp code for writing applications for change ringing.

**Upstream:** [Project source](https://bitbucket.org/dfmorrison/roan)

**ocicl recipes:** [roan](https://github.com/ocicl/roan/blob/master/README.org)

**ocicl registry names:** `roan`

---


## stumpwm-sndioctl

**System Name:** `stumpwm-sndioctl`

**Purpose:** Control sndioctl from StumpWM.

**Why Use It:**
- **Volume Control**: Controls volume from StumpWM using OpenBSD's sndioctl
- **Status Messages**: Shows messages as you change volume
- **Key Commands**: Provides `toggle-mute`, `volume-down` and `volume-up` commands for key bindings

**Best For:** StumpWM users on OpenBSD who use sndioctl for audio.

**Note:** Uses OpenBSD's sndioctl.

**Upstream:** [Project source](https://github.com/fagg/stumpwm-sndioctl)

**ocicl recipes:** [stumpwm-sndioctl](https://github.com/ocicl/stumpwm-sndioctl/blob/master/README.org)

**ocicl registry names:** `stumpwm-sndioctl`

---


## zbucium

**System Name:** `zbucium`

**Purpose:** A Common Lisp library for a last.fm music player.

**Why Use It:**
- **Music Player**: last.fm music player with lyrics and scrobble support
- **Playback**: Plays songs from YouTube with mpv in the background
- **Player Foundation**: Can be the base for a more interactive player such as zbucium-stump for StumpWM

**Best For:** Best for building a last.fm driven music player in Lisp.

**Note:** Depends on the lastfm, youtube and lyrics libraries by the same author.

**Upstream:** [Project source](https://github.com/mihaiolteanu/zbucium)

**ocicl recipes:** [zbucium](https://github.com/ocicl/zbucium/blob/master/README.org)

---
