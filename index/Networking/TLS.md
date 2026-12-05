# Networking: TLS

7 libraries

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

**ocicl recipes:** [cl-tls](https://github.com/ocicl/cl-tls/blob/main/README.org)

**ocicl registry names:** `cl-tls`

---


## cl+ssl

**System Name:** `cl+ssl`

**Purpose:** Common Lisp interface to OpenSSL/LibreSSL providing TLS encryption over portable streams.

**Why Use It:**
- **Portable**: Based on CFFI and gray streams for cross-implementation support
- **Dual BIO Modes**: Socket BIO or custom Lisp BIO for flexibility
- **Deadline Support**: Timeout/deadline handling for SBCL and CCL
- **Hostname Verification**: Built-in certificate verification with multiple modes
- **Stream-Based**: Works with any Lisp stream, not just sockets
- **Active Maintenance**: Regular updates and good test coverage

**Best For:** HTTPS clients/servers, secure network communication, or any application requiring TLS/SSL support in Common Lisp.

**Note:** MIT license. Requires OpenSSL/LibreSSL shared libraries. Call (cl+ssl:reload) after loading saved images. Default unwrap-stream-p is t (socket BIO). Extensive documentation available.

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

**ocicl recipes:** [cl-plus-ssl](https://github.com/ocicl/cl-plus-ssl/blob/main/README.org)

**ocicl registry names:** `cl-plus-ssl`, `cl_plus_ssl`, `clpppssl`

**Registry note:** Use `cl_plus_ssl` as the ocicl package name for the `cl+ssl` ASDF system. The published inventory also lists `cl-plus-ssl` and `clpppssl`. A live registry lookup returned no versions for those two names.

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

**ocicl recipes:** [cl-plus-ssl-osx-fix](https://github.com/ocicl/cl-plus-ssl-osx-fix/blob/master/README.org)

**ocicl registry names:** `cl-plus-ssl-osx-fix`

---


## pure-tls

**System Name:** `pure-tls`

**Purpose:** Pure Common Lisp implementation of TLS 1.3 (RFC 8446). No foreign libraries or OpenSSL dependency.

**Why Use It:**
- **Pure Common Lisp**: No FFI, no OpenSSL, no external C libraries
- **TLS 1.3 Only**: Modern protocol with simplified handshake
- **Post-Quantum Ready**: X25519MLKEM768 hybrid key exchange (FIPS 203)
- **Encrypted Client Hello (ECH)**: Encrypts SNI to protect privacy (RFC 9639)
- **Automatic Certificates**: Built-in ACME client for Let's Encrypt
- **cl+ssl Compatible**: Drop-in replacement API available
- **Gray Streams**: Seamless integration with existing I/O code
- **Native Trust Store**: Uses Windows CryptoAPI and macOS Security.framework
- **CRL Support**: Certificate revocation checking with caching
- **Cancellation**: Integrated with cl-cancel for cooperative timeouts

**Best For:** HTTPS clients/servers, secure networking without OpenSSL, self-contained deployments, post-quantum TLS.

**Note:** MIT license. Supports ChaCha20-Poly1305, AES-256-GCM, AES-128-GCM. Key exchange: X25519MLKEM768, X25519, secp256r1, secp384r1. Signatures: Ed25519, Ed448, RSA-PSS, ECDSA.

**ocicl recipes:** [pure-tls](https://github.com/ocicl/pure-tls/blob/master/README.org)

**ocicl registry names:** `pure-tls`

---


## schannel

**System Name:** `schannel`

**Purpose:** Common Lisp Windows SChannel API.

**Why Use It:**
- **Windows TLS**: CFFI bindings to the Windows SChannel API, providing TLS for Common Lisp on Windows
- **No OpenSSL Binaries**: Uses the TLS implementation Microsoft ships with Windows rather than OpenSSL binaries users must keep updated
- **Low-Level Wrappers**: Functions wrap the underlying SChannel APIs at a low level, plus some utility functions

**Best For:** Windows Lisp programs that need TLS without installing and maintaining OpenSSL for CL+SSL.

**Note:** Windows only.

**Upstream:** [Project source](https://github.com/fjames86/schannel)

**ocicl recipes:** [schannel](https://github.com/ocicl/schannel/blob/master/README.org)

**ocicl registry names:** `schannel`

---


## tls1.3

**System Name:** `tls-1.3`

**Purpose:** A Common Lisp implementation of TLS1.3.

**Why Use It:**
- **Minimal TLS 1.3**: Minimal Common Lisp implementation of the TLS 1.3 specification
- **Sane Defaults**: Uses sane defaults from the TLS 1.3 RFC
- **Few Dependencies**: Does not require many external dependencies

**Best For:** Projects wanting a compact TLS 1.3 implementation in Lisp.

**Note:** Deliberately incomplete; scope is limited.

**Upstream:** [Project source](https://github.com/mateuszb/tls1.3)

**ocicl recipes:** [tls1.3](https://github.com/ocicl/tls1.3/blob/master/README.org)

---
