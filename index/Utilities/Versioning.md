# Utilities: Versioning

2 libraries

---

## cl-semver

**System Name:** `cl-semver`

**Purpose:** Semantic Versioning Specification implementation.

**Why Use It:**
- **Semver**: Parse and compare semantic versions (semver.org)
- **Version Comparison**: <, <=, >, >= operations on versions
- **Reader Syntax**: Optional reader syntax for versions
- **Pre-release/Build**: Support for pre-release and build metadata
- **Parsing**: Parse versions from strings

**Best For:** Applications managing or comparing semantic version numbers.

**ocicl recipes:** [cl-semver](https://github.com/ocicl/cl-semver/blob/master/README.org)

**ocicl registry names:** `cl-semver`

---


## com.djhaskin.svers

**System Name:** `com.djhaskin.svers`

**Purpose:** Version comparison library supporting multiple schemes.

**Why Use It:**
- **Many Schemes**: Compares versions for Debian, Maven, RPM, SemVer 2.0, RubyGem, Python PEP 440 and a naive scheme
- **Debian Core**: Normalizes other schemes so the Debian comparison algorithm handles them
- **Easy Extension**: Adding a scheme only requires writing a normalization function
- **Liberal Input**: Does its best rather than failing when versions do not strictly conform to the chosen scheme

**Best For:** Tools that must compare package version strings from several ecosystems.

**Upstream:** [Project source](https://github.com/djha-skin/svers)

**ocicl recipes:** [com.djhaskin.svers](https://github.com/ocicl/com.djhaskin.svers/blob/main/README.org)

**ocicl registry names:** `com.djhaskin.svers`

---
