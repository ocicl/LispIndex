# System: Deployment

8 libraries

---

## deploy

**System Name:** `deploy`

**Purpose:** Application deployment tool for creating standalone executables.

**Why Use It:**
- **Deployment**: Create standalone application bundles
- **Library Bundling**: Include native libraries
- **Cross-Platform**: Deploy across platforms

**Best For:** Deploying Common Lisp applications as executables.

**Note:** Repository moved to Codeberg.

**ocicl recipes:** [deploy](https://github.com/ocicl/deploy/blob/master/README.org)

**ocicl registry names:** `deploy`

---


## linux-packaging-20240503-b2f5fc7

**System Name:** `linux-packaging`

**Purpose:** ASDF extension to generate linux packages.

**Why Use It:**
- **Package Generation**: Create Linux distribution packages
- **ASDF Integration**: Extends ASDF system
- **Wild Package Inferred**: Uses wild-package-inferred-system
- **Deployment**: Simplify Linux deployment

**Best For:** Application deployment, package distribution, Linux system integration.

**Note:** Licensed under MIT. Author: Florian Margaine. Uses wild-package-inferred-system.

**ocicl recipes:** [linux-packaging](https://github.com/ocicl/linux-packaging/blob/master/README.org)

**ocicl registry names:** `linux-packaging`

---


## lisp-executable-20240503-989b68e

**System Name:** `lisp-executable`

**Purpose:** Library for defining and creating executables that can be called from the Unix shell.

**Why Use It:**
- **Executable Creation**: Build standalone executables
- **Command-Line Args**: GNU-style argument parsing
- **Cross-Implementation**: SBCL, ECL, CCL, CLISP, CMUCL support
- **Shell Integration**: Unix shell integration
- **ASDF Support**: ASDF integration for building

**Best For:** Application deployment, command-line tools, standalone programs.

**Note:** Licensed under Simplified BSD. Author: Mark Cox. Multi-implementation support.

**ocicl recipes:** [lisp-executable](https://github.com/ocicl/lisp-executable/blob/master/README.org)

**ocicl registry names:** `lisp-executable`

---

## trivial-exe

**System Name:** `trivial-exe`

**Purpose:** Tools for working with executables.

**Why Use It:**
- **Executable Tools**: Query executable info
- **Permissions**: Set executable permissions
- **Osicat**: Unix file operations
- **Cross-Platform**: Multi-OS support
- **MIT License**: Permissive license

**Best For:** Build systems or deployment tools needing to manipulate executable file permissions and properties.

**ocicl recipes:** [trivial-exe](https://github.com/ocicl/trivial-exe/blob/master/README.org)

**ocicl registry names:** `trivial-exe`

---


## cl-brewer

**System Name:** `cl-brewer`

**Purpose:** Builds Homebrew formulas for Common Lisp applications.

**Upstream:** [Project source](https://github.com/40ants/cl-brewer)

**ocicl recipes:** [cl-brewer](https://github.com/ocicl/cl-brewer/blob/master/README.org)

---


## cl-selfupdate

**System Name:** `cl-selfupdate`

**Purpose:** Self-update functionality for Common Lisp dumped image executables via GitHub and GitLab Releases.

**Why Use It:**
- **Multi-Provider**: GitHub and GitLab Releases support, including self-hosted instances
- **Semantic Versioning**: Automatic version comparison via cl-semver
- **Platform Detection**: Finds correct asset for OS/architecture (Linux, macOS, Windows; amd64, arm64, etc.)
- **Archive Extraction**: Handles .tar.gz, .zip, .gz automatically
- **Atomic Replacement**: Safe executable replacement with backup
- **SHA256 Validation**: Checksum verification of downloads
- **Pluggable HTTP**: Choose dexador or drakma backend
- **No OpenSSL**: Uses pure-tls for HTTPS

**Best For:** CLI tools and standalone executables that need self-update capability.

**Note:** MIT license. Inspired by go-github-selfupdate. CLOS-based provider abstraction for easy extension.

**ocicl recipes:** [cl-selfupdate](https://github.com/ocicl/cl-selfupdate/blob/master/README.org)

**Additional ASDF systems:** `cl-selfupdate/drakma`, `cl-selfupdate/dexador`

**ocicl registry names:** `cl-selfupdate`, `cl-selfupdate_slash_dexador`, `cl-selfupdate_slash_drakma`

---


## cl-server-manager

**System Name:** `cl-server-manager`

**Purpose:** A library for managing server processes.

**Upstream:** [Project source](https://github.com/pw4ever/cl-server-manager)

**ocicl recipes:** [cl-server-manager](https://github.com/ocicl/cl-server-manager/blob/master/README.org)

---


## trivial-msi

**System Name:** `trivial-msi`

**Purpose:** Tools for working with Windows Installer files.

**Upstream:** [Project source](https://github.com/roswell/trivial-msi)

**ocicl recipes:** [trivial-msi](https://github.com/ocicl/trivial-msi/blob/master/README.org)

**ocicl registry names:** `trivial-msi`

---
