# File-System: Pathnames

9 libraries

---

## cl-fad

**System Name:** `cl-fad`

**Purpose:** Portable pathname library for file and directory operations.

**Why Use It:**
- **Portable Pathnames**: Consistent pathname handling
- **Directory Operations**: Walk, copy, delete directories
- **File Operations**: Copy, delete, list files
- **Wildcards**: Portable wildcard support
- **Testing**: Comes with test suite
- **Documentation**: Well-documented
- **ASDF**: Easy installation

**Best For:** Portable file and directory manipulation.

**Note:** Cross-platform filesystem operations.

**ocicl recipes:** [cl-fad](https://github.com/ocicl/cl-fad/blob/main/README.org)

**ocicl registry names:** `cl-fad`

---


## pathname-utils

**System Name:** `pathname-utils`

**Purpose:** Pathname manipulation utilities.

**Why Use It:**
- **Moved to Codeberg**: Project relocated in August 2025
- **By Shinmera**: Check https://shinmera.com/projects/pathname-utils

**Best For:** Pathname manipulation, file path utilities.

**Note:** This repository no longer receives updates. Use Codeberg instead.

**ocicl recipes:** [pathname-utils](https://github.com/ocicl/pathname-utils/blob/master/README.org)

**ocicl registry names:** `pathname-utils`

---


## mnas-path

**System Name:** `mnas-path`

**Purpose:** Pathname manipulation utilities.

**Why Use It:**
- **Path Operations**: Utilities for working with pathnames
- **File System**: Common file system path manipulations
- **String Integration**: Works with mnas-string for path processing

**Best For:** File path manipulation, pathname utilities.

**Note:** GNU GPL v3. Depends on cl-fad and mnas-string.

**ocicl recipes:** [mnas-path](https://github.com/ocicl/mnas-path/blob/master/README.org)

**ocicl registry names:** `mnas-path`

---


## monkeylib-pathnames

**System Name:** `com.gigamonkeys.pathnames`

**Purpose:** Library to smooth over implementation differences in pathname treatment.

**Why Use It:**
- **Portability**: Consistent pathname behavior across implementations
- **Implementation Abstraction**: Hides implementation-specific pathname quirks
- **Standard Interface**: Common pathname operations

**Best For:** Portable pathname handling, cross-implementation compatibility.

**Note:** Peter Seibel's pathname utilities. Addresses CL implementation differences.

**ocicl recipes:** [monkeylib-pathnames](https://github.com/ocicl/monkeylib-pathnames/blob/master/README.org)

**ocicl registry names:** `com.gigamonkeys.pathnames`

---


## illogical-pathnames

**System Name:** `illogical-pathnames`

**Purpose:** Mostly filesystem-position-independent pathnames.

**Why Use It:**
- **Relative Paths**: Position-independent pathname construction
- **Portable Paths**: Filesystem-location-independent code
- **Path Utilities**: Simplify pathname handling
- **Logical Alternative**: Alternative to CL logical pathnames
- **Illogical Hosts**: Pathnames relative to base directories via illogical hosts such as :HOME

**Best For:** Portable file access, relative pathname handling, build systems.

**Note:** Licensed under BSD 3-clause. Author: Robert Smith.

**ocicl recipes:** [illogical-pathnames](https://github.com/ocicl/illogical-pathnames/blob/master/README.org)

**ocicl registry names:** `illogical-pathnames`

---


## path-parse

**System Name:** `path-parse`

**Purpose:** Parse the PATH environment variable, portably.

**Why Use It:**
- **PATH Parsing**: Parse system PATH variable
- **Portable**: Works across different operating systems
- **UIOP**: Uses UIOP for portability
- **Split Sequence**: Parse path separators correctly
- **Environment Variables**: Handle system environment
- **Simple API**: Straightforward path parsing

**Best For:** Applications that need to locate executables or parse the system PATH variable portably.

**ocicl recipes:** [path-parse](https://github.com/ocicl/path-parse/blob/master/README.org)

**ocicl registry names:** `path-parse`

---


## path-string

**System Name:** `path-string`

**Purpose:** String pathname utilities.

**Why Use It:**
- **Node.js-Style Paths**: Path utilities based on Node.js `path`, such as `normalize`, `join`, `resolve` and `relative`
- **Path Parts**: Provides `dirname`, `basename`, `extname` and `parse` to split paths
- **String Only**: Performs string transformations without consulting the file system

**Best For:** Best for manipulating Unix-style path strings the way Node.js `path` does.

**Note:** The Windows-compatible version is not yet implemented.

**Upstream:** [Project source](https://github.com/wemeetagain/path-string)

**ocicl recipes:** [path-string](https://github.com/ocicl/path-string/blob/master/README.org)

**ocicl registry names:** `path-string`

---


## ppath

**System Name:** `ppath`

**Purpose:** Common Lisp's implementation of the Python's os.path module.

**Upstream:** [Project source](https://github.com/fourier/ppath)

**ocicl recipes:** [ppath](https://github.com/ocicl/ppath/blob/master/README.org)

**ocicl registry names:** `ppath`

---


## trivial-glob

**System Name:** `trivial-glob`

**Purpose:** Shell-style glob pattern matching and filesystem globbing for Common Lisp.

**Why Use It:**
- **Shell Globs**: Shell-style glob matching and filesystem globbing
- **Recursive Search**: Supports `**` recursion
- **Brace Expansion**: Supports `{a,b}` expansion and character classes
- **Exclusions**: `glob` takes an `:exclude` pattern
- **Beyond UIOP**: Meant for richer patterns than the basic wildcards of UIOP

**Best For:** Finding files with patterns like `**/*.lisp` including exclusions.

**Upstream:** [Project source](https://github.com/fukamachi/trivial-glob)

**ocicl recipes:** [trivial-glob](https://github.com/ocicl/trivial-glob/blob/master/README.org)

**ocicl registry names:** `trivial-glob`

---
