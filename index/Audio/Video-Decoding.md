# Audio: Video-Decoding

3 libraries

---

## cl-video

**System Name:** `cl-video`

**Purpose:** Video decoder core implemented in Common Lisp with format modules.

**Why Use It:**
- **Pure Lisp**: Video decoding in Common Lisp
- **Modular Design**: Separate modules for AVI, GIF formats
- **Thread Support**: Uses bordeaux-threads
- **Extensible**: Add custom video formats

**Best For:** Video processing, multimedia applications, format conversion.

**Note:** BSD license. Version 1.5. Includes cl-video-avi and cl-video-gif modules.

**ocicl recipes:** [cl-video](https://github.com/ocicl/cl-video/blob/master/README.org)

**ocicl registry names:** `cl-video`

---


## cl-theora

**System Name:** `cl-theora`

**Purpose:** OGG/Theora video decoder via theorafile C library.

**Why Use It:**
- **Video Decoding**: Decode Theora video format
- **OGG Container**: Support for OGG/Theora files
- **CFFI Bindings**: Wraps theorafile C library
- **Memory Regions**: Efficient memory management

**Best For:** Video playback, multimedia applications, game cutscenes, media players.

**Note:** zlib license. By Shinmera. Part of Shirakumo multimedia ecosystem.

**ocicl recipes:** [cl-theora](https://github.com/ocicl/cl-theora/blob/master/README.org)

**ocicl registry names:** `cl-theora`

---


## cl-v4l2

**System Name:** `cl-v4l2`

**Purpose:** Common Lisp bindings to Video4Linux2.

**Upstream:** [Project source](http://repo.or.cz/cl-v4l2)

**ocicl recipes:** [cl-v4l2](https://github.com/ocicl/cl-v4l2/blob/master/README.org)

---
