# File-System: FUSE

3 libraries

---

## cl-fuse

**System Name:** `cl-fuse`

**Purpose:** FUSE (Filesystem in Userspace) bindings for Common Lisp.

**Why Use It:**
- **Custom Filesystems**: Create filesystems in userspace
- **FUSE Interface**: Full FUSE API bindings
- **Stable**: README describes it as stable enough that changes are minimal
- **System Integration**: Implement custom file systems

**Best For:** Implementing custom filesystems (virtual filesystems, network filesystems, etc.).

**Note:** Maintained in Monotone repository.

**ocicl recipes:** [cl-fuse](https://github.com/ocicl/cl-fuse/blob/master/README.org)

**ocicl registry names:** `cl-fuse`

---


## cl-fuse-meta-fs

**System Name:** `cl-fuse-meta-fs`

**Purpose:** CL-Fuse extension for implementing the Meta-FS filesystem in Common Lisp.

**Upstream:** [Project source](https://github.com/fb08af68/cl-fuse-meta-fs)

**ocicl recipes:** [cl-fuse-meta-fs](https://github.com/ocicl/cl-fuse-meta-fs/blob/master/README.org)

**ocicl registry names:** `cl-fuse-meta-fs`

---


## query-fs

**System Name:** `query-fs`

**Purpose:** A queryable filesystem built on CL-Fuse.

**Why Use It:**
- **FUSE Filesystem**: Virtual filesystem implemented using FUSE in Common Lisp
- **SQL As Directories**: Browse and modify SQL database tables as directories and files
- **Query DSL**: Define file layouts with `on-read`, `on-write`, `on-remove` and `on-create-file` handlers
- **Lisp Queries**: Queries can also be written in Common Lisp using forms like `mk-pair-generator`

**Best For:** Exposing SQL database data through a POSIX filesystem interface.

**Upstream:** [Project source](https://github.com/fb08af68/query-fs)

**ocicl recipes:** [query-fs](https://github.com/ocicl/query-fs/blob/master/README.org)

**ocicl registry names:** `query-fs`

---
