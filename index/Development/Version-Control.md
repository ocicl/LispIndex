# Development: Version-Control

2 libraries

---

## cl-git

**System Name:** `cl-git`

**Purpose:** CFFI wrapper of libgit2 for Git operations.

**Why Use It:**
- **Git Integration**: Full Git repository access from Lisp
- **Repository Operations**: Clone, commit, branch, merge operations
- **Portable**: Works across platforms via libgit2

**Best For:** Version control integration, repository automation, Git tools.

**Note:** LGPL-3.0-or-later by Russell Sim.

**ocicl recipes:** [cl-git](https://github.com/ocicl/cl-git/blob/master/README.org)

**ocicl registry names:** `cl-git`

---


## cl-version-string

**System Name:** `version-string`

**Purpose:** Generate version strings from ASDF version + git state (tags, commits, dirty status).

**Why Use It:**
- **Git-Aware Versioning**: Combines ASDF `:version` with `git describe` output
- **Automatic Format**: `v1.2.3` on tag, `v1.2.3-5-g1a2b3c4` after commits, `+dirty` for uncommitted changes
- **Graceful Fallback**: Falls back to ASDF version when git is unavailable
- **Simple API**: Single macro `define-version-parameter` to define a version constant

**Best For:** CLI tools, applications, and libraries that need runtime version strings reflecting build state.

**Note:** MIT license. Zero runtime overhead — version computed at load time.

**ocicl recipes:** [cl-version-string](https://github.com/ocicl/cl-version-string/blob/master/README.org)

**ocicl registry names:** `version-string`

---
