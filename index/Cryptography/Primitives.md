# Cryptography: Primitives

2 libraries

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


## cl-secp256k1

**System Name:** `secp256k1`

**Purpose:** Common Lisp bindings for bitcoin-core/secp256k1.

**Upstream:** [Project source](https://github.com/dvush/cl-secp256k1)

**ocicl recipes:** [cl-secp256k1](https://github.com/ocicl/cl-secp256k1/blob/master/README.org)

**ocicl registry names:** `secp256k1`

---
