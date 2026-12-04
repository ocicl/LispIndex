# Cryptography: Libraries

6 libraries

---

## ironclad

**System Name:** `ironclad`

**Purpose:** Cryptography library written entirely in Common Lisp.

**Why Use It:**
- **Pure Common Lisp**: No external C libraries
- **Ciphers**: AES, DES, 3DES, Blowfish, Twofish, etc.
- **Digests**: SHA, MD5, Whirlpool, RIPEMD, etc.
- **MACs**: HMAC, CMAC, Poly1305, etc.
- **Public Key**: RSA, DSA, Ed25519, Curve25519
- **Gray Streams**: Stream wrappers for encryption/decryption
- **Widely Used**: Standard CL cryptography library

**Best For:** Cryptographic operations in Common Lisp.

**Note:** Not side-channel safe. Objects not thread-safe.

**ocicl recipes:** [ironclad](https://github.com/ocicl/ironclad/blob/main/README.org)

**Additional ASDF systems:** `ironclad-text`

**ocicl registry names:** `ironclad`, `ironclad-text`

---


## authenticated-encryption

**System Name:** `authenticated-encryption`

**Purpose:** Implementation of Authenticated Encryption (AEAD) providing both confidentiality and authenticity for encrypted data.

**Why Use It:**
- **EAX Mode**: Implements EAX authenticated encryption mode per NIST specification for AES block cipher
- **Integrity Protection**: Combines encryption with message authentication codes to detect tampering or corruption
- **PKCS#7 Padding**: Automatic padding management for block cipher alignment
- **Error Conditions**: Comprehensive error conditions for invalid headers, ciphers, block lengths, and authentication failures
- **Ironclad Integration**: Built on Ironclad cryptography library for secure cipher implementations

**Best For:** Secure data storage, encrypted communications, protecting API tokens or credentials, authentication of encrypted payloads, and applications requiring both secrecy and integrity guarantees.

**Note:** MIT License. Author: Koga Kazuo. Depends on Ironclad. Uses AES in CTR mode with CMAC. Encrypted format includes 2-byte header, 16-byte nonce, ciphertext with padding, and 16-byte authentication tag.

**ocicl recipes:** [authenticated-encryption](https://github.com/ocicl/authenticated-encryption/blob/master/README.org)

**ocicl registry names:** `authenticated-encryption`

---


## cl-gcrypt

**System Name:** `cl-gcrypt`

**Purpose:** Common Lisp bindings for libgcrypt cryptography library.

**Why Use It:**
- **Cryptography**: Access to libgcrypt's cryptographic functions
- **Multiple Primitives**: Message digests, ciphers, public key operations
- **Low-Level**: Direct CFFI bindings to C library

**Best For:** Encryption, hashing, digital signatures, cryptographic operations.

**Note:** LGPLv2.1 by Mikhail Gorozhin.

**ocicl recipes:** [cl-gcrypt](https://github.com/ocicl/cl-gcrypt/blob/master/README.org)

**ocicl registry names:** `cl-gcrypt`

---


## crypto-shortcuts

**System Name:** `crypto-shortcuts`

**Purpose:** Shorthand functions for common cryptography tasks like hashing, encrypting, and encoding.

**Why Use It:**
- **Simplified Crypto API**: Easy-to-use functions for common cryptographic operations
- **Multiple Encodings**: Base64, Base32 support for encoding/decoding
- **Hashing Functions**: Convenient wrappers for common hash algorithms
- **TOTP Support**: Time-based one-time password generation
- **Ironclad Integration**: Built on robust Ironclad cryptography library

**Best For:** Web authentication, password hashing, data encryption, API security, TOTP implementation.

**Note:** Zlib licensed. Version 2.0.0. Documentation included.

**ocicl recipes:** [crypto-shortcuts](https://github.com/ocicl/crypto-shortcuts/blob/master/README.org)

**ocicl registry names:** `crypto-shortcuts`

---


## secret-values

**System Name:** `secret-values`

**Purpose:** Library designed to reduce the risk of accidentally revealing secret values such as passwords.

**Why Use It:**
- **Secret Protection**: Wrap sensitive values to prevent accidental disclosure
- **Print Safety**: Secrets don't print their values
- **Security**: Reduces risk of secrets appearing in logs or REPL output
- **No Dependencies**: Standalone library
- **Simple API**: Easy to wrap and unwrap secret values
- **MIT License**: Permissive licensing

**Best For:** Any application handling passwords, API keys, or other sensitive data that should not appear in logs or debug output.

**ocicl recipes:** [secret-values](https://github.com/ocicl/secret-values/blob/master/README.org)

**ocicl registry names:** `secret-values`

---


## cl-secp256k1

**System Name:** `secp256k1`

**Purpose:** Common Lisp bindings for bitcoin-core/secp256k1.

**Why Use It:**
- **secp256k1 Bindings**: CFFI bindings to bitcoin-core/secp256k1 public-key cryptography
- **Signatures**: Covers signatures and recoverable signatures
- **Keys**: Public and secret key handling, plus serialization and parsing
- **Conditions**: README documents error conditions

**Best For:** Using secp256k1 signatures, as in Bitcoin and Ethereum, from Lisp.

**Note:** Not on Quicklisp; some features such as recoverable signatures depend on how the C library was built.

**Upstream:** [Project source](https://github.com/dvush/cl-secp256k1)

**ocicl recipes:** [cl-secp256k1](https://github.com/ocicl/cl-secp256k1/blob/master/README.org)

**ocicl registry names:** `secp256k1`

---
