# Compression: Archives

8 libraries

---

## archive

**System Name:** `archive`

**Purpose:** Reading and writing common archive formats (tar, zip, cpio, etc.).

**Why Use It:**
- **Multiple Formats**: Support for tar, zip, cpio, and other archive formats
- **Pure Lisp**: No external dependencies for basic formats
- **Read and Write**: Both extract and create archives
- **Streaming**: Stream-based processing for large archives

**Best For:** Applications needing to work with archive files without shelling out to external tools.

**ocicl recipes:** [archive](https://github.com/ocicl/archive/blob/master/README.org)

**ocicl registry names:** `archive`

---


## cl-tar

**System Name:** `tar` (with subsystems `tar/extract`, `tar/create`, `tar/simple-extract`)

**Purpose:** High-level interface for tar archives.

**Why Use It:**
- **Tar Support**: Read and write tar archives
- **Simple Extract**: Easy extraction with `tar/simple-extract`
- **Full Extract**: Preserve metadata and symlinks with `tar/extract`
- **Create Archives**: Create tar archives with `tar/create`
- **Recursive**: Support for recursive directory archiving
- **Cross-Platform**: Portable tar operations

**Best For:** Applications creating or extracting tar archives.

**Note:** `tar/create` requires special osicat version on Windows.

**ocicl recipes:** [cl-tar](https://github.com/ocicl/cl-tar/blob/master/README.org)

**Additional ASDF systems:** `tar-cli`, `tar-cli-asdf`

**ocicl registry names:** `tar`, `tar-cli`, `tar-cli-asdf`

---


## cl-tar-file

**System Name:** `tar-file`

**Purpose:** Low-level tar archive format reading and writing.

**Why Use It:**
- **Multiple Formats**: POSIX ustar, PAX, GNU, v7 tar formats
- **Stream-Based**: Works with streams
- **Auto-Detection**: Automatically detects tar format
- **Seeking Support**: Seek within archives (on seekable streams)
- **Low-Level**: Focused on physical tar entries
- **Test Suite**: Comprehensive test coverage

**Best For:** Low-level tar file manipulation or building higher-level tar tools.

**Note:** Fork of Nathan Froyd's archive library with improvements.

**ocicl recipes:** [cl-tar-file](https://github.com/ocicl/cl-tar-file/blob/master/README.org)

**ocicl registry names:** `tar-file`

---


## trivial-compress

**System Name:** `trivial-compress`

**Purpose:** Compress a directory.

**Why Use It:**
- **Directory Compression**: Compress entire directories
- **Archive**: Archive library support
- **ZIP**: Zip format support
- **Native Tools**: Falls back to system tools
- **Alexandria**: Utility support
- **MIT License**: Permissive license

**Best For:** Applications needing to create compressed archives of directories for distribution or backup.

**ocicl recipes:** [trivial-compress](https://github.com/ocicl/trivial-compress/blob/master/README.org)

**ocicl registry names:** `trivial-compress`

---


## trivial-extract

**System Name:** `trivial-extract`

**Purpose:** Extract .tar/.tar.gz/.zip files.

**Why Use It:**
- **Archive Extraction**: Extract compressed archives
- **Multiple Formats**: tar, tar.gz, zip support
- **Archive Library**: Pure Lisp extraction
- **Native Tools**: Falls back to system tools
- **CL-FAD**: File utilities
- **MIT License**: Permissive license

**Best For:** Applications needing to extract compressed archive files for installation or data processing.

**ocicl recipes:** [trivial-extract](https://github.com/ocicl/trivial-extract/blob/master/README.org)

**ocicl registry names:** `trivial-extract`

---


## zip

**System Name:** `zip`

**Purpose:** Library for ZIP archive file reading and writing.

**Why Use It:**
- **ZIP Archives**: Read and write ZIP files
- **Compression**: Uses Salza2 for compression
- **Gray Streams**: Stream-based interface
- **Character Encoding**: Babel integration
- **CL-FAD**: File system utilities
- **Lisp-LGPL License**: Free software licensing

**Best For:** Applications needing to create or extract ZIP archives programmatically.

**ocicl recipes:** [zip](https://github.com/ocicl/zip/blob/master/README.org)

**ocicl registry names:** `zip`

---


## zippy

**System Name:** `zippy`

**Purpose:** A fast zip archive library.

**Why Use It:**
- **Fast ZIP**: High-performance ZIP operations
- **Multiple Compression**: Deflate (3bz) and DEFLATE (Salza2) support
- **Encryption**: PKWARE encryption support
- **File Attributes**: Preserve file metadata
- **Pathname Utilities**: Advanced path handling
- **Documentation**: Comprehensive documentation
- **zlib License**: Permissive licensing

**Best For:** High-performance applications requiring fast ZIP archive creation and extraction with modern features.

**ocicl recipes:** [zippy](https://github.com/ocicl/zippy/blob/master/README.org)

**ocicl registry names:** `zippy`

---


## libarchive

**System Names:** `libarchive`, `libarchive/ffi`, `libarchive/cli`

**Purpose:** CFFI bindings and a command-line interface for inspecting, creating, and extracting archives with libarchive.

**Why Use It:**
- **Many Archive Formats**: Reads, writes and extracts tar, zip, 7z, cpio, iso9660, ar and xar, and reads rar and cab
- **Filters**: Supports gzip, bzip2, xz, lzma, zstd, lz4, lzip, compress, uuencode and base64 filters
- **Two Layers**: `libarchive/ffi` wraps every function in the archive headers, and `libarchive` adds readers, writers and entries
- **Flexible Sources**: Readers and writers work on files, octet vectors and any binary Lisp stream

**Best For:** Reading, creating and extracting archives of many formats from Lisp.

**Note:** Requires the libarchive shared library installed.

**Upstream:** [Project source](https://github.com/lispnik/libarchive)

**ocicl recipes:** [libarchive](https://github.com/ocicl/libarchive/blob/main/README.org)

**ocicl registry names:** `libarchive`, `libarchive/cli`, `libarchive/ffi`

---
