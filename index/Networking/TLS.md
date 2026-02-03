# Networking: TLS

3 libraries

---

## cl-tls

**System Name:** `cl-tls`

**Purpose:** Prototype TLS (Transport Layer Security) implementation.

**Why Use It:**
- **Pure Lisp TLS**: Common Lisp TLS implementation
- **RFC5246**: Implements TLS specification
- **ASN.1, X.509, PKCS**: Related protocol support
- **Ironclad Backend**: Uses Ironclad for cryptography
- **Educational**: Learn TLS internals

**Best For:** Experimental TLS applications or learning TLS internals.

**Note:** Early development phase, experimental only. Not for production use.

---


## cl-plus-ssl

**System Name:** `cl+ssl`

**Purpose:** Common Lisp interface to OpenSSL/LibreSSL for TLS/SSL connections.

**Why Use It:**
- **Portable**: CFFI-based, works on major platforms
- **Gray Streams**: Lisp streams over TLS
- **Custom BIO**: Optional Lisp BIO or socket BIO
- **Hostname Verification**: Built-in certificate validation
- **Deadline Support**: Timeout and deadline handling
- **Well-Maintained**: Active development, comprehensive testing
- **Flexible**: Both high-level and low-level API

**Best For:** HTTPS clients, secure networking, TLS/SSL applications.

**Note:** MIT-style license. Requires OpenSSL or LibreSSL installed.

---


## cl-plus-ssl-osx-fix

**System Name:** `cl-plus-ssl-osx-fix`

**Purpose:** Fix for CL+SSL library paths on OSX with both X86-64 and Arm64 Homebrew.

**Why Use It:**
- **macOS Compatibility**: Solves SSL library path issues on macOS
- **Universal Binary**: Works with both Intel and Apple Silicon Macs
- **Homebrew Support**: Handles both x86_64 and ARM64 Homebrew installations
- **CL+SSL Patch**: Fixes library loading issues for CL+SSL
- **Platform-Specific**: Addresses macOS-specific SSL library location problems

**Best For:** macOS users having SSL library loading issues, especially on Apple Silicon Macs with Homebrew.

**Note:** Part of 40ants ecosystem. Addresses platform-specific path issues.

---


