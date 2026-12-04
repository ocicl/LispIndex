# Development: Tools

3 libraries

---

## electron-tools

**System Name:** `electron-tools`

**Purpose:** Download, extract, and run Electron binaries.

**Why Use It:**
- **Binary Management**: Automated download and extraction of Electron binaries
- **Cross-Platform**: Works across different operating systems
- **Executable Support**: Launch Electron applications from Common Lisp
- **Build Tool**: Part of the Ceramic framework for desktop applications

**Best For:** Building desktop applications with Common Lisp and Electron.

**Note:** Licensed under MIT. Author: Fernando Borretti.

**ocicl recipes:** [electron-tools](https://github.com/ocicl/electron-tools/blob/master/README.org)

**ocicl registry names:** `electron-tools`

---


## electron-tools

**System Name:** `electron-tools`

**Purpose:** Download, extract, and run Electron binaries.

**Why Use It:**
- **Automated Downloads**: Automatically download Electron binaries using trivial-download
- **Archive Extraction**: Extract downloaded Electron archives with trivial-extract
- **Cross-Platform**: Works on Windows, macOS, and Linux with platform-specific handling
- **File Permissions**: Uses osicat on Unix systems for setting executable permissions
- **Process Launching**: Launch Electron apps with trivial-exe
- **Desktop Apps**: Foundation for building desktop applications with Common Lisp and Electron

**Best For:** Developers building desktop applications using Common Lisp with Electron as the GUI framework (used by Ceramic).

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
