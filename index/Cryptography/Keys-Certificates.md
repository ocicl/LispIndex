# Cryptography: Keys-Certificates

5 libraries

---

## cl-jwk

**System Name:** `cl-jwk`

**Purpose:** Parse and verify JSON Web Keys (JWK) for cryptographic operations.

**Why Use It:**
- **JWK Support**: RSA, EC (P-256/384/521, secp256k1), symmetric keys
- **Token Verification**: Verify JWT tokens with JWK keys
- **OpenID Integration**: Fetch keys from OpenID providers
- **Ironclad Integration**: Uses Ironclad for cryptography

**Best For:** JWT authentication, OpenID Connect, API security, token verification.

**Note:** BSD licensed. Requires latest ironclad from GitHub.

**ocicl recipes:** [cl-jwk](https://github.com/ocicl/cl-jwk/blob/master/README.org)

**ocicl registry names:** `cl-jwk`

---


## cl-ssh-keys

**System Name:** `cl-ssh-keys`

**Purpose:** OpenSSH key parser, generator, and manipulator for public/private keys.

**Why Use It:**
- **Key Types**: Supports RSA, DSA, Ed25519, ECDSA keys and certificates
- **Parse Keys**: Decode OpenSSH public and private key formats
- **Generate Keys**: Create new SSH key pairs programmatically
- **Key Management**: Change passphrases, ciphers, KDF rounds
- **Fingerprints**: Generate SHA-256, SHA-1, and MD5 fingerprints
- **Full Control**: Read, write, encrypt, decrypt SSH keys

**Best For:** SSH tools, security applications, key management, automation, DevOps.

**Note:** BSD License. Comprehensive SSH key support with excellent documentation.

**ocicl recipes:** [cl-ssh-keys](https://github.com/ocicl/cl-ssh-keys/blob/master/README.org)

**ocicl registry names:** `cl-ssh-keys`

---


## openid-key

**System Name:** `openid-key`

**Purpose:** Get OpenID keys from issuer.

**Why Use It:**
- **OpenID Support**: Retrieve OpenID Connect keys
- **Key Management**: Fetch JWKs from OpenID providers
- **JWT Verification**: Verify JWT tokens with fetched keys
- **Cryptography**: Uses ironclad for crypto operations
- **HTTP Fetch**: Dexador for fetching keys
- **JSON Parsing**: Jonathan for fast JSON handling
- **Base64**: cl-base64 for key encoding
- **Time Handling**: local-time and trivial-rfc-1123 for timestamps

**Best For:** Implementing OpenID Connect authentication and JWT verification in Common Lisp web applications.

**ocicl recipes:** [openid-key](https://github.com/ocicl/openid-key/blob/master/README.org)

**ocicl registry names:** `openid-key`

---


## pem

**System Name:** `pem`

**Purpose:** PEM (Privacy Enhanced Mail) parser.

**Why Use It:**
- **PEM Parsing**: Parse PEM-encoded data
- **Certificate Handling**: Read PEM certificates
- **Key Files**: Parse PEM private/public keys
- **Package-Inferred**: Modern package-inferred-system
- **Simple API**: Straightforward PEM decoding
- **BSD License**: Permissive 2-clause BSD

**Best For:** Applications handling SSL/TLS certificates, cryptographic keys, or any PEM-encoded data.

**ocicl recipes:** [pem](https://github.com/ocicl/pem/blob/master/README.org)

**ocicl registry names:** `pem`

---


## cl-x509

**System Name:** `cl-x509`

**Purpose:** X.509 certificate generation in pure Common Lisp. No OpenSSL dependency.

**Why Use It:**
- **RSA Key Generation**: Configurable bit size key pair generation
- **Self-Signed Certificates**: X.509 v3 CA certificates
- **CA-Signed Certificates**: Issue server and client certificates
- **X.509 Extensions**: BasicConstraints, KeyUsage, ExtendedKeyUsage, SubjectAltName
- **PEM I/O**: Read and write PKCS#1 PEM keys and PEM certificates
- **Pure Lisp**: No foreign libraries required

**Best For:** TLS certificate generation, internal PKI, test infrastructure, any project needing certificates without OpenSSL CLI.

**Note:** MIT license. Dependencies: ironclad, cl-base64, flexi-streams, asn1, pem.

**ocicl recipes:** [cl-x509](https://github.com/ocicl/cl-x509/blob/master/README.org)

**ocicl registry names:** `cl-x509`

---
