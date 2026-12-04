# Cryptography: Signing-Tokens

2 libraries

---

## jose

**System Name:** `jose`

**Purpose:** JSON Object Signing and Encryption (JOSE) implementation.

**Why Use It:**
- **JWS Support**: JSON Web Signature implementation
- **JWT Support**: JSON Web Token handling
- **Security**: Cryptographic signing and encryption
- **Package Inferred**: Modern package-inferred-system design

**Best For:** Authentication, token-based security, API security, JSON Web Tokens.

**Note:** Licensed under BSD 2-Clause. Author: Eitaro Fukamachi. Version 0.1.0.

**ocicl recipes:** [jose](https://github.com/ocicl/jose/blob/master/README.org)

**ocicl registry names:** `jose`

---


## cose-sign1

**System Name:** `cose`

**Purpose:** COSE_Sign1 implementation (Ed25519/ECDSA) for Common Lisp.

**Why Use It:**
- **COSE_Sign1**: Implements a small subset of COSE: COSE_Sign1 messages with ES256
- **Verification**: `cose:verify1` returns the embedded or supplied detached payload
- **JWK Keys**: `cose:p256-jwk->public-key` builds a P-256 key from x and y coordinate bytes

**Best For:** Verifying ES256 COSE_Sign1 messages from Lisp.

**Note:** Depends on cbor and ironclad.

**Upstream:** [Project source](https://github.com/nathanvy/cose-sign1)

**ocicl recipes:** [cose-sign1](https://github.com/ocicl/cose-sign1/blob/main/README.org)

---
