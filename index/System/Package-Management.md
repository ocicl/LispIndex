# System: Package-Management

18 libraries

---

## cl-autorepo

**System Name:** `cl-autorepo`

**Purpose:** Simple library to auto-load ASDF systems from git, svn, darcs, or hg repositories.

**Why Use It:**
- **Automatic Downloads**: Fetch and install systems not yet in package managers
- **Multiple VCS**: Supports git, svn, darcs, and mercurial repositories
- **ASDF Integration**: Systems downloaded to standard ASDF search paths
- **System Dependency**: Call from .asd files to ensure dependencies available
- **Extensible**: Easy to add new repository type support

**Best For:** Library authors distributing systems not in package managers, managing private dependencies, and bootstrapping development environments.

**Note:** Apache license. No automatic update support - manual git pull required. Tested on CCL and SBCL. Downloads to ~/.local/share/common-lisp/source/.

**ocicl recipes:** [cl-autorepo](https://github.com/ocicl/cl-autorepo/blob/master/README.org)

**ocicl registry names:** `cl-autorepo`

---


## ocicl

**System Name:** `ocicl`

**Purpose:** Common Lisp system management tool using OCI containers.

**Why Use It:**
- **System Management**: Modern package manager for Common Lisp
- **OCI Containers**: Uses OCI container technology for isolation
- **HTTP Support**: Downloads packages via Drakma
- **TAR Handling**: Extract and manipulate tar archives
- **Template System**: Project templates with cl-template
- **Command Line**: Unix-opts for CLI interface
- **Directory Operations**: Copy and diff directories
- **JSON Config**: Uses cl-json for configuration

**Best For:** Managing Common Lisp dependencies and systems with modern containerization techniques.

**ocicl recipes:** [ocicl-in-ocicl](https://github.com/ocicl/ocicl-in-ocicl/blob/master/README.org)

**ocicl registry names:** `ocicl`

---


## trivial-package-manager

**System Name:** `trivial-package-manager`

**Purpose:** Functions for installing packages from distro-specific package manager.

**Why Use It:**
- **System Packages**: Install OS packages
- **Cross-Platform**: Multiple package managers
- **Browser Integration**: Open package pages
- **Trivial Features**: Platform detection
- **LLGPL License**: Lisp LGPL

**Best For:** Deployment tools or installers needing to install system-level dependencies.

**ocicl recipes:** [trivial-package-manager](https://github.com/ocicl/trivial-package-manager/blob/master/README.org)

**ocicl registry names:** `trivial-package-manager`

---


## quicksearch

**System Name:** `quicksearch`

**Purpose:** Searches CL library, and outputs results at REPL.

**Why Use It:**
- **Library Search**: Search for Common Lisp libraries from the REPL
- **Multiple Sources**: Searches various CL library repositories
- **Interactive**: Results displayed directly in REPL
- **Web Integration**: Uses Drakma for HTTP requests
- **JSON Parsing**: Yason for parsing search results
- **Convenient**: Find libraries without leaving your editor
- **MIT License**: Permissive licensing

**Best For:** REPL-driven development, discovering libraries, or developers who want to search for packages without opening a browser.

**ocicl recipes:** [quicksearch](https://github.com/ocicl/quicksearch/blob/master/README.org)

**ocicl registry names:** `quicksearch`

---


## com.djhaskin.zick

**System Name:** `com.djhaskin.zick`

**Purpose:** Zip files In Concert: package manager for source-code repos.

**Upstream:** [Project source](https://github.com/djha-skin/zick)

**ocicl recipes:** [com.djhaskin.zick](https://github.com/ocicl/com.djhaskin.zick/blob/main/README.org)

**ocicl registry names:** `com.djhaskin.zick`

---


## minisign-verify

**System Name:** `semz.minisign-verify`

**Purpose:** A solution to the CL package manager bootstrapping problem.

**Upstream:** [Project source](https://github.com/se-mz/minisign-verify)

**ocicl recipes:** [minisign-verify](https://github.com/ocicl/minisign-verify/blob/master/README.org)

**ocicl registry names:** `semz.minisign-verify`

---


## ocicl-manage

**Purpose:** Container image for ocicl registry management utilities.

**Upstream:** [Project source](https://github.com/ocicl/ocicl-manage)

**ocicl registry names:** [`ocicl-manage`](https://github.com/orgs/ocicl/packages/container/package/ocicl-manage)

---


## ospm

**System Name:** `ospm`

**Purpose:** OS package manager interface.

**Upstream:** [Project source](https://github.com/atlas-engineer/ospm)

**ocicl recipes:** [ospm](https://github.com/ocicl/ospm/blob/master/README.org)

**ocicl registry names:** `ospm`

---


## petit.package-utils

**System Name:** `petit.package-utils`

**Purpose:** Petit utilities for packaging.

**Upstream:** [Project source](https://github.com/ichimal/petit.package-utils)

**ocicl recipes:** [petit.package-utils](https://github.com/ocicl/petit.package-utils/blob/master/README.org)

**ocicl registry names:** `petit.package-utils`

---


## ql-checkout

**System Name:** `ql-checkout`

**Purpose:** Checks out upstream source for Quicklisp projects.

**Upstream:** [Project source](https://github.com/roswell/ql-checkout)

**ocicl recipes:** [ql-checkout](https://github.com/ocicl/ql-checkout/blob/master/README.org)

**ocicl registry names:** `ql-checkout`

---


## quick-patch

**System Name:** `quick-patch`

**Purpose:** Easily override quicklisp projects without using git submodules.

**Upstream:** [Project source](https://github.com/tdrhq/quick-patch)

**ocicl recipes:** [quick-patch](https://github.com/ocicl/quick-patch/blob/master/README.org)

**ocicl registry names:** `quick-patch`

---


## quickdist

**System Name:** `quickdist`

**Purpose:** Create a Quicklisp distribution from a directory of local projects.

**Upstream:** [Project source](https://github.com/orivej/quickdist)

**ocicl recipes:** [quickdist](https://github.com/ocicl/quickdist/blob/master/README.org)

---


## quicklisp-https

**System Name:** `quicklisp-https`

**Purpose:** Patch for Quicklisp client to enable HTTPS access using Dexador.

**Why Use It:**
- **HTTPS Support**: Adds HTTPS capability to Quicklisp
- **Secure Downloads**: Download packages over encrypted connections
- **Dexador Backend**: Uses modern Dexador HTTP client
- **Security Enhancement**: Protect against man-in-the-middle attacks
- **Drop-in Replacement**: Works as a Quicklisp client enhancement

**Best For:** Users wanting secure HTTPS downloads for Quicklisp packages.

**Note:** Enhances Quicklisp with modern HTTPS support via Dexador.

**ocicl recipes:** [quicklisp-https](https://github.com/ocicl/quicklisp-https/blob/master/README.org)

**ocicl registry names:** `quicklisp-https`

---


## quicklisp-stats

**System Name:** `quicklisp-stats`

**Purpose:** Fetches and operates on Quicklisp download statistics.

**Upstream:** [Project source](https://github.com/phoe/quicklisp-stats)

**ocicl recipes:** [quicklisp-stats](https://github.com/ocicl/quicklisp-stats/blob/master/README.org)

**ocicl registry names:** `quicklisp-stats`

---


## rpm

**System Name:** `rpm`

**Purpose:** This library allows you to manipulate RPM packages from CL.

**Upstream:** [Project source](https://gitlab.common-lisp.net/qitab/rpm)

**ocicl recipes:** [rpm](https://github.com/ocicl/rpm/blob/master/README.org)

**ocicl registry names:** `rpm`

---


## super-loader

**System Name:** `super-loader`

**Purpose:** A local systems loader for common lisp.

**Upstream:** [Project source](https://github.com/jordan4ibanez/super-loader)

**ocicl recipes:** [super-loader](https://github.com/ocicl/super-loader/blob/master/README.org)

---


## UFO

**System Name:** `ufo`

**Purpose:** Roswell Script Manager.

**Upstream:** [Project source](https://github.com/tani/UFO)

**ocicl recipes:** [UFO](https://github.com/ocicl/UFO/blob/master/README.org)

**ocicl registry names:** `ufo`

---


## ziz

**System Name:** `ziz`

**Purpose:** An ad hoc Quicklisp distribution.

**Upstream:** [Project source](https://github.com/yitzchak/ziz)

**ocicl recipes:** [ziz](https://github.com/ocicl/ziz/blob/master/README.org)

**ocicl registry names:** `ziz`

---
