# Graphics: Images

36 libraries

---

## 3b-hdr

**System Name:** `3b-hdr`

**Purpose:** Read and write Radiance HDR image files in RGBE (shared-exponent) format.

**Why Use It:**
- **HDR Image Support**: Work with High Dynamic Range images that store a wider range of luminance values than standard formats
- **OpenGL Integration**: Returns data in formats directly usable with cl-opengl (RGB9-E5 or float)
- **Flexible Output**: Choose between packed RGB9-E5 format or separate float components
- **Coordinate System Control**: Handle Y-up/Y-down orientation conversions for different graphics APIs
- **Compression Support**: Reads and writes both RLE-compressed and uncompressed scanlines
- **Graphics Pipeline**: Essential for physically-based rendering, environment mapping, and tone mapping workflows

**Best For:** Graphics applications requiring HDR imaging support, particularly those using physically-based rendering or environment maps.

**ocicl recipes:** [3b-hdr](https://github.com/ocicl/3b-hdr/blob/master/README.org)

**ocicl registry names:** `3b-hdr`

---


## cl-jpeg

**System Name:** `cl-jpeg`

**Purpose:** Baseline JPEG codec (encoder/decoder) in Common Lisp.

**Why Use It:**
- **JPEG Support**: Read and write JPEG images
- **Pure Lisp**: No external dependencies
- **Colorspace**: Optional RGB/YUV colorspace conversion
- **Grayscale**: Supports grayscale images
- **Reusable Buffers**: Performance optimization via buffer reuse
- **Stream Support**: Decode from streams or files

**Best For:** Applications needing JPEG image processing without external libraries.

**ocicl recipes:** [cl-jpeg](https://github.com/ocicl/cl-jpeg/blob/master/README.org)

**ocicl registry names:** `cl-jpeg`

---


## zpng

**System Name:** `zpng`

**Purpose:** Library for writing PNG (Portable Network Graphics) files.

**Why Use It:**
- **PNG Writing**: Create PNG images from pixel data
- **Simple API**: Easy image creation interface
- **Compression**: Uses salza2 for ZLIB compression
- **Multiple Formats**: RGB, RGBA, grayscale support
- **Pure Lisp**: No external C dependencies
- **BSD License**: Permissive licensing
- **Lightweight**: Focused on writing only

**Best For:** Generating PNG images programmatically.

**Note:** Used by vecto for PNG output.

**ocicl recipes:** [zpng](https://github.com/ocicl/zpng/blob/master/README.org)

**ocicl registry names:** `zpng`

---


## cl-png

**System Name:** `cl-png`

**Purpose:** Library for reading and writing PNG (Portable Network Graphics) files.

**Why Use It:**
- **Read and Write**: Full PNG file I/O support
- **Multiple Formats**: RGB, RGBA, grayscale, indexed color
- **Pixel Access**: Direct pixel manipulation
- **Decoding**: Full PNG decoding including transparency
- **LGPL License**: Free software license
- **Well-Tested**: Mature and stable

**Best For:** Applications that need to both read and write PNG files.

**Note:** More comprehensive than zpng but with LGPL license.

**ocicl recipes:** [cl-png](https://github.com/ocicl/cl-png/blob/master/README.org)

**Additional ASDF systems:** `png`

**ocicl registry names:** `png`

---


## skippy

**System Name:** `skippy`

**Purpose:** Library for reading and writing GIF (Graphics Interchange Format) files.

**Why Use It:**
- **GIF Read/Write**: Complete GIF file I/O support
- **Animations**: Create animated GIF files
- **Color Tables**: Handle GIF color palettes
- **Transparency**: Support for transparent pixels
- **BSD License**: Permissive licensing
- **Simple API**: Easy to use interface

**Best For:** Creating and manipulating GIF images and animations.

**Note:** Primary Common Lisp library for GIF file operations.

**ocicl recipes:** [skippy](https://github.com/ocicl/skippy/blob/master/README.org)

**ocicl registry names:** `skippy`

---


## imago

**System Name:** `imago`

**Purpose:** Image manipulation library supporting PNG, PCX, PNM, TGA, JPEG formats.

**Why Use It:**
- **Multiple Formats**: PNG, PCX, PNM, TGA, JPEG
- **libjpeg-turbo**: Optional fast JPEG via libjpeg-turbo
- **pngload Integration**: Faster PNG loading via pngload
- **Operations**: Resize, rotate, emboss, convolve, flip
- **Drawing**: Lines, circles, bezier curves, polygons
- **Color Manipulation**: RGB, grayscale, indexed color
- **Connected Components**: Component labeling
- **Distance Transform**: EDT and Manhattan
- **Jupyter Integration**: Display images in Jupyter notebooks

**Best For:** Image processing, computer vision, graphics applications.

**Note:** Comprehensive image library with many transformations and effects.

**ocicl recipes:** [imago](https://github.com/ocicl/imago/blob/master/README.org)

**ocicl registry names:** `imago`

---


## opticl

**System Name:** `opticl`

**Purpose:** High-performance library for representing and processing images.

**Why Use It:**
- **Native CL Arrays**: Images as specialized arrays
- **Multiple Values**: Efficient pixel access without consing
- **Type-Driven**: Compiler optimization via type declarations
- **File Formats**: PNG, JPEG, TIFF, PBM, PNM, GIF
- **Zero Consing**: No heap allocation in tight loops
- **read-*-file/write-*-file**: Simple I/O functions
- **pixel**: Get/set individual pixels with multiple-value returns

**Best For:** Image processing, computer vision, graphics, photo manipulation.

**Note:** By Cyrus Harmon. Designed for SBCL performance. opticl-core required.

**ocicl recipes:** [opticl](https://github.com/ocicl/opticl/blob/master/README.org)

**ocicl registry names:** `opticl`

---


## cl-bmp

**System Name:** `cl-bmp`

**Purpose:** BMP image format reading and writing library for Common Lisp.

**Why Use It:**
- **BMP Format Support**: Read and write Windows BMP image files
- **Shinmera Project**: Part of the Shinmera Common Lisp project ecosystem

**Best For:** Applications requiring BMP image format support, image conversion utilities, and graphics applications dealing with Windows bitmap files.

**Note:** Repository has moved to Codeberg in August 2025 due to Microsoft platform issues. GitHub repository no longer receives updates - submit issues and patches to shirakumo@tymoon.eu or Codeberg repository.

**ocicl recipes:** [cl-bmp](https://github.com/ocicl/cl-bmp/blob/master/README.org)

**ocicl registry names:** `cl-bmp`

---


## cl-cffi-gdk-pixbuf

**System Name:** `cl-cffi-gdk-pixbuf`

**Purpose:** Lisp binding to the GdkPixbuf image loading and manipulation library.

**Why Use It:**
- **Image Format Support**: Load and manipulate various image formats through GdkPixbuf
- **GTK Integration**: Automatically loaded by cl-cffi-gtk3 and cl-cffi-gtk4
- **Standalone Usage**: Can be used independently from GTK libraries
- **Modern Architecture**: Separated from monolithic cl-cffi-gtk for modularity

**Best For:** Image loading in GTK applications, standalone image processing, supporting multiple image formats, and applications requiring GdkPixbuf's image manipulation capabilities.

**Note:** Formerly part of cl-cffi-gtk library, now independent for flexible use. Loaded automatically by GTK 3 and GTK 4 bindings. Complements cl-cffi-gtk3/gtk4 ecosystem.

**ocicl recipes:** [cl-cffi-gdk-pixbuf](https://github.com/ocicl/cl-cffi-gdk-pixbuf/blob/master/README.org)

**ocicl registry names:** `cl-cffi-gdk-pixbuf`

---


## cl-gd

**System Name:** `cl-gd`

**Purpose:** Common Lisp wrapper for GD graphics library.

**Why Use It:**
- **Image Generation**: Create and manipulate PNG, JPEG, GIF, WebP images
- **Drawing Primitives**: Lines, shapes, text rendering with TrueType fonts
- **Format Support**: Multiple image formats through GD's supporting libraries

**Best For:** Image generation, charts, thumbnails, web graphics, captchas.

**Note:** Installation requires libgd2-xpm-dev and supporting libraries.

**ocicl recipes:** [cl-gd](https://github.com/ocicl/cl-gd/blob/master/README.org)

**ocicl registry names:** `cl-gd`

---


## cl-ktx

**System Name:** `cl-ktx`

**Purpose:** Implementation of the Khronos KTX image file format for GPU texture storage.

**Why Use It:**
- **GPU-Ready Format**: Images are pre-packed for direct upload to GPU via gl-tex-image-2d
- **Binary Structures Backend**: Uses binary-structures library for efficient file I/O
- **OpenGL Integration**: Direct enum integers for OpenGL functions
- **Read/Write Support**: Both reading existing KTX files and writing new ones
- **Mipmap Support**: Handles mipmaps for texture level-of-detail

**Best For:** OpenGL/WebGL applications requiring efficient texture loading, game engines, 3D graphics applications.

**ocicl recipes:** [cl-ktx](https://github.com/ocicl/cl-ktx/blob/master/README.org)

**ocicl registry names:** `cl-ktx`

---


## cl-soil

**System Name:** `cl-soil`

**Purpose:** Bindings to the SOIL image loading library.

**Upstream:** [Project source](https://github.com/cbaggers/cl-soil)

**ocicl recipes:** [cl-soil](https://github.com/ocicl/cl-soil/blob/master/README.org)

**Additional ASDF systems:** `cl-soil`

**ocicl registry names:** `cl-soil`

---


## cl-tga

**System Name:** `cl-tga`

**Purpose:** TGA image file loader for OpenGL texture loading.

**Why Use It:**
- **TGA Loading**: Read Truevision TGA image files
- **OpenGL Ready**: Designed for OpenGL texture loading
- **BGR Format**: Preserves native BGR byte order
- **Image Properties**: Access width, height, channels, BPP, data
- **Simple API**: read-tga function returns image object

**Best For:** OpenGL textures, game assets, image loading, graphics programming.

**Note:** Non-RLE formats only currently. Returns data in BGR/BGRA format for direct GL use.

**ocicl recipes:** [cl-tga](https://github.com/ocicl/cl-tga/blob/master/README.org)

**ocicl registry names:** `cl-tga`

---


## cl-turbojpeg

**System Name:** `cl-turbojpeg`

**Purpose:** JPEG Turbo bindings for fast JPEG encoding/decoding.

**Why Use It:**
- **Fast JPEG**: Hardware-accelerated JPEG codec
- **Turbo Library**: Bindings to libjpeg-turbo
- **Encode/Decode**: Both reading and writing JPEG
- **High Performance**: Much faster than standard libjpeg

**Best For:** Image processing, photo applications, thumbnails, web images, games.

**Note:** zlib license. By Shinmera. Up-to-date bindings to JPEG Turbo library.

**ocicl recipes:** [cl-turbojpeg](https://github.com/ocicl/cl-turbojpeg/blob/master/README.org)

**ocicl registry names:** `cl-turbojpeg`

---


## opticl-core

**System Name:** `opticl-core`

**Purpose:** Core image representation types and utilities for opticl.

**Why Use It:**
- **Lightweight Core**: Minimal dependencies (only alexandria)
- **Type Definitions**: Base image array types and protocols
- **Separation of Concerns**: Core types separate from I/O and processing

**Best For:** Building custom image libraries, minimal image type support, opticl foundation.

**Note:** BSD by Cyrus Harmon. Required by opticl. Depends only on alexandria.

**ocicl recipes:** [opticl-core](https://github.com/ocicl/opticl-core/blob/master/README.org)

**ocicl registry names:** `opticl-core`

---


## jpeg-turbo

**System Name:** `jpeg-turbo`

**Purpose:** libjpeg-turbo wrapper for Common Lisp.

**Why Use It:**
- **Fast JPEG**: Leverages libjpeg-turbo performance
- **CFFI Binding**: Direct C library interface
- **JPEG Operations**: Read and write JPEG images
- **Optimized**: Uses highly optimized JPEG library

**Best For:** JPEG image processing, high-performance image I/O, graphics applications.

**Note:** Licensed under 2-clause BSD. Author: Vasily Postnicov. Version 1.0.

**ocicl recipes:** [jpeg-turbo](https://github.com/ocicl/jpeg-turbo/blob/master/README.org)

**ocicl registry names:** `jpeg-turbo`

---


## pngload

**System Name:** `pngload`

**Purpose:** A reader for the PNG image format.

**Why Use It:**
- **PNG Decoding**: Full PNG image format support
- **Metadata Support**: Reads EXIF and other PNG metadata via zpb-exif
- **Memory Mapping**: Uses mmap for efficient large file handling
- **Static Vectors**: Optimized memory access on supported implementations
- **Multiple Implementations**: Works on most CL implementations (SBCL, CCL, etc.)
- **Comprehensive**: Handles interlacing, filters, and all PNG chunk types
- **MIT License**: Permissive licensing

**Best For:** Game development, image processing applications, or any project requiring PNG image loading without external dependencies on image libraries.

**ocicl recipes:** [pngload](https://github.com/ocicl/pngload/blob/master/README.org)

**ocicl registry names:** `pngload`

---


## retrospectiff

**System Name:** `retrospectiff`

**Purpose:** A library for reading and writing TIFF images.

**Why Use It:**
- **TIFF Support**: Complete TIFF image format support
- **Multiple Compression**: LZW, JPEG, Deflate, PackBits compression
- **Metadata**: Full IFD (Image File Directory) support
- **Floating Point**: IEEE float support for scientific images
- **opticl Integration**: Works with opticl image processing
- **Binary Data**: Uses com.gigamonkeys.binary-data for parsing
- **BSD License**: Permissive licensing

**Best For:** Scientific imaging, medical imaging, document scanning, or any application requiring TIFF image format support.

**ocicl recipes:** [retrospectiff](https://github.com/ocicl/retrospectiff/blob/master/README.org)

**ocicl registry names:** `retrospectiff`

---


## zpb-exif

**System Name:** `zpb-exif`

**Purpose:** Read EXIF data from image files.

**Why Use It:**
- **EXIF Reading**: Extract EXIF metadata from images
- **Image Metadata**: Access camera settings, timestamps, GPS data
- **JPEG Support**: Read EXIF from JPEG files
- **Photography**: Essential for photo applications
- **No Dependencies**: Pure Common Lisp implementation
- **BSD License**: Permissive licensing

**Best For:** Photo management applications, image processors, or any system needing to extract EXIF metadata from images.

**ocicl recipes:** [zpb-exif](https://github.com/ocicl/zpb-exif/blob/master/README.org)

**ocicl registry names:** `zpb-exif`

---


## celosia

**System Name:** `celosia`

**Purpose:** Decoders for compressed SNES graphics in Sailor Moon S, for ROM editing.

**Why Use It:**
- **SNES Graphics**: Decodes the compressed sprites and backgrounds found in the Sailor Moon S ROM
- **ROM Modding Guide**: README walks through the tools and workflow for editing the ROM
- **SBCL Decoders**: The graphics decoders were written in SBCL

**Best For:** Fans modding the Sailor Moon S SNES ROM graphics.

**Upstream:** [Project source](https://git.sr.ht/~jungy/celosia)

**ocicl recipes:** [celosia](https://github.com/ocicl/celosia/blob/main/README.org)

**ocicl registry names:** `celosia`

---


## cepl.devil

**System Name:** `cepl.devil`

**Purpose:** DevIL image loading integration for CEPL.

**Why Use It:**
- **DevIL Loading**: Helper functions to load images through DevIL
- **CEPL Targets**: Loads straight into CEPL c-arrays or textures

**Best For:** Loading image files into CEPL textures.

**Upstream:** [Project source](https://github.com/cbaggers/cepl.devil)

**ocicl recipes:** [cepl.devil](https://github.com/ocicl/cepl.devil/blob/master/README.org)

---


## cepl.sdl2-image

**System Name:** `cepl.sdl2-image`

**Purpose:** SDL2_image integration for CEPL.

**Why Use It:**
- **Image to c-array**: `load-image-to-c-array` takes a filename and returns a CEPL c-array
- **Image to Texture**: `load-image-to-texture` takes a filename and returns a CEPL texture
- **sdl2-image Formats**: Accepts image files supported by sdl2-image

**Best For:** Loading image files into CEPL data through sdl2-image.

**Upstream:** [Project source](https://github.com/cbaggers/cepl.sdl2-image)

**ocicl recipes:** [cepl.sdl2-image](https://github.com/ocicl/cepl.sdl2-image/blob/master/README.org)

---


## cl-devil

**System Name:** `cl-devil`

**Purpose:** Common Lisp bindings for DevIL.

**Why Use It:**
- **DevIL Bindings**: Direct bindings to the DevIL image library's C API
- **Utility Wrappers**: Includes some utility functions that wrap the C API
- **Quicklisp Install**: Installable through Quicklisp, with DevIL's dynamic libraries made visible to CFFI

**Best For:** Loading and manipulating images through DevIL from Lisp.

**Upstream:** [Project source](https://github.com/zkat/cl-devil)

**ocicl recipes:** [cl-devil](https://github.com/ocicl/cl-devil/blob/master/README.org)

---


## cl-freeimage

**System Name:** `cl-freeimage`

**Purpose:** Lisp CFFI Bindings for FreeImage.

**Upstream:** [Project source](https://github.com/BradWBeer/cl-freeimage)

**ocicl recipes:** [cl-freeimage](https://github.com/ocicl/cl-freeimage/blob/master/README.org)

---


## cl-libpuzzle

**System Name:** `cl-libpuzzle`

**Purpose:** Libpuzzle binding for Common Lisp.

**Why Use It:**
- **FFI Interface**: Provides the libpuzzle FFI interface
- **Convenience Macro**: `with-context-cvecs` sets up and frees the context and vectors for you
- **Distance Comparison**: `puzzle-vector-normalized-distance` compares two vectors filled from files

**Best For:** Using libpuzzle from Common Lisp to compare files.

**Upstream:** [Project source](https://github.com/pocket7878/cl-libpuzzle)

**ocicl recipes:** [cl-libpuzzle](https://github.com/ocicl/cl-libpuzzle/blob/master/README.org)

---


## cl-sane

**System Name:** `sane`

**Purpose:** Bindings to the SANE scanner interface.

**Upstream:** [Project source](http://repo.or.cz/cl-sane)

**ocicl recipes:** [cl-sane](https://github.com/ocicl/cl-sane/blob/master/README.org)

---


## cl-tesseract

**System Name:** `cl-tesseract`

**Purpose:** Common Lisp bindings for the Tesseract OCR library.

**Why Use It:**
- **Tesseract Bindings**: CFFI bindings for the Tesseract OCR library
- **Text Extraction**: `image-to-text` takes a pathname and optional language and returns a string
- **hOCR Output**: `image-to-hocr` returns hOCR output

**Best For:** Extracting text from images with Tesseract OCR.

**Note:** Requires Tesseract 3.04; earlier versions such as 3.02 will not work.

**Upstream:** [Project source](https://github.com/GOFAI/cl-tesseract)

**ocicl recipes:** [cl-tesseract](https://github.com/ocicl/cl-tesseract/blob/master/README.org)

---


## halftone

**System Name:** `halftone`

**Purpose:** A simple image viewer in Common Lisp.

**Why Use It:**
- **Image Viewer**: A simple image viewer application
- **Qt Based**: Written in Common Lisp using the Qt framework

**Best For:** Viewing images in a small Lisp Qt application.

**Upstream:** [Project source](https://codeberg.org/Shinmera/halftone)

**ocicl recipes:** [halftone](https://github.com/ocicl/halftone/blob/master/README.org)

---


## imagine

**System Names:** `imagine`, `imagine/memory-region`, `imagine/foreign-pointer`, `imagine/raw`

**Purpose:** A general image decoding and manipulation library.

**Upstream:** [Project source](https://codeberg.org/shirakumo/imagine)

**ocicl recipes:** [imagine](https://github.com/ocicl/imagine/blob/master/README.org)

**ocicl registry names:** `imagine`

---


## perceptual-hashes

**System Name:** `perceptual-hashes`

**Purpose:** Perceptual image hashing for Common Lisp.

**Why Use It:**
- **Image Similarity**: Computes perceptual hashes for images as a measure of similarity
- **Three Algorithms**: Supports aHash (fastest, poor quality), dHash (fast enough, fair quality) and pHash (most robust)
- **Hamming Distance**: `hamming-distance` compares two hashes; a distance of about 5 or less means similar images
- **Image Formats**: Supports formats handled by imago plus jpeg

**Best For:** Best for detecting similar or near-duplicate images.

**Upstream:** [Project source](https://github.com/shamazmazum/perceptual-hashes)

**ocicl recipes:** [perceptual-hashes](https://github.com/ocicl/perceptual-hashes/blob/master/README.org)

**ocicl registry names:** `perceptual-hashes`

---


## png-read

**System Name:** `png-read`

**Purpose:** A PNG decoder for Common Lisp.

**Why Use It:**
- **PNG Decoder**: PNG decoder implementing all critical chunks and most ancillary chunks
- **Simple Entry Points**: `read-png-file` and `read-png-datastream` return a `png-state` object with `image-data`, width, height, bit depth and colour type
- **CRC Control**: `*crc-fail-behaviour*` selects `:error`, `:warn` or `:no-action` on checksum failure
- **Indexed Images**: For indexed images, `index-data` holds palette indices and `image-data` the decoded colors

**Best For:** Best for decoding PNG files into arrays in Common Lisp.

**Note:** Interlaced files are read without progressive loading, and ancillary chunks are mostly untested.

**Upstream:** [Project source](https://github.com/Ramarren/png-read)

**ocicl recipes:** [png-read](https://github.com/ocicl/png-read/blob/master/README.org)

**ocicl registry names:** `png-read`

---


## qoi

**System Name:** `qoi`

**Purpose:** Encodes and decodes the Quite OK Image format in Common Lisp.

**Why Use It:**
- **QOI Reader**: `decode` reads a QOI image from an octet stream, returning image, width, height, channels and colorspace
- **QOI Writer**: `encode` writes an image array to a binary output stream
- **Simple Image Array**: Images are 1D arrays of size width x height x channels, for RGB or RGBA

**Best For:** Best for reading and writing Quite OK Image Format files.

**Upstream:** [Project source](https://github.com/bpanthi977/qoi)

**ocicl recipes:** [qoi](https://github.com/ocicl/qoi/blob/master/README.org)

**ocicl registry names:** `qoi`

---


## skippy-renderer

**System Name:** `skippy-renderer`

**Purpose:** GIF renderer for SKIPPY.

**Why Use It:**
- **GIF Frame Rendering**: `render` turns GIF frames into full-size decompressed ARGB frames
- **Partial Frames**: Solves the issue that each GIF frame may only update part of the image
- **Conversion Use**: Frames can be encoded into a different file format

**Best For:** Converting GIF animations into other formats using SKIPPY.

**Upstream:** [Project source](https://github.com/phoe/skippy-renderer)

**ocicl recipes:** [skippy-renderer](https://github.com/ocicl/skippy-renderer/blob/master/README.org)

**ocicl registry names:** `skippy-renderer`

---


## targa

**System Name:** `targa`

**Purpose:** Targa Image Loading for Common Lisp.

**Why Use It:**
- **TGA Loader**: Truevision TGA image loader for Common Lisp
- **Raw Pixel Data**: Extracts pixel data into an accessible format without converting for any OS
- **Disk Or Stream**: `tga-load` reads from disk and `tga-read` from an octet input stream

**Best For:** Loading TGA images to feed into OpenGL textures or conversion to other formats.

**Upstream:** [Project source](https://github.com/massung/targa)

**ocicl recipes:** [targa](https://github.com/ocicl/targa/blob/master/README.org)

**ocicl registry names:** `targa`

---


## tesseract-capi

**System Name:** `tesseract-capi`

**Purpose:** Low level Tesseract C API wrapper for versions 3.05.02, 4.1.1 and 5.0.0.

**Why Use It:**
- **Tesseract Wrapper**: SWIG-generated C API wrappers for Tesseract
- **Versions**: Covers Tesseract 3.05.02, 4.1.1 and 5.0.0
- **Image To Text**: `image-to-text` with `*tessdata-directory*` set to your tessdata path

**Best For:** Running Tesseract OCR from Common Lisp through its C API.

**Upstream:** [Project source](https://github.com/egao1980/tesseract-capi)

**ocicl recipes:** [tesseract-capi](https://github.com/ocicl/tesseract-capi/blob/master/README.org)

---


## trivial-thumbnail

**System Name:** `trivial-thumbnail`

**Purpose:** Tiny Common Lisp library to create image thumbnails with imagemagick.

**Upstream:** [Project source](https://codeberg.org/shinmera/trivial-thumbnail)

**ocicl recipes:** [trivial-thumbnail](https://github.com/ocicl/trivial-thumbnail/blob/master/README.org)

**ocicl registry names:** `trivial-thumbnail`

---
