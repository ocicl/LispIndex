# File-System: Utilities

12 libraries

---

## depot

**System Name:** `depot`

**Purpose:** File storage abstraction layer.

**Why Use It:**
- **Storage Abstraction**: Abstract over file storage backends
- **Multiple Backends**: Support for different storage systems

**Best For:** Applications needing flexible file storage backends.

**Note:** Repository moved to Codeberg.

**ocicl recipes:** [depot](https://github.com/ocicl/depot/blob/master/README.org)

**Additional ASDF systems:** `depot-zip`

**ocicl registry names:** `depot`

---


## file-types

**System Name:** `file-types`

**Purpose:** Classify file types hierarchically with MIME type support.

**Why Use It:**
- **Hierarchical**: Classify files in a hierarchy
- **MIME Types**: Associate and query MIME types
- **Simple Scheme**: Easy classification system

**Best For:** Applications needing file type classification.

**Note:** See manual at http://mr.gy/software/file-types/

**ocicl recipes:** [file-types](https://github.com/ocicl/file-types/blob/master/README.org)

**ocicl registry names:** `file-types`

---


## file-attributes

**System Name:** `file-attributes`

**Purpose:** Cross-platform file attribute access.

**Why Use It:**
- **File Metadata**: Access extended file attributes
- **Repository Moved**: Now on Codeberg (shinmera.com/projects/file-attributes)
- **Shinmera Project**: Part of Shinmera's ecosystem

**Best For:** File system operations, metadata access.

**Note:** Repository moved from GitHub to Codeberg in August 2025.

**ocicl recipes:** [file-attributes](https://github.com/ocicl/file-attributes/blob/master/README.org)

**ocicl registry names:** `file-attributes`

---


## file-finder

**System Name:** `file-finder`

**Purpose:** Rapid file search, inspection and manipulation.

**Why Use It:**
- **Fast Search**: Enable rapid file searching
- **File Inspection**: Inspect file attributes
- **File Manipulation**: Manipulate files programmatically
- **Dependencies**: Uses named-readtables, alexandria, serapeum, local-time, file-attributes, str
- **GPL3+ License**: Open source
- **Maintained**: Active maintenance by lisp-maintainers

**Best For:** File system operations, file searching, file management tools.

**Note:** Useful for building file management utilities in Common Lisp.

**ocicl recipes:** [file-finder](https://github.com/ocicl/file-finder/blob/master/README.org)

**ocicl registry names:** `file-finder`

---


## filesystem-utils

**System Name:** `filesystem-utils`

**Purpose:** Common filesystem operations and utilities.

**Why Use It:**
- **File Operations**: Common filesystem utilities
- **Repository Moved**: Now on Codeberg (shinmera.com/projects/filesystem-utils)
- **Shinmera Project**: Part of Shinmera's ecosystem
- **Convenience**: High-level filesystem operations

**Best For:** File system manipulation, path operations, file management.

**Note:** Repository moved from GitHub to Codeberg in August 2025.

**ocicl recipes:** [filesystem-utils](https://github.com/ocicl/filesystem-utils/blob/master/README.org)

**ocicl registry names:** `filesystem-utils`

---


## fof

**System Name:** `fof`

**Purpose:** File-Object Finder for rapid file search, inspection and manipulation.

**Why Use It:**
- **File Search**: Rapid file finding
- **Object-Oriented**: File-object abstraction
- **Inspection**: Inspect file properties
- **Manipulation**: Manipulate files programmatically
- **Media Files**: `fof/mf` supports media metadata via ffprobe
- **Package-Inferred**: Modern ASDF 3.1+ system
- **GPL3+**: Open source

**Best For:** File management, search tools, media file processing.

**Note:** Requires ASDF 3.1+. Media support uses FFmpeg's ffprobe.

**ocicl recipes:** [fof](https://github.com/ocicl/fof/blob/master/README.org)

**ocicl registry names:** `fof`

---


## copy-directory

**System Name:** `copy-directory`

**Purpose:** Copy a directory with all contents.

**Why Use It:**
- **Directory Operations**: Simple utility to recursively copy directories
- **Cross-Platform**: Uses uiop, cl-fad, and which for portability
- **File System Management**: Handle directory copying in build scripts

**Best For:** Build systems, deployment scripts, file management utilities.

**Note:** MIT licensed. Simple but essential file system utility.

**ocicl recipes:** [copy-directory](https://github.com/ocicl/copy-directory/blob/master/README.org)

**ocicl registry names:** `copy-directory`

---


## nfiles

**System Name:** `nfiles`

**Purpose:** Manage file persistence and loading.

**Why Use It:**
- **File Management**: Structured file persistence
- **GPG Support**: Encrypted file handling
- **Pathname Helpers**: Enhanced pathname utilities
- **Auto-loading**: Automatic file loading
- **Garbage Collection**: File resource management
- **Atlas Engineer**: Part of Atlas Engineer ecosystem
- **Profile System**: Multi-profile file management

**Best For:** Applications needing sophisticated file persistence with encryption, profiles, and automatic loading.

**ocicl recipes:** [nfiles](https://github.com/ocicl/nfiles/blob/master/README.org)

**ocicl registry names:** `nfiles`

---


## tmpdir

**System Name:** `tmpdir`

**Purpose:** Simple library to create temporary directories.

**Why Use It:**
- **Temp Directories**: Create temporary directories
- **Cleanup**: Automatic or manual cleanup
- **CL-FAD**: File utilities
- **Simple API**: Easy to use
- **MIT License**: Permissive license

**Best For:** Applications needing to create temporary directories for testing, caching, or temporary file storage.

**ocicl recipes:** [tmpdir](https://github.com/ocicl/tmpdir/blob/master/README.org)

**ocicl registry names:** `tmpdir`

---


## trivial-file-size

**System Name:** `trivial-file-size`

**Purpose:** Stat a file's size.

**Why Use It:**
- **File Size**: Get file size efficiently
- **POSIX Stat**: Uses native stat calls
- **Cross-Platform**: Multiple implementations
- **SBCL/CMUCL/CLISP**: Native support
- **Allegro**: Native support
- **MIT License**: Permissive license

**Best For:** Applications needing efficient file size queries without reading entire files.

**ocicl recipes:** [trivial-file-size](https://github.com/ocicl/trivial-file-size/blob/master/README.org)

**ocicl registry names:** `trivial-file-size`

---


## temporary-file

**System Name:** `temporary-file`

**Purpose:** Common Lisp temporary file creation library.

**Upstream:** [Project source](https://github.com/hanshuebner/temporary-file)

**ocicl recipes:** [temporary-file](https://github.com/ocicl/temporary-file/blob/master/README.org)

**ocicl registry names:** `temporary-file`

---


## torta

**System Name:** `torta`

**Purpose:** A terminal tool for exploring disk usage.

**Why Use It:**
- **Disk Usage Chart**: Clones Filelight's way of representing disk usage
- **SWF Output**: Example writes output to an `.swf` file with `torta:torta`

**Best For:** Visualizing disk usage of a directory.

**Note:** Needs the freeserif.fo file in the right directory when source and binaries are kept separate.

**Upstream:** [Project source](https://github.com/sgarciac/torta)

**ocicl recipes:** [torta](https://github.com/ocicl/torta/blob/master/README.org)

---
