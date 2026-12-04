# Game-Dev: SDL2-Addons

3 libraries

---

## cl-sdl2-image

**System Name:** `sdl2-image`

**Purpose:** Wrapper for SDL2_image library (load various image formats).

**Why Use It:**
- **Image Loading**: Load PNG, JPG, TIF images
- **SDL Integration**: Works seamlessly with cl-sdl2
- **Auto-Generation**: Uses cl-autowrap for bindings
- **Simple API**: Easy `load-image` function

**Best For:** SDL2 applications needing to load image files.

**Note:** Requires SDL2_image C library.

**ocicl recipes:** [cl-sdl2-image](https://github.com/ocicl/cl-sdl2-image/blob/master/README.org)

**ocicl registry names:** `sdl2-image`

---


## cl-sdl2-mixer

**System Name:** `sdl2-mixer`

**Purpose:** Wrapper for SDL2_Mixer library (audio mixing).

**Why Use It:**
- **Audio Mixing**: Mix multiple audio channels
- **Multiple Formats**: Support for OGG, WAV, MOD, MP3
- **Sound Effects**: Play sound effects on channels
- **Music Playback**: Stream music files
- **Volume Control**: Per-channel volume control
- **Examples**: Includes working examples

**Best For:** SDL2 games requiring sound effects and music.

**Note:** Requires SDL2_Mixer C library.

**ocicl recipes:** [cl-sdl2-mixer](https://github.com/ocicl/cl-sdl2-mixer/blob/master/README.org)

**ocicl registry names:** `sdl2-mixer`

---


## cl-sdl2-ttf

**System Name:** `sdl2-ttf`

**Purpose:** Wrapper for SDL2_TTF library (TrueType font rendering).

**Why Use It:**
- **Font Rendering**: Render TrueType and OpenType fonts
- **Three Rendering Modes**: Solid, shaded, and blended
- **Text Support**: Latin, UTF-8, Unicode, and Glyph rendering
- **SDL Integration**: Returns SDL surfaces for easy integration

**Best For:** SDL2 applications needing to render text from TTF/OTF fonts.

**Note:** Requires SDL2_TTF C library.

**ocicl recipes:** [cl-sdl2-ttf](https://github.com/ocicl/cl-sdl2-ttf/blob/master/README.org)

**ocicl registry names:** `sdl2-ttf`

---
