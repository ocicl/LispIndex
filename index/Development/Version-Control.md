# Development: Version-Control

4 libraries

---

## git-file-history

**System Name:** `git-file-history`

**Purpose:** Retrieve a file's commit history in Git repositories.

**Why Use It:**
- **Commit History**: Get list of commits that modified a file
- **Commit Details**: View commit metadata (author, timestamp, message)
- **Simple API**: commits and view-commit functions
- **Git Integration**: Works with local Git repositories
- **Timestamps**: Parsed timestamp objects
- **MIT Licensed**: Permissive licensing

**Best For:** Code archaeology, file tracking, documentation tools, blame alternatives.

**Note:** Created by Fernando Borretti.

**ocicl recipes:** [git-file-history](https://github.com/ocicl/git-file-history/blob/master/README.org)

**ocicl registry names:** `git-file-history`

---


## legit

**System Name:** `legit`

**Purpose:** Git interface library (moved to Codeberg).

**Why Use It:**
- **Git Interface**: Common Lisp interface to Git
- **Shinmera Library**: By Shinmera
- **Moved to Codeberg**: No longer on GitHub (August 2025)

**Best For:** Git operations from Lisp, version control automation.

**Note:** Check Shinmera's projects page on Codeberg for current version.

**ocicl recipes:** [legit](https://github.com/ocicl/legit/blob/master/README.org)

**ocicl registry names:** `legit`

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
